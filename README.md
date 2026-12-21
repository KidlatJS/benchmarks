# kidlat benchmarks

Unbiased HTTP framework benchmarks by [kidlat](https://github.com/KidlatJS/kidlat).
Results are generated automatically every hour on a dedicated GitHub Actions runner and committed back to this repository, so the tables below always reflect the current state of every framework version pinned in `package.json`.

## Method

Each framework is started in a child process with `NODE_ENV=production` and
`logger: false` (where applicable). Requests are fired by
[autocannon](https://github.com/mcollina/autocannon) from the same machine:

| Setting | Value |
| :-- | --: |
| Connections | 100 |
| Pipelining | 10 |
| Warm-up | 5 s |
| Measured duration | 40 s |
| Rounds | 1 (median of all rounds reported) |

Three scenarios are measured for every framework:

| Scenario | Route | Purpose |
| :-- | :-- | :-- |
| **json** | `GET /` | Minimal JSON response — measures routing + serialization overhead |
| **params** | `GET /user/:id` | Dynamic route parameter extraction |
| **post** | `POST /echo` | JSON body parse → echo — measures body ingestion throughput |

Every framework must return a **byte-for-byte correct** JSON response that
passes a deep-equality check before it is admitted to the benchmark.
Frameworks that fail verification or crash are marked `failed`.

The baseline for the `vs node:http` column is the plain `node:http` module
with hand-written routing and no third-party dependencies.

## Frameworks

| Framework | Version | Notes |
| :-- | :-- | :-- |
| **kidlat** | latest | Native C++ HTTP layer; focus of this benchmark |
| node:http | — | Node built-in baseline |
| fastify | latest | Schema-validated, plugin ecosystem |
| express | latest | |
| koa | latest | |
| hapi | latest | |
| hono | latest | Multi-runtime (Node / Deno / Bun / Workers) |
| h3 | latest | Used by Nitro / Nuxt |
| polka | latest | Minimal express-compatible |
| restify | latest | REST-specific |
| 0http | latest | |
| tinyhttp | latest | |
| hyper-express | latest | uWebSockets.js wrapper |
| uWebSockets.js | latest | Raw uWS (baseline for native tier) |

## Results

<!-- results:start -->
Run on 12/22/2026, 06:27:39 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 162,362 | 163,206 | 124,995 | 149,063 | 280% |
| 2 | **kidlat** | 2.6.0 | 138,258 | 137,836 | 148,510 | 141,450 | 265% |
| 3 | hyper-express | 7.0.2 | 152,237 | 142,078 | 72,695 | 116,283 | 218% |
| 4 | 0http | 5.2.0 | 72,590 | 71,651 | 36,530 | 57,489 | 108% |
| 5 | node-http | 22.24.0 | 67,690 | 68,296 | 32,785 | 53,317 | 100% |
| 6 | fastify | 5.12.7 | 68,379 | 66,524 | 30,503 | 51,770 | 97% |
| 7 | hono | 4.13.13 | 67,342 | 65,114 | 28,646 | 50,081 | 94% |
| 8 | h3 | 2.0.2 | 66,551 | 63,614 | 29,559 | 50,019 | 94% |
| 9 | polka | 0.5.2 | 68,569 | 65,931 | 26,634 | 49,380 | 93% |
| 10 | restify | 12.0.0 | 51,385 | 50,305 | 22,800 | 38,916 | 73% |
| 11 | koa | 3.2.1 | 49,640 | 48,570 | 18,930 | 35,737 | 67% |
| 12 | hapi | 21.4.10 | 46,936 | 45,042 | 15,192 | 31,787 | 60% |
| 13 | tinyhttp | 3.0.11 | 36,286 | 34,783 | 19,750 | 29,212 | 55% |
| 14 | express | 5.3.0 | 15,882 | 15,858 | 8,934 | 13,104 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 162,362 | 5.60 | 10.00 | 24.31 | 5.9 | 57 | 0 | 240% |
| 2 | hyper-express | 152,237 | 6.12 | 10.00 | 20.33 | 6.7 | 78 | 0 | 225% |
| 3 | **kidlat** | 138,258 | 6.76 | 10.00 | 25.98 | 6.9 | 63 | 0 | 204% |
| 4 | 0http | 72,590 | 13.28 | 25.00 | 12.94 | 14.1 | 103 | 0 | 107% |
| 5 | polka | 68,569 | 14.09 | 27.00 | 12.23 | 14.7 | 101 | 0 | 101% |
| 6 | fastify | 68,379 | 14.11 | 27.00 | 12.26 | 14.7 | 105 | 0 | 101% |
| 7 | node-http | 67,690 | 14.25 | 25.00 | 13.30 | 14.9 | 106 | 0 | 100% |
| 8 | hono | 67,342 | 14.32 | 28.00 | 11.05 | 14.9 | 104 | 0 | 99% |
| 9 | h3 | 66,551 | 14.50 | 27.00 | 11.68 | 15.1 | 108 | 0 | 98% |
| 10 | restify | 51,385 | 18.99 | 40.00 | 9.26 | 19.6 | 113 | 0 | 76% |
| 11 | koa | 49,640 | 19.66 | 40.00 | 8.85 | 20.3 | 113 | 0 | 73% |
| 12 | hapi | 46,936 | 20.83 | 44.00 | 10.47 | 21.6 | 126 | 0 | 69% |
| 13 | tinyhttp | 36,286 | 27.06 | 57.00 | 6.13 | 40.1 | 174 | 0 | 54% |
| 14 | express | 15,882 | 62.42 | 84.00 | 2.83 | 74.1 | 167 | 0 | 23% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 163,206 | 5.49 | 10.00 | 23.51 | 6.0 | 59 | 0 | 239% |
| 2 | hyper-express | 142,078 | 6.47 | 12.00 | 18.16 | 7.2 | 79 | 0 | 208% |
| 3 | **kidlat** | 137,836 | 6.81 | 10.00 | 25.11 | 6.9 | 64 | 0 | 202% |
| 4 | 0http | 71,651 | 13.47 | 25.00 | 12.37 | 14.2 | 107 | 0 | 105% |
| 5 | node-http | 68,296 | 14.12 | 25.00 | 12.96 | 14.7 | 110 | 0 | 100% |
| 6 | fastify | 66,524 | 14.51 | 30.00 | 11.55 | 15.1 | 110 | 0 | 97% |
| 7 | polka | 65,931 | 14.67 | 28.00 | 11.38 | 15.2 | 107 | 0 | 97% |
| 8 | hono | 65,114 | 14.84 | 31.00 | 10.31 | 15.4 | 109 | 0 | 95% |
| 9 | h3 | 63,614 | 15.26 | 32.00 | 10.80 | 15.8 | 112 | 0 | 93% |
| 10 | restify | 50,305 | 19.37 | 41.00 | 8.78 | 20.0 | 124 | 0 | 74% |
| 11 | koa | 48,570 | 20.10 | 42.00 | 8.38 | 20.7 | 121 | 0 | 71% |
| 12 | hapi | 45,042 | 21.68 | 48.00 | 9.79 | 22.5 | 139 | 0 | 66% |
| 13 | tinyhttp | 34,783 | 28.25 | 57.00 | 5.67 | 42.1 | 182 | 0 | 51% |
| 14 | express | 15,858 | 62.52 | 86.00 | 2.74 | 73.4 | 166 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 148,510 | 6.27 | 11.00 | 73.93 | 6.6 | 67 | 0 | 453% |
| 2 | uws | 124,995 | 7.40 | 13.00 | 57.45 | 8.2 | 67 | 0 | 381% |
| 3 | hyper-express | 72,695 | 13.28 | 21.00 | 32.24 | 14.2 | 100 | 0 | 222% |
| 4 | 0http | 36,530 | 26.86 | 57.00 | 17.84 | 28.4 | 107 | 0 | 111% |
| 5 | node-http | 32,785 | 30.00 | 65.00 | 16.60 | 30.9 | 113 | 0 | 100% |
| 6 | fastify | 30,503 | 32.28 | 66.00 | 14.92 | 33.2 | 105 | 0 | 93% |
| 7 | h3 | 29,559 | 33.33 | 69.00 | 14.35 | 34.3 | 113 | 0 | 90% |
| 8 | hono | 28,646 | 34.39 | 75.00 | 13.58 | 35.4 | 116 | 0 | 87% |
| 9 | polka | 26,634 | 37.03 | 75.00 | 13.01 | 38.3 | 107 | 0 | 81% |
| 10 | restify | 22,800 | 43.35 | 79.00 | 11.18 | 44.5 | 112 | 0 | 70% |
| 11 | tinyhttp | 19,750 | 50.13 | 80.00 | 11.02 | 67.7 | 186 | 0 | 60% |
| 12 | koa | 18,930 | 52.30 | 85.00 | 9.24 | 53.7 | 118 | 0 | 58% |
| 13 | hapi | 15,192 | 65.27 | 99.00 | 7.78 | 66.5 | 139 | 0 | 46% |
| 14 | express | 8,934 | 111.31 | 149.00 | 4.36 | 127.2 | 176 | 0 | 27% |

<!-- results:end -->

## Running locally

```sh
# full run (~20 min)
npm run bench

# quick smoke test (10 s per framework, 3 rounds)
node benchmarks.js -d 10 -r 3

# single framework or scenario
node benchmarks.js --only kidlat,fastify
node benchmarks.js --scenarios json,post

# re-render tables from the last saved result without re-running
npm run compare
```

Results are written to `results/<timestamp>.json`, `results/latest.json`, and
`RESULTS.md`. The README tables above are also updated in place between the
`<!-- results:start -->` and `<!-- results:end -->` markers.

## Reproducing on your hardware

Clone the repo, install dependencies, and run:

```sh
git clone https://github.com/KidlatJS/benchmarks
cd benchmarks
npm install
npm run bench
```

Numbers will differ by machine. The GitHub Actions runner used for the
automated results is documented in the workflow file at
`.github/workflows/benchmark.yml`.

## License

MIT
