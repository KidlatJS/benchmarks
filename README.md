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
Run on 12/25/2026, 18:07:25 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 160,541 | 163,379 | 129,526 | 150,330 | 297% |
| 2 | **kidlat** | 2.6.0 | 135,751 | 140,032 | 152,393 | 142,554 | 281% |
| 3 | hyper-express | 7.0.2 | 141,368 | 138,090 | 71,585 | 111,801 | 221% |
| 4 | node-http | 22.24.0 | 65,522 | 63,049 | 31,442 | 50,644 | 100% |
| 5 | polka | 0.5.2 | 69,028 | 65,831 | 27,796 | 50,174 | 99% |
| 6 | fastify | 5.12.7 | 64,388 | 66,078 | 29,148 | 49,868 | 98% |
| 7 | h3 | 2.0.2 | 64,189 | 61,945 | 29,654 | 49,036 | 97% |
| 8 | 0http | 5.2.0 | 59,995 | 58,127 | 31,813 | 48,051 | 95% |
| 9 | hono | 4.13.13 | 61,105 | 60,803 | 26,769 | 46,332 | 91% |
| 10 | restify | 12.0.0 | 49,862 | 49,706 | 23,064 | 38,521 | 76% |
| 11 | koa | 3.2.1 | 49,300 | 48,439 | 19,530 | 35,996 | 71% |
| 12 | hapi | 21.4.10 | 45,370 | 43,450 | 15,222 | 31,075 | 61% |
| 13 | tinyhttp | 3.0.11 | 37,318 | 36,618 | 19,856 | 30,050 | 59% |
| 14 | express | 5.3.0 | 15,633 | 15,897 | 8,778 | 12,969 | 26% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 160,541 | 5.66 | 10.00 | 24.04 | 6.0 | 57 | 0 | 245% |
| 2 | hyper-express | 141,368 | 6.48 | 11.00 | 18.87 | 7.2 | 70 | 0 | 216% |
| 3 | **kidlat** | 135,751 | 7.00 | 11.00 | 25.51 | 7.1 | 62 | 0 | 207% |
| 4 | polka | 69,028 | 14.02 | 27.00 | 12.31 | 14.6 | 99 | 0 | 105% |
| 5 | node-http | 65,522 | 14.75 | 29.00 | 12.87 | 15.4 | 105 | 0 | 100% |
| 6 | fastify | 64,388 | 15.02 | 28.00 | 11.54 | 15.6 | 105 | 0 | 98% |
| 7 | h3 | 64,189 | 15.07 | 30.00 | 11.26 | 15.7 | 104 | 0 | 98% |
| 8 | hono | 61,105 | 15.88 | 34.00 | 10.02 | 16.5 | 104 | 0 | 93% |
| 9 | 0http | 59,995 | 16.19 | 35.00 | 10.70 | 21.9 | 146 | 0 | 92% |
| 10 | restify | 49,862 | 19.56 | 40.00 | 8.99 | 20.2 | 113 | 0 | 76% |
| 11 | koa | 49,300 | 19.78 | 41.00 | 8.79 | 20.4 | 115 | 0 | 75% |
| 12 | hapi | 45,370 | 21.54 | 46.00 | 10.12 | 22.4 | 116 | 0 | 69% |
| 13 | tinyhttp | 37,318 | 26.29 | 54.00 | 6.30 | 38.8 | 182 | 0 | 57% |
| 14 | express | 15,633 | 63.43 | 87.00 | 2.79 | 74.6 | 175 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 163,379 | 5.45 | 10.00 | 23.53 | 6.0 | 59 | 0 | 259% |
| 2 | **kidlat** | 140,032 | 6.55 | 10.00 | 25.50 | 6.8 | 63 | 0 | 222% |
| 3 | hyper-express | 138,090 | 6.73 | 11.00 | 17.65 | 7.4 | 78 | 0 | 219% |
| 4 | fastify | 66,078 | 14.62 | 28.00 | 11.47 | 15.2 | 111 | 0 | 105% |
| 5 | polka | 65,831 | 14.67 | 28.00 | 11.36 | 15.3 | 105 | 0 | 104% |
| 6 | node-http | 63,049 | 15.37 | 31.00 | 11.97 | 15.9 | 110 | 0 | 100% |
| 7 | h3 | 61,945 | 15.66 | 31.00 | 10.52 | 16.2 | 109 | 0 | 98% |
| 8 | hono | 60,803 | 15.95 | 32.00 | 9.63 | 16.6 | 109 | 0 | 96% |
| 9 | 0http | 58,127 | 16.71 | 37.00 | 10.03 | 22.5 | 147 | 0 | 92% |
| 10 | restify | 49,706 | 19.61 | 40.00 | 8.68 | 20.2 | 123 | 0 | 79% |
| 11 | koa | 48,439 | 20.16 | 41.00 | 8.36 | 20.8 | 124 | 0 | 77% |
| 12 | hapi | 43,450 | 22.51 | 47.00 | 9.45 | 23.4 | 135 | 0 | 69% |
| 13 | tinyhttp | 36,618 | 26.81 | 55.00 | 5.97 | 39.5 | 181 | 0 | 58% |
| 14 | express | 15,897 | 62.37 | 87.00 | 2.74 | 73.6 | 175 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 152,393 | 6.19 | 10.00 | 75.86 | 6.4 | 68 | 0 | 485% |
| 2 | uws | 129,526 | 7.26 | 13.00 | 59.54 | 7.9 | 67 | 0 | 412% |
| 3 | hyper-express | 71,585 | 13.46 | 22.00 | 31.74 | 14.6 | 100 | 0 | 228% |
| 4 | 0http | 31,813 | 30.93 | 68.00 | 15.53 | 42.1 | 167 | 0 | 101% |
| 5 | node-http | 31,442 | 31.30 | 66.00 | 15.92 | 32.5 | 111 | 0 | 100% |
| 6 | h3 | 29,654 | 33.21 | 68.00 | 14.39 | 34.3 | 104 | 0 | 94% |
| 7 | fastify | 29,148 | 33.78 | 72.00 | 14.26 | 34.9 | 115 | 0 | 93% |
| 8 | polka | 27,796 | 35.46 | 71.00 | 13.57 | 36.7 | 102 | 0 | 88% |
| 9 | hono | 26,769 | 36.84 | 74.00 | 12.69 | 38.1 | 114 | 0 | 85% |
| 10 | restify | 23,064 | 42.84 | 79.00 | 11.31 | 44.1 | 115 | 0 | 73% |
| 11 | tinyhttp | 19,856 | 49.84 | 80.00 | 11.08 | 67.4 | 186 | 0 | 63% |
| 12 | koa | 19,530 | 50.67 | 86.00 | 9.54 | 52.1 | 123 | 0 | 62% |
| 13 | hapi | 15,222 | 65.15 | 99.00 | 7.80 | 66.4 | 136 | 0 | 48% |
| 14 | express | 8,778 | 113.23 | 151.00 | 4.29 | 129.7 | 176 | 0 | 28% |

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
