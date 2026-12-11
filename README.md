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
Run on 12/12/2026, 04:39:20 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 96,833 | 97,994 | 106,610 | 100,386 | 318% |
| 2 | uws | 20.71.0 | 99,214 | 102,299 | 88,820 | 96,602 | 306% |
| 3 | hyper-express | 7.0.2 | 102,896 | 97,042 | 43,301 | 75,617 | 240% |
| 4 | 0http | 5.2.0 | 42,879 | 41,668 | 18,593 | 32,147 | 102% |
| 5 | fastify | 5.12.7 | 43,462 | 43,182 | 16,954 | 31,688 | 101% |
| 6 | node-http | 22.23.5 | 42,495 | 42,413 | 17,383 | 31,525 | 100% |
| 7 | polka | 0.5.2 | 43,274 | 40,696 | 15,489 | 30,103 | 95% |
| 8 | h3 | 2.0.2 | 41,916 | 39,524 | 16,399 | 30,062 | 95% |
| 9 | hono | 4.13.13 | 41,461 | 39,720 | 15,693 | 29,566 | 94% |
| 10 | restify | 12.0.0 | 32,317 | 31,551 | 11,998 | 23,042 | 73% |
| 11 | koa | 3.2.1 | 29,463 | 29,134 | 10,493 | 20,806 | 66% |
| 12 | hapi | 21.4.10 | 29,829 | 29,521 | 9,190 | 20,076 | 64% |
| 13 | tinyhttp | 3.0.11 | 22,745 | 22,774 | 11,833 | 18,301 | 58% |
| 14 | express | 5.3.0 | 11,357 | 10,946 | 5,928 | 9,033 | 29% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 102,896 | 9.27 | 18.00 | 13.74 | 9.9 | 72 | 0 | 242% |
| 2 | uws | 99,214 | 9.56 | 14.00 | 14.86 | 9.1 | 58 | 0 | 233% |
| 3 | **kidlat** | 96,833 | 9.88 | 18.00 | 18.19 | 9.8 | 63 | 0 | 228% |
| 4 | fastify | 43,462 | 22.50 | 42.00 | 7.79 | 23.1 | 106 | 0 | 102% |
| 5 | polka | 43,274 | 22.60 | 41.00 | 7.72 | 23.2 | 101 | 0 | 102% |
| 6 | 0http | 42,879 | 22.82 | 51.00 | 7.65 | 29.9 | 146 | 0 | 101% |
| 7 | node-http | 42,495 | 23.03 | 48.00 | 8.35 | 23.7 | 105 | 0 | 100% |
| 8 | h3 | 41,916 | 23.37 | 43.00 | 7.36 | 24.0 | 105 | 0 | 99% |
| 9 | hono | 41,461 | 23.62 | 44.00 | 6.80 | 24.3 | 104 | 0 | 98% |
| 10 | restify | 32,317 | 30.43 | 59.00 | 5.82 | 31.2 | 117 | 0 | 76% |
| 11 | hapi | 29,829 | 33.02 | 64.00 | 6.66 | 34.0 | 120 | 0 | 70% |
| 12 | koa | 29,463 | 33.43 | 63.00 | 5.25 | 34.2 | 119 | 0 | 69% |
| 13 | tinyhttp | 22,745 | 43.45 | 88.00 | 3.84 | 59.4 | 173 | 0 | 54% |
| 14 | express | 11,357 | 87.47 | 117.00 | 2.03 | 100.6 | 149 | 0 | 27% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 102,299 | 9.28 | 15.00 | 14.73 | 8.9 | 58 | 0 | 241% |
| 2 | **kidlat** | 97,994 | 9.75 | 15.00 | 17.85 | 9.8 | 64 | 0 | 231% |
| 3 | hyper-express | 97,042 | 9.72 | 21.00 | 12.40 | 10.5 | 80 | 0 | 229% |
| 4 | fastify | 43,182 | 22.64 | 38.00 | 7.49 | 23.2 | 112 | 0 | 102% |
| 5 | node-http | 42,413 | 23.07 | 47.00 | 8.05 | 23.7 | 110 | 0 | 100% |
| 6 | 0http | 41,668 | 23.49 | 51.00 | 7.19 | 30.6 | 146 | 0 | 98% |
| 7 | polka | 40,696 | 24.07 | 47.00 | 7.02 | 24.7 | 107 | 0 | 96% |
| 8 | hono | 39,720 | 24.67 | 49.00 | 6.29 | 25.3 | 109 | 0 | 94% |
| 9 | h3 | 39,524 | 24.81 | 43.00 | 6.71 | 25.4 | 109 | 0 | 93% |
| 10 | restify | 31,551 | 31.19 | 60.00 | 5.51 | 31.8 | 127 | 0 | 74% |
| 11 | hapi | 29,521 | 33.37 | 63.00 | 6.42 | 34.2 | 139 | 0 | 70% |
| 12 | koa | 29,134 | 33.81 | 64.00 | 5.03 | 34.5 | 128 | 0 | 69% |
| 13 | tinyhttp | 22,774 | 43.39 | 84.00 | 3.71 | 59.6 | 173 | 0 | 54% |
| 14 | express | 10,946 | 90.78 | 133.00 | 1.89 | 103.6 | 160 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 106,610 | 8.91 | 15.00 | 53.07 | 9.2 | 65 | 0 | 613% |
| 2 | uws | 88,820 | 10.70 | 20.00 | 40.83 | 11.5 | 67 | 0 | 511% |
| 3 | hyper-express | 43,301 | 22.59 | 36.00 | 19.20 | 23.6 | 101 | 0 | 249% |
| 4 | 0http | 18,593 | 53.26 | 111.00 | 9.08 | 65.7 | 162 | 0 | 107% |
| 5 | node-http | 17,383 | 57.00 | 79.00 | 8.80 | 58.3 | 103 | 0 | 100% |
| 6 | fastify | 16,954 | 58.46 | 85.00 | 8.29 | 59.8 | 105 | 0 | 98% |
| 7 | h3 | 16,399 | 60.45 | 89.00 | 7.96 | 61.8 | 108 | 0 | 94% |
| 8 | hono | 15,693 | 63.19 | 94.00 | 7.44 | 64.7 | 112 | 0 | 90% |
| 9 | polka | 15,489 | 64.02 | 94.00 | 7.56 | 65.8 | 102 | 0 | 89% |
| 10 | restify | 11,998 | 82.76 | 122.00 | 5.88 | 84.6 | 112 | 0 | 69% |
| 11 | tinyhttp | 11,833 | 83.93 | 117.00 | 6.60 | 104.3 | 176 | 0 | 68% |
| 12 | koa | 10,493 | 94.70 | 128.00 | 5.12 | 97.0 | 117 | 0 | 60% |
| 13 | hapi | 9,190 | 108.18 | 145.00 | 4.71 | 110.3 | 140 | 0 | 53% |
| 14 | express | 5,928 | 167.88 | 206.00 | 2.89 | 186.7 | 160 | 0 | 34% |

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
