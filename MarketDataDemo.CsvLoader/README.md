# MarketDataDemo.CsvLoader

A .NET 10 Native AOT batch service that detects missing time ranges (gaps) in the binary candles repository and fills them by streaming matching OHLCV CSV files directly from S3 using [`Sylvan.Data.Csv`](https://github.com/MarkPflug/Sylvan).

## How It Works

1. Loads the shared job configuration from `config/kraken-collector-config.csv` via `ICandlesRepository.GetJobConfigAsync()`.
2. Rebuilds the repository's in-memory `.bin` file index via `ICandlesRepository.RebuildFileIndexAsync()`.
3. Lists CSV object keys under the `csv/` prefix in the shared S3 bucket (filenames only—no files are downloaded up front).
4. Processes each `(symbol, interval)` job concurrently, throttled by `SemaphoreSlim` (`WORKERS` env var, default `1`):
   - Computes gaps starting from the job's `StartDate` via `ICandlesRepository.GetGaps(symbol, intervalMinutes, minDate)`.
   - Matches CSV filenames against both `AssetPair` and `KrakenPair` (with `/` stripped, case-insensitive).
   - For each gap, opens every overlapping CSV stream directly from S3 (up to 3 attempts with exponential backoff on open errors).
   - Streams and filters records within `[gapStart, gapEnd)` via `CsvCandleReader.ReadCandlesAsync`, passing them directly to `ICandlesRepository.StoreCandlesAsync()`.
   - Updates the `/health` progress timestamp after each stored batch.
5. Sets `Environment.ExitCode` (`0` on success, `2` if any job fails) and stops the host.

> **Note:** Versioning and flat-candle gap filling are handled by `ICandlesRepository` when storing candles. Enumerator reuse across multiple consecutive gaps in the same CSV file is currently noted as a `// TODO` (`YieldCandlesForGap`) in `GapFillingService.cs`; the current implementation opens the CSV stream per gap and filters with `FilterCandlesForGap`.

## CSV Storage & Format

### Shared S3 Bucket Layout

All data lives in a single bucket configured via `S3Candles:Bucket`:

- `candles/` — output binary candle files
- `csv/` — source CSV files
- `config/kraken-collector-config.csv` — shared job configuration

### File Naming Convention

```text
{Symbol}_{IntervalMinutes}_{StartDateTime}_{EndDateTime}.csv
```

- **`Symbol`**: Letters only, without slashes (e.g., `ETHEUR`, `BTCUSD`, `XBTUSD`)
- **`IntervalMinutes`**: Candle size in minutes (e.g., `1`, `5`, `60`, `1440`)
- **`StartDateTime` / `EndDateTime`**: UTC timestamps in `yyyy-MM-dd HH:mm:ss` format

**Example:** `ETHEUR_60_2024-01-01 00:00:00_2024-12-31 23:59:59.csv`

Files that do not match this pattern are skipped.

### Symbol Matching

Config entries may contain slashes (e.g., `ETH/EUR`) or use a different Kraken ticker name (e.g., `BTCUSD` vs. `XBTUSD`). For each job, the loader strips `/` and matches CSV filenames against both `AssetPair` and `KrakenPair` (case-insensitive).

### Row Format

- **No header row**, sorted by timestamp ascending
- **7 fixed columns:**
  1. `Timestamp` (`int32`) — Unix seconds (UTC)
  2. `Open` (`double`)
  3. `High` (`double`)
  4. `Low` (`double`)
  5. `Close` (`double`)
  6. `Volume` (`double`)
  7. `TradeCount` (`int32`)

```csv
1704067200,52000.50,52150.75,51900.25,52100.00,150000,42
```

## Configuration

### Job Configuration (`config/kraken-collector-config.csv`)

Headerless CSV with 4 columns:

```csv
BTCUSD,XBTUSD,60,2024-01-01
ETHUSD,ETHUSD,1440,2024-06-01
SOLUSD,SOLUSD,15,2025-01-01
```

Columns: `AssetPair`, `KrakenPair`, `IntervalMinutes`, `StartDate` (`yyyy-MM-dd`, used as `minDate` for `GetGaps`).

### Environment Variables

- **`WORKERS`** (optional, default `1`): Maximum number of `(symbol, interval)` jobs processed concurrently.
- **`ASPNETCORE_ENVIRONMENT`**: Controls which `appsettings*.json` file is loaded (e.g., `Development`, `Production`).

### S3 Settings

Configured via `appsettings.json` or environment variables (using `:` → `__`):

- `S3Candles:Bucket` — shared bucket name
- `S3Candles:Prefix` — prefix for binary candle files (e.g., `candles`)
- `S3Candles:AWS:AccessKey` / `SecretKey` / `Region` — AWS or MinIO credentials and region
- `S3Candles:AWS:Url` *(optional)* — custom S3-compatible endpoint (e.g., `http://localhost:9000` for local MinIO); enables path-style HTTP addressing

Example `appsettings.Development.json`:

```json
{
  "S3Candles": {
    "Bucket": "candles-data",
    "Prefix": "candles",
    "AWS": {
      "AccessKey": "minioadmin",
      "SecretKey": "minioadmin",
      "Region": "us-east-1",
      "Url": "http://localhost:9000"
    }
  }
}
```

## Running Locally

```bash
# Start MinIO (via minio-dockercompose.yaml)
bash startMinio.sh

# Run CsvLoader (listens on http://localhost:5043 in Development)
WORKERS=4 dotnet run --project MarketDataDemo.CsvLoader

# Check health while running
curl http://localhost:5043/health

# Build Native AOT Release binary
dotnet build MarketDataDemo.CsvLoader -c Release
```

## Health Check & Exit Codes

### `/health` Endpoint

Implemented by `GapFillingHealthCheck`:

- **`200 Healthy`**: Progress was reported within the last 5 minutes.
- **`503 Unhealthy`**: No progress has been reported for more than 5 minutes.

### Exit Codes

- **`0`**: All jobs finished (missing CSV coverage for a gap is logged and does not fail the run).
- **`1`**: Critical startup failure (missing S3 configuration or unable to load `kraken-collector-config.csv`).
- **`2`**: Runtime failure while processing one or more jobs (e.g., S3 open failure after 3 retries, corrupt stream, or repository write error). Re-running safely skips ranges already written.
