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
Run on 11/30/2026, 01:36:15 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 189,725 | 190,138 | 159,242 | 179,095 | 252% |
| 2 | **kidlat** | 2.6.0 | 166,227 | 173,770 | 193,152 | 177,361 | 249% |
| 3 | hyper-express | 7.0.2 | 187,453 | 175,267 | 102,045 | 149,668 | 210% |
| 4 | node-http | 22.23.5 | 84,754 | 84,518 | 50,382 | 71,197 | 100% |
| 5 | h3 | 2.0.2 | 85,910 | 82,654 | 49,271 | 70,464 | 99% |
| 6 | fastify | 5.12.7 | 80,739 | 82,157 | 50,052 | 69,244 | 97% |
| 7 | polka | 0.5.2 | 84,051 | 82,344 | 45,874 | 68,220 | 96% |
| 8 | hono | 4.13.13 | 82,683 | 78,512 | 43,517 | 65,615 | 92% |
| 9 | restify | 12.0.0 | 69,976 | 71,948 | 38,653 | 57,949 | 81% |
| 10 | 0http | 5.2.0 | 68,061 | 70,297 | 40,335 | 57,788 | 81% |
| 11 | koa | 3.2.1 | 64,185 | 63,997 | 34,176 | 51,972 | 73% |
| 12 | hapi | 21.4.10 | 64,105 | 63,894 | 29,944 | 49,685 | 70% |
| 13 | tinyhttp | 3.0.11 | 48,302 | 46,666 | 29,697 | 40,603 | 57% |
| 14 | express | 5.3.0 | 21,799 | 21,868 | 15,123 | 19,318 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 189,725 | 4.99 | 7.00 | 28.41 | 5.1 | 58 | 0 | 224% |
| 2 | hyper-express | 187,453 | 5.01 | 7.00 | 25.03 | 5.5 | 79 | 0 | 221% |
| 3 | **kidlat** | 166,227 | 5.45 | 8.00 | 31.23 | 5.6 | 63 | 0 | 196% |
| 4 | h3 | 85,910 | 11.15 | 21.00 | 15.07 | 11.7 | 103 | 0 | 101% |
| 5 | node-http | 84,754 | 11.29 | 22.00 | 16.65 | 11.9 | 103 | 0 | 100% |
| 6 | polka | 84,051 | 11.41 | 22.00 | 14.99 | 11.9 | 99 | 0 | 99% |
| 7 | hono | 82,683 | 11.60 | 22.00 | 13.56 | 12.2 | 106 | 0 | 98% |
| 8 | fastify | 80,739 | 11.87 | 23.00 | 14.48 | 12.5 | 109 | 0 | 95% |
| 9 | restify | 69,976 | 13.79 | 28.00 | 12.61 | 14.4 | 114 | 0 | 83% |
| 10 | 0http | 68,061 | 14.19 | 29.00 | 12.14 | 19.2 | 153 | 0 | 80% |
| 11 | koa | 64,185 | 15.09 | 29.00 | 11.45 | 15.7 | 120 | 0 | 76% |
| 12 | hapi | 64,105 | 15.10 | 30.00 | 14.31 | 15.8 | 127 | 0 | 76% |
| 13 | tinyhttp | 48,302 | 20.20 | 41.00 | 8.15 | 32.2 | 192 | 0 | 57% |
| 14 | express | 21,799 | 45.36 | 85.00 | 3.89 | 54.1 | 190 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 190,138 | 4.97 | 7.00 | 27.38 | 5.1 | 60 | 0 | 225% |
| 2 | hyper-express | 175,267 | 5.14 | 8.00 | 22.40 | 5.8 | 79 | 0 | 207% |
| 3 | **kidlat** | 173,770 | 5.22 | 8.00 | 31.65 | 5.4 | 64 | 0 | 206% |
| 4 | node-http | 84,518 | 11.30 | 22.00 | 16.04 | 11.9 | 107 | 0 | 100% |
| 5 | h3 | 82,654 | 11.60 | 23.00 | 14.03 | 12.1 | 109 | 0 | 98% |
| 6 | polka | 82,344 | 11.65 | 23.00 | 14.21 | 12.2 | 105 | 0 | 97% |
| 7 | fastify | 82,157 | 11.67 | 22.00 | 14.26 | 12.2 | 114 | 0 | 97% |
| 8 | hono | 78,512 | 12.25 | 24.00 | 12.43 | 12.8 | 110 | 0 | 93% |
| 9 | restify | 71,948 | 13.39 | 27.00 | 12.56 | 14.0 | 125 | 0 | 85% |
| 10 | 0http | 70,297 | 13.73 | 29.00 | 12.13 | 18.6 | 153 | 0 | 83% |
| 11 | koa | 63,997 | 15.13 | 30.00 | 11.05 | 15.7 | 129 | 0 | 76% |
| 12 | hapi | 63,894 | 15.15 | 29.00 | 13.89 | 15.9 | 141 | 0 | 76% |
| 13 | tinyhttp | 46,666 | 20.93 | 42.00 | 7.61 | 33.8 | 192 | 0 | 55% |
| 14 | express | 21,868 | 45.21 | 83.00 | 3.77 | 53.5 | 194 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 193,152 | 4.74 | 7.00 | 96.15 | 5.1 | 67 | 0 | 383% |
| 2 | uws | 159,242 | 5.82 | 9.00 | 73.20 | 6.5 | 67 | 0 | 316% |
| 3 | hyper-express | 102,045 | 9.35 | 13.00 | 45.25 | 10.2 | 99 | 0 | 203% |
| 4 | node-http | 50,382 | 19.33 | 42.00 | 25.51 | 20.2 | 112 | 0 | 100% |
| 5 | fastify | 50,052 | 19.48 | 43.00 | 24.49 | 20.3 | 116 | 0 | 99% |
| 6 | h3 | 49,271 | 19.81 | 46.00 | 23.92 | 20.5 | 117 | 0 | 98% |
| 7 | polka | 45,874 | 21.29 | 49.00 | 22.40 | 22.2 | 110 | 0 | 91% |
| 8 | hono | 43,517 | 22.48 | 51.00 | 20.63 | 23.6 | 110 | 0 | 86% |
| 9 | 0http | 40,335 | 24.29 | 53.00 | 19.69 | 33.7 | 180 | 0 | 80% |
| 10 | restify | 38,653 | 25.36 | 59.00 | 18.95 | 26.2 | 124 | 0 | 77% |
| 11 | koa | 34,176 | 28.76 | 66.00 | 16.69 | 29.8 | 118 | 0 | 68% |
| 12 | hapi | 29,944 | 32.88 | 69.00 | 15.33 | 33.8 | 142 | 0 | 59% |
| 13 | tinyhttp | 29,697 | 33.17 | 71.00 | 16.57 | 49.8 | 196 | 0 | 59% |
| 14 | express | 15,123 | 65.56 | 88.00 | 7.38 | 77.6 | 196 | 0 | 30% |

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
