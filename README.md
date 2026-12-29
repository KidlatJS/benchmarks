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
Run on 12/29/2026, 08:54:36 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 110,850 | 115,450 | 88,098 | 104,079 | 316% |
| 2 | **kidlat** | 2.6.0 | 102,606 | 97,567 | 112,011 | 103,891 | 316% |
| 3 | hyper-express | 7.0.2 | 101,686 | 100,054 | 46,014 | 77,648 | 236% |
| 4 | 0http | 5.2.0 | 44,513 | 45,050 | 19,625 | 34,015 | 103% |
| 5 | node-http | 22.24.0 | 44,435 | 44,305 | 18,091 | 32,901 | 100% |
| 6 | fastify | 5.12.7 | 44,235 | 42,760 | 17,155 | 31,896 | 97% |
| 7 | polka | 0.5.2 | 45,560 | 42,726 | 15,728 | 31,284 | 95% |
| 8 | h3 | 2.0.2 | 42,674 | 39,620 | 16,982 | 30,621 | 93% |
| 9 | hono | 4.13.13 | 42,381 | 40,982 | 16,472 | 30,585 | 93% |
| 10 | restify | 12.0.0 | 32,557 | 32,131 | 12,447 | 23,526 | 72% |
| 11 | koa | 3.2.1 | 30,413 | 29,965 | 11,047 | 21,593 | 66% |
| 12 | hapi | 21.4.10 | 31,318 | 29,952 | 9,425 | 20,677 | 63% |
| 13 | tinyhttp | 3.0.11 | 23,370 | 23,399 | 12,022 | 18,733 | 57% |
| 14 | express | 5.3.0 | 11,278 | 10,861 | 5,947 | 8,998 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 110,850 | 8.54 | 16.00 | 16.60 | 8.5 | 57 | 0 | 249% |
| 2 | **kidlat** | 102,606 | 9.29 | 15.00 | 19.28 | 9.4 | 63 | 0 | 231% |
| 3 | hyper-express | 101,686 | 9.39 | 19.00 | 13.58 | 10.0 | 70 | 0 | 229% |
| 4 | polka | 45,560 | 21.44 | 38.00 | 8.12 | 22.1 | 97 | 0 | 103% |
| 5 | 0http | 44,513 | 21.97 | 54.00 | 7.94 | 27.9 | 145 | 0 | 100% |
| 6 | node-http | 44,435 | 22.03 | 45.00 | 8.73 | 22.6 | 105 | 0 | 100% |
| 7 | fastify | 44,235 | 22.12 | 41.00 | 7.93 | 22.7 | 107 | 0 | 100% |
| 8 | h3 | 42,674 | 22.92 | 48.00 | 7.49 | 23.5 | 105 | 0 | 96% |
| 9 | hono | 42,381 | 23.09 | 41.00 | 6.95 | 23.7 | 103 | 0 | 95% |
| 10 | restify | 32,557 | 30.20 | 61.00 | 5.87 | 30.9 | 114 | 0 | 73% |
| 11 | hapi | 31,318 | 31.42 | 63.00 | 6.99 | 32.3 | 119 | 0 | 70% |
| 12 | koa | 30,413 | 32.38 | 64.00 | 5.42 | 33.1 | 116 | 0 | 68% |
| 13 | tinyhttp | 23,370 | 42.26 | 89.00 | 3.95 | 57.1 | 171 | 0 | 53% |
| 14 | express | 11,278 | 88.08 | 124.00 | 2.01 | 99.4 | 154 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 115,450 | 8.34 | 15.00 | 16.62 | 8.4 | 59 | 0 | 261% |
| 2 | hyper-express | 100,054 | 9.44 | 18.00 | 12.79 | 10.2 | 79 | 0 | 226% |
| 3 | **kidlat** | 97,567 | 9.77 | 17.00 | 17.77 | 9.5 | 63 | 0 | 220% |
| 4 | 0http | 45,050 | 21.70 | 49.00 | 7.78 | 27.6 | 145 | 0 | 102% |
| 5 | node-http | 44,305 | 22.08 | 40.00 | 8.41 | 22.6 | 110 | 0 | 100% |
| 6 | fastify | 42,760 | 22.87 | 49.00 | 7.42 | 23.5 | 111 | 0 | 97% |
| 7 | polka | 42,726 | 22.88 | 43.00 | 7.38 | 23.5 | 103 | 0 | 96% |
| 8 | hono | 40,982 | 23.89 | 42.00 | 6.49 | 24.5 | 108 | 0 | 92% |
| 9 | h3 | 39,620 | 24.72 | 51.00 | 6.73 | 25.3 | 110 | 0 | 89% |
| 10 | restify | 32,131 | 30.61 | 59.00 | 5.61 | 31.3 | 124 | 0 | 73% |
| 11 | koa | 29,965 | 32.88 | 64.00 | 5.17 | 33.5 | 126 | 0 | 68% |
| 12 | hapi | 29,952 | 32.87 | 67.00 | 6.51 | 33.7 | 119 | 0 | 68% |
| 13 | tinyhttp | 23,399 | 42.23 | 82.00 | 3.82 | 56.5 | 172 | 0 | 53% |
| 14 | express | 10,861 | 91.49 | 126.00 | 1.87 | 102.2 | 153 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 112,011 | 8.41 | 15.00 | 55.76 | 8.8 | 68 | 0 | 619% |
| 2 | uws | 88,098 | 10.73 | 20.00 | 40.50 | 11.6 | 67 | 0 | 487% |
| 3 | hyper-express | 46,014 | 21.17 | 35.00 | 20.40 | 22.2 | 101 | 0 | 254% |
| 4 | 0http | 19,625 | 50.45 | 105.00 | 9.58 | 61.4 | 161 | 0 | 108% |
| 5 | node-http | 18,091 | 54.75 | 89.00 | 9.16 | 55.9 | 107 | 0 | 100% |
| 6 | fastify | 17,155 | 57.76 | 87.00 | 8.39 | 59.0 | 109 | 0 | 95% |
| 7 | h3 | 16,982 | 58.36 | 86.00 | 8.24 | 59.6 | 104 | 0 | 94% |
| 8 | hono | 16,472 | 60.19 | 88.00 | 7.81 | 61.5 | 113 | 0 | 91% |
| 9 | polka | 15,728 | 63.04 | 94.00 | 7.68 | 64.6 | 102 | 0 | 87% |
| 10 | restify | 12,447 | 79.78 | 112.00 | 6.10 | 81.4 | 112 | 0 | 69% |
| 11 | tinyhttp | 12,022 | 82.61 | 115.00 | 6.71 | 101.0 | 175 | 0 | 66% |
| 12 | koa | 11,047 | 89.92 | 122.00 | 5.39 | 91.8 | 116 | 0 | 61% |
| 13 | hapi | 9,425 | 105.49 | 143.00 | 4.83 | 107.0 | 119 | 0 | 52% |
| 14 | express | 5,947 | 167.35 | 211.00 | 2.90 | 182.8 | 154 | 0 | 33% |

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
