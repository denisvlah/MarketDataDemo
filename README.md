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




## Requirements

1. **Daily Candle Files**
   - Each day of candles will be stored in a separate file.
   - Files will be named using the date: `YYYY-MM-DD.bin` (e.g., `2024-01-01.bin`).
   - The contents of each file will be an array of `Candle` structures, sorted by timestamp in ascending order.
   - For a 1-minute interval, a full day will contain 1440 candles.
   - If no candles are present for a given time range within a day, those intervals will be omitted (files may have fewer than 1440 candles).
   - Only non-zero volume candles will be stored. If a minute has no trades, it will not have a candle in the file.

2. **Candle Size Support**
   - The system must support different candle sizes (e.g., 1 minute, 5 minutes, 1 hour).
   - Files will be stored in folders named after the candle size in minutes (e.g., `1/`, `5/`, `60/`).
   - The full path for a file will be: `{CandleSizeMinutes}/{Symbol}/{YYYY-MM-DD}.bin`.

3. **Symbol Support**
   - The system must support multiple symbols (e.g., `BTCUSD`, `ETHUSD`).
   - Files will be partitioned by symbol in the folder path: `{CandleSizeMinutes}/{Symbol}/{YYYY-MM-DD}.bin`.

4. **Binary Storage Format**
   - Files will be stored in a compact binary format.
   - Each candle will be serialized using a custom binary writer/reader for maximum performance and minimal storage footprint.

5. **Storage Backends**
   - **Local File System**: For local development and testing.
   - **AWS S3 / S3-Compatible (MinIO)**: For production and cloud-native deployments.
   - **Google Cloud Storage (GCS)**: Supported as an alternative object store backend.
   - **Azure Blob Storage**: Production storage backend with Managed Identity RBAC.

6. **Candles Repository Interface**
   - Implement an `ICandlesRepository` interface providing methods to:
     - Store a batch of candles.
     - Retrieve candles for a given symbol, candle size, and date range.
     - List available symbols and date ranges.

7. **API Layer**
   - Implement a minimal HTTP API around the `ICandlesRepository` interface.

8. **Background Merging**
   - Implement a background process to merge small candle files into larger files.

9. **CSV Data Loading**
   - On startup, the API should read candles from CSV files in the `csv/` folder and load them into the `ICandlesRepository`.
   - CSV file names follow the pattern: `{Symbol}-{CandleSizeMinutes}.csv`.
   - If data is already present in the binary files, those candles should be skipped.
   - All actions must be properly logged.

## Project Structure

| Project | Description |
|---------|-------------|
| **MarketDataDemo.Candles** | Core library — `ICandlesRepository`, binary serialization, filesystem, GCS & Azure Blob implementations |
| **MarketDataDemo.Api** | ASP.NET Minimal API — HTTP endpoints for candle storage/retrieval with CORS support |
| **MarketDataDemo.UI** | React / TypeScript / Vite frontend Single Page Application (deployed to Azure Static Web Apps) |
| **MarketDataDemo.KrakenLatestCollector** | Scheduled batch job — collects latest OHLCV data from Kraken API and stores to blob/S3 storage |
| **MarketDataDemo.KrakenHistoricalImporter** | One-shot batch job — imports full historical OHLCV data from Kraken's Google Drive archive |
| **MarketDataDemo.CsvLoader** | Scheduled batch job — fills gaps in candle data by streaming CSV files (AOT-compiled minimal API) |
| **MarketDataDemo.Tests** | xUnit tests — unit, repository, and integration tests (uses MinIO via Testcontainers) |
| **MarketDataDemo.StressTests** | k6 stress tests — ramp-up load tests targeting the candles fetch endpoint |

## Terraform Deployment to Azure (Production)

For production deployments to Azure, use the Terraform scripts in the `terraform/` directory. These scripts provision:
- **Azure Container App**: Hosts `MarketDataDemo.Api` (.NET 10 Native AOT) with ingress and CORS configuration.
- **Azure Static Web App**: Hosts `MarketDataDemo.UI` frontend SPA in the same resource group and location.
- **Azure Blob Storage**: Storage account (`candlesdata<suffix>`) and container (`candles-data`) with managed identity RBAC.

## How to Use Terraform

1. **Set Required Variables**
   - Create a `terraform.tfvars` file in the `terraform/` directory with your configuration:
   ```terraform
   location            = "westeurope"
   resource_group_name = "market-data-demo-app-rg"
   image_tag           = "latest"
   ```

2. **Terraform Commands**
   ```bash
   cd terraform
   terraform init
   terraform plan -out=deployment.plan
   terraform apply deployment.plan
   ```

## Key Terraform Variables

The following variables are defined in `terraform/variables.tf` and can be customized:

- **location** (string): Azure region where all resources (Resource Group, Container App, Static Web App, Storage) will be deployed (default: `"westeurope"`)
- **resource_group_name** (string): Name of Azure resource group for all resources (default: `"market-data-demo-app-rg"`)
- **image_tag** (string): Docker image tag to deploy (default: `"latest"`)
- **env_suffix** (string): Suffix to make resource names unique when testing (default: `""`)
- **base_name** (string): Base name for container app, static web app, and environment (default: `"market-data-demo-api"`)
- **static_web_app_sku_tier** (string): SWA SKU tier (default: `"Free"`)
- **static_web_app_sku_size** (string): SWA SKU size (default: `"Free"`)
- **additional_cors_origins** (list): Extra CORS origins permitted on the Container App API (default: `["http://localhost:5173", "http://localhost:3000"]`)

All variables can be overridden using `-var`:
```bash
terraform apply -var="base_name=custom-app-name"
```

## Running Tests

### Unit & Integration Tests (dotnet test)
```bash
# Run all tests (unit, repository, MinIO integration tests)
dotnet test
```

### k6 Stress & Load Testing
```bash
# Prerequisites: k6 installed (e.g. `brew install k6` or `sudo apt install k6`)
# Ensure the API is running at http://localhost:5044 (or customize URL via API_BASE_URL env var)

# Standard stress test (10 -> 50 -> 100 -> 200 -> 300 VUs over ~2.5 minutes)
k6 run candles-stress.js

# Target a different host (e.g., Azure Container App or custom port)
API_BASE_URL=https://my-app.azurecontainerapps.io/candles k6 run candles-stress.js

# Run with web dashboard (k6 v0.49+)
k6 run --out web-dashboard candles-stress.js
```

## Running Locally

```bash
# Start MinIO only
bash startMinio.sh

# Run API (uses appsettings.Development.json -> localhost:7000)
dotnet run --project MarketDataDemo.Api

# API Reference (Scalar/Swagger)
open http://localhost:5044/scalar

# Run frontend UI
cd MarketDataDemo.UI
npm install
npm run dev

# Run collector
dotnet run --project MarketDataDemo.KrakenLatestCollector

# Run CSV loader (fill data gaps from CSV)
dotnet run --project MarketDataDemo.CsvLoader
```

## Design Decisions

- **Folder Structure**: `{CandleSizeMinutes}/{Symbol}/{YYYY-MM-DD}.bin` allows efficient querying of date ranges without reading unnecessary files.
- **Binary Format**: Raw binary serialization avoids the overhead of JSON/Protobuf while keeping candle records small (36 bytes each: `long Timestamp`, `double Open, High, Low, Close, Volume`, `int Count`).
- **GCS & Azure Storage**: Alongside S3 and filesystem repositories, GCS and Azure Blob Storage implementations are provided so the same core library can run on AWS, GCP, or Azure without code modifications.
- **Native AOT**: `MarketDataDemo.Api` and `MarketDataDemo.CsvLoader` are compiled with Native AOT for minimal image sizes (~20MB) and instant cold-start times.
- **Daily Partitioning**: Queries spanning multiple days simply fetch the relevant daily files concurrently.
- **Dynamic File Discovery**: Endpoint `GET /candles/files` inspects all daily partitions to return the exact list of available symbols and candle sizes dynamically.

### What is Not Checked

1. **Data Completeness**:
   - The system does not verify that all expected candles are present in a file. Missing intervals (e.g., zero volume) are intentionally allowed.

2. **Strict Time Ordering on Ingestion**:
   - Ingested candle arrays are expected to be ordered by timestamp, but deduplication and sorting are handled during repository write operations.

3. **Multi-Writer Concurrency**:
   - Assumes one writer per symbol/interval/day at a time. Simultaneous writes to the same daily file should be coordinated by the caller or batch merge process.

---

### Understanding the 36-Byte Binary Format

Each candle record in the daily `.bin` file is 36 bytes:

```
[Timestamp: 8B] [Open: 8B] [High: 8B] [Low: 8B] [Close: 8B] [Volume: 8B] [Count: 4B] = 36 bytes
```

This means:
- **1 Day of 1-minute candles** (1440 entries) $\approx 51.84 \text{ KB}$
- **1 Month** $\approx 1.55 \text{ MB}$
- **1 Year** $\approx 18.9 \text{ MB}$

---

*Last updated: April 15, 2026*
*Author: denisvlah*
