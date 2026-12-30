# market data demo

## Introduction

This project is a proof of concept exploring a simple idea: **storing terabytes of historical OHLC (candlestick) market data in plain flat binary files**—whether on local disk, AWS S3, Azure Blob Storage, or any object store that supports random byte-range reads—and serving it through a fast, lightweight HTTP API queried by symbol, candle size, and time range.

It's also a hands-on showcase of how I approach architecture trade-offs, performance optimization, cloud infrastructure, and CI/CD.

### How It Works

Every `Candle` record has a fixed binary layout (52 bytes: timestamp, open, high, low, close, volume, and trade count), written sequentially into a binary file.

To serve a time-range query, there's no database query planner, no B-tree index traversal, and no scanning through unneeded rows. All I have to do is:

1. Calculate the exact byte offset of the first requested candle:
   `offset = ((from - fileStart) / interval) * candleSizeBytes`
2. Jump straight to that byte offset (via seek on disk or an HTTP Range request on object storage) and stream candles until the end of the requested range.

Two simple constraints make that O(1) offset math possible:

- **Known boundaries without opening the file:** Each file's start and end timestamps (along with symbol, interval, and version) are encoded directly in its filename. At startup, the API only lists the available file names in storage to build an in-memory index—and refreshes it periodically in the background.
- **No time gaps:** Real market data usually has ~15–20% missing intervals (minutes or periods with zero trades). Those gaps are filled with *flat candles* whose open, high, low, and close all equal the previous candle's close, with volume and trade count set to `0`. Eliminating gaps keeps byte offsets exact *and* satisfies a common requirement for trading bots and charting engines.

### Why I Built This: The Cost Problem

The motivation came from a real project I worked on that stored historical OHLC data in PostgreSQL on AWS RDS: **16 vCPUs, 64 GB RAM, and ~3 TB of storage** (and still growing).

That kind of setup gets expensive fast. Here's a rough monthly On-Demand comparison in AWS `us-east-1` (730 hours/month):

| Component | AWS RDS PostgreSQL (`db.m6i.4xlarge`, 16 vCPU / 64 GB RAM) | AWS S3 Standard |
| --- | --- | --- |
| **Compute** | ~$1,040/mo (`$1.424/hr × 730`) | $0 (storage only; API runs on tiny scale-to-zero compute) |
| **Storage (3 TB)** | ~$345/mo (`3,000 GB × $0.115/GB` for `gp3`) | ~$69/mo (`3,000 GB × $0.023/GB`) |
| **Requests** | Included in instance IOPS baseline | ~$4.00/mo for 10M GET requests (`$0.0004 / 1,000`) + ~$0.50/mo for 100K PUT/LIST requests (`$0.005 / 1,000`) |
| **Single-AZ Total** | **~$1,385/mo (~$16,620/yr)** | **~$73.50/mo (~$880/yr)** |
| **With Multi-AZ Failover** | **~$2,770/mo (~$33,240/yr)** | Included out of the box |

> *Notes: RDS pricing excludes extra backup storage beyond 100% of DB size (~$0.095/GB-mo), though 1–3 year Savings Plans or Reserved Instances can discount compute by roughly 30–50%. S3 pricing excludes public internet egress ($0.09/GB after the first 100 GB/mo) and the lightweight API compute—both of which depend on traffic, and egress applies regardless of whether data comes from RDS or S3.*

For **~19× less than a single-node RDS instance** (and **~38× less than Multi-AZ**), object storage also gives you built-in redundancy, durability, high availability, and effortless horizontal scalability. That original PostgreSQL database didn't even have a failover replica—adding one would have doubled the bill overnight.

### Cloud, Native AOT & CI/CD

Another goal of this project was to demonstrate end-to-end cloud engineering and automation:

- **Hosting on Azure Container Apps:** I chose Azure Container Apps because it lets me run this demo almost for free. It's configured to scale down to `0` replicas when idle and spin back up on the first incoming request.
- **Built for Fast Cold Starts:** A cold start from 0 → 1 currently takes ~30 seconds (after which requests are fast). To minimize overhead, the API is compiled with **.NET Native AOT** into a small container image (~50 MB) and only fetches object filenames on startup before serving traffic.
- **Frontend UI:** There's a minimalistic React SPA hosted on Azure Static Web Apps with a candlestick chart and time-range filters that queries the API directly. You can try it here: [https://blue-rock-04acc0103.6.azurestaticapps.net](https://blue-rock-04acc0103.6.azurestaticapps.net)
- **Automated Deployment:** Everything—the Container App, Static Web App, Blob Storage, and Managed Identity RBAC—is provisioned with **Terraform** and deployed via **GitHub Actions** using OIDC authentication.

Since this is a proof of concept, some production features are intentionally omitted and the hosted dataset is small.

Interestingly, after I deployed this project, Microsoft released **Azure Container Apps Sandboxes**, which can scale from 0 to 1 in around ~500 ms. That sounds like a great fit for this exact kind of workload, so I may port the API over to it later.

### A Quick Note on AI Coding Agents

I leaned heavily on AI coding agents for the Terraform configuration, GitHub Actions workflows, unit tests, and routine code improvements—and for that kind of work, they saved a ton of time.

That said, AI agents never suggested the core idea of storing OHLC data in a custom, fixed-size binary format. In fact, they kept nudging me toward **Parquet**.

For batch analytics over full columns, Parquet is great. For an API serving many concurrent users who each want just one or two months of OHLC rows, it's the wrong fit: Parquet is columnar and compressed in row groups, so serving a narrow time slice forces you to fetch and decode much larger chunks than you need. With a custom row-oriented binary format, you compute one offset and read the exact bytes that match the query.

It was a good reminder that while AI is fantastic at accelerating execution, questioning default recommendations and picking an unconventional, domain-specific design is still where human engineering shines.




## Architecture & Storage Design

### Flat, Versioned Binary Files (No Daily Partitioning)

Instead of splitting data into one file per day or nested date folders, historical data is stored as **flat binary files** grouped logically by symbol and candle size (files up to ~50 MB). All files live under a single prefix/directory (for example, `candles/` in S3 or Azure Blob Storage) using this naming convention:

```text
{encodedSymbol}_{intervalMinutes}_{start}_{end}_v{version}.bin
```

- **`encodedSymbol`**: URL-encoded symbol so pairs with slashes are filename-safe (e.g., `BTC/USD` → `BTC%2FUSD`). Incoming API queries also accept normalized symbols without slashes (e.g., `BTCUSD` → `BTC/USD`).
- **`intervalMinutes`**: Candle size in minutes (e.g., `1`, `5`, `15`, `60`, `1440`).
- **`start` / `end`**: Inclusive first and last candle timestamps formatted as `yyyyMMdd'T'HHmmss` (UTC).
- **`version`**: Monotonic version integer starting at `v1`.

**Example:** `XBTUSD_1_20250101T000000_20251231T235900_v1.bin`

### Versioning, Overlapping Files & Multi-File Reads

- **Multiple files per `(symbol, interval)`:** Data for a given symbol and candle size can span multiple `.bin` files.
- **Version precedence:** When new candles overlap the time range of existing files for the same `(symbol, interval)`, `StoreCandlesAsync` writes a new immutable file with `version = max(overlapping versions) + 1`. When reading, higher-version files take priority over older ones.
- **Multi-file range queries:** `FetchCandlesAsync` filters the in-memory index to every file overlapping `[from, to]`, orders them by `Start` ascending and `Version` descending, seeks directly to the calculated byte offset in each file, and streams the candles as a single continuous response.
- **Gap filling with flat candles:** During writes, any missing interval between non-consecutive candles is automatically filled with flat candles (`Open = High = Low = Close = previous Close`, `Volume = 0`, `TradeCount = 0`). This guarantees zero gaps inside a file so offset math stays exact.
- **Atomic index refresh:** `MarketDataDemo.Api` builds an in-memory file index on startup by listing `.bin` filenames (without opening file contents) and refreshes it every minute via `FileIndexPollingService`, swapping the index atomically.

### The 52-Byte Binary Format

Each candle record in a `.bin` file is a fixed **52 bytes** (`Candle.CandleByteSize`):

```text
[Timestamp: 8B (long ticks, UTC)] [Open: 8B] [High: 8B] [Low: 8B] [Close: 8B] [Volume: 8B] [TradeCount: 4B] = 52 bytes
```

Storage footprint per symbol at 1-minute resolution (1,440 candles/day):

- **1 Day** (1,440 entries) ≈ **73.1 KB** (`74,880 B`)
- **1 Month** (30 days, 43,200 entries) ≈ **2.14 MB** (`2,246,400 B`)
- **1 Year** (365 days, 525,600 entries) ≈ **26.07 MB** (`27,331,200 B`)

Because every record is fixed-width, jumping to any timestamp inside a file is a single calculation:

```text
offsetBytes = ((targetTimestamp - fileStart) / intervalMinutes) * 52
```

### Storage Backends

The core `ICandlesRepository` abstraction has four implementations in `MarketDataDemo.Candles`:

- **Local File System** (`FileSystemCandlesRepository`) — direct file seeking for local development and tests.
- **AWS S3 / S3-Compatible (MinIO)** (`S3CandlesRepository`) — streaming multipart uploads and HTTP `Range` reads.
- **Google Cloud Storage** (`GcsCandlesRepository`) — streaming uploads/downloads via `System.IO.Pipelines` and range reads.
- **Azure Blob Storage** (`AzureBlobCandlesRepository`) — streaming block uploads/downloads via `System.IO.Pipelines`, supporting Managed Identity RBAC or connection strings.

`MarketDataDemo.Api` selects between `azure` and `s3` via the `StorageType` configuration setting.

## Project Structure

| Project | Description |
| --- | --- |
| **MarketDataDemo.Candles** | Core library — `Candle` 52-byte serialization, `ICandlesRepository`, `CandlesRepositoryBase`, and FileSystem, S3, GCS, and Azure Blob implementations |
| **MarketDataDemo.Api** | .NET 10 Native AOT Minimal API — streams OHLCV queries directly from object storage with CORS, JSON console logging, and background index polling |
| **MarketDataDemo.UI** | React 19 / TypeScript / Vite / Mantine frontend using `lightweight-charts` (deployed to Azure Static Web Apps) |
| **MarketDataDemo.KrakenLatestCollector** | One-shot batch job — fetches the latest OHLCV data from Kraken's REST API and appends it to storage |
| **MarketDataDemo.KrakenHistoricalImporter** | One-shot batch job — downloads quarterly Kraken OHLCVT archives from Google Drive, renames CSVs with start/end timestamps, and uploads them to `csv/` in S3 |
| **MarketDataDemo.CsvLoader** | Native AOT scheduled batch job — detects gaps in stored binary files and streams matching CSVs from `csv/` in S3 via `Sylvan.Data.Csv` |
| **MarketDataDemo.Tests** | xUnit unit and integration tests (uses MinIO via Testcontainers) |
| **MarketDataDemo.StressTests** | k6 ramp-up load tests targeting the candles fetch endpoint |

## API Endpoints

Endpoints exposed by `MarketDataDemo.Api`:

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/candles/{symbol}/{intervalMinutes}?from=...&to=...` | Streams a JSON array of candles (compact property names: `t`, `o`, `h`, `l`, `c`, `v`, `n`) across all overlapping files |
| `GET` | `/candles/{symbol}/{intervalMinutes}/files` | Lists indexed binary files for a symbol and interval |
| `GET` | `/candles/symbols` | Lists all available symbols with their sorted candle intervals |
| `GET` | `/candles/files` | Lists all indexed binary files with size and candle count |

In `DEBUG` builds, write/delete helper endpoints are also mapped for local development and testing: `POST /candles/{symbol}/{intervalMinutes}/bulk`, `DELETE /candles/{symbol}/{intervalMinutes}/files`, and `DELETE /candles/file`.

## Running Locally

```bash
# Start MinIO (via minio-dockercompose.yaml)
bash startMinio.sh

# Run API (appsettings.Development.json uses StorageType=s3 at http://localhost:9000)
dotnet run --project MarketDataDemo.Api

# OpenAPI / Scalar UI (Development environment)
open http://localhost:5044/scalar/v1

# Run frontend UI
cd MarketDataDemo.UI
npm install
npm run dev

# Optional data ingestion jobs
dotnet run --project MarketDataDemo.KrakenHistoricalImporter
dotnet run --project MarketDataDemo.CsvLoader
dotnet run --project MarketDataDemo.KrakenLatestCollector
```

## Running Tests

### Unit & Integration Tests (`dotnet test`)

```bash
dotnet test
```

### k6 Stress & Load Testing

With the API running locally at `http://localhost:5044`:

```bash
# Default ramp-up: 10% -> 40% -> MAX_VUS (50) -> 0 over ~4 minutes
k6 run MarketDataDemo.StressTests/candles-stress.js

# Customize target, symbol, range, and max virtual users
k6 run \
  --env BASE_URL=https://my-app.azurecontainerapps.io \
  --env SYMBOL=XBTUSD \
  --env INTERVAL=1 \
  --env FROM=2024-01-01T00:00:00Z \
  --env TO=2024-12-31T23:59:59Z \
  --env MAX_VUS=100 \
  MarketDataDemo.StressTests/candles-stress.js
```

## Terraform Deployment to Azure

The `terraform/` directory provisions the full Azure stack (see also [terraform/README.md](terraform/README.md)):

- **Azure Container App**: Hosts `MarketDataDemo.Api` (.NET 10 Native AOT, `runtime-deps:10.0-noble-chiseled`, ~50 MB image) with external ingress, CORS, and `SystemAssigned` Managed Identity.
- **Azure Static Web App**: Hosts the `MarketDataDemo.UI` SPA in the same resource group and region (default `Free` SKU).
- **Azure Blob Storage**: Storage account (`candlesdata<suffix>`) and private container (`candles-data`) with `Storage Blob Data Contributor` RBAC assigned to the Container App identity.

Deployments run automatically on push to `main` via `.github/workflows/deploy.yaml` using Azure OIDC authentication. For manual runs:

```bash
cd terraform
terraform init
terraform plan -out=deployment.plan
terraform apply deployment.plan
```

### Key Terraform Variables (`terraform/variables.tf`)

| Variable | Default | Description |
| --- | --- | --- |
| `location` | `"westeurope"` | Azure region for all resources |
| `resource_group_name` | `"market-data-demo-app-rg"` | Azure resource group name |
| `image_tag` | `"latest"` | Docker image tag (`vlahdenis/marketdatademo.api:<tag>`) |
| `env_suffix` | `""` | Optional suffix for resource names |
| `base_name` | `"market-data-demo-api"` | Base name for Container App, Static Web App, and environment |
| `static_web_app_sku_tier` / `_size` | `"Free"` | Azure Static Web App SKU tier and size |
| `additional_cors_origins` | `["http://localhost:5173", "http://localhost:3000"]` | Extra allowed CORS origins alongside the Static Web App origin |

## Current Limitations & Planned Work

- **File compaction (planned, not implemented):** Over time, incremental writes produce multiple smaller `.bin` files for the same `(symbol, interval)`. Merging them into larger consolidated files (up to ~50 MB) is planned but not implemented yet.
- **Chronological input assumption:** `StoreCandlesAsync` expects input candles in ascending chronological order; it fills gaps with flat candles but does not sort or deduplicate out-of-order streams.
- **Single writer per `(symbol, interval)`:** Concurrent writes for the same symbol and interval can race when assigning the next version number and should be serialized by the caller.
- **Storage provider wiring in the API:** `GcsCandlesRepository` and `FileSystemCandlesRepository` are implemented in `MarketDataDemo.Candles`, while `MarketDataDemo.Api` currently selects between `azure` and `s3`.
- **Eventual index visibility:** Files added externally appear in the API after the 1-minute `FileIndexPollingService` refresh cycle.

---

*Author: denisvlah*
