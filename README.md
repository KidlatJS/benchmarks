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
Run on 11/30/2026, 15:41:20 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 100,246 | 100,422 | 106,896 | 102,476 | 318% |
| 2 | uws | 20.71.0 | 99,768 | 106,114 | 87,929 | 97,641 | 303% |
| 3 | hyper-express | 7.0.2 | 105,723 | 99,005 | 43,890 | 77,161 | 239% |
| 4 | 0http | 5.2.0 | 44,104 | 42,391 | 19,449 | 33,130 | 103% |
| 5 | node-http | 22.23.5 | 43,410 | 43,688 | 17,654 | 32,230 | 100% |
| 6 | fastify | 5.12.7 | 44,240 | 43,439 | 17,293 | 32,150 | 100% |
| 7 | polka | 0.5.2 | 44,202 | 41,338 | 15,501 | 30,483 | 95% |
| 8 | h3 | 2.0.2 | 42,068 | 40,035 | 16,719 | 30,423 | 94% |
| 9 | hono | 4.13.13 | 41,610 | 41,022 | 16,174 | 30,224 | 94% |
| 10 | restify | 12.0.0 | 31,623 | 31,723 | 12,285 | 23,099 | 72% |
| 11 | koa | 3.2.1 | 29,808 | 28,948 | 10,714 | 20,987 | 65% |
| 12 | hapi | 21.4.10 | 30,569 | 29,067 | 9,124 | 20,089 | 62% |
| 13 | tinyhttp | 3.0.11 | 23,658 | 23,305 | 12,199 | 18,876 | 59% |
| 14 | express | 5.3.0 | 11,306 | 11,293 | 5,962 | 9,131 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 105,723 | 8.92 | 18.00 | 14.12 | 9.6 | 71 | 0 | 244% |
| 2 | **kidlat** | 100,246 | 9.52 | 18.00 | 18.84 | 9.6 | 63 | 0 | 231% |
| 3 | uws | 99,768 | 9.48 | 15.00 | 14.94 | 9.0 | 58 | 0 | 230% |
| 4 | fastify | 44,240 | 22.11 | 39.00 | 7.93 | 22.7 | 106 | 0 | 102% |
| 5 | polka | 44,202 | 22.13 | 43.00 | 7.88 | 22.7 | 101 | 0 | 102% |
| 6 | 0http | 44,104 | 22.17 | 47.00 | 7.87 | 29.0 | 147 | 0 | 102% |
| 7 | node-http | 43,410 | 22.53 | 41.00 | 8.53 | 23.2 | 105 | 0 | 100% |
| 8 | h3 | 42,068 | 23.26 | 43.00 | 7.38 | 23.9 | 108 | 0 | 97% |
| 9 | hono | 41,610 | 23.53 | 49.00 | 6.82 | 24.2 | 104 | 0 | 96% |
| 10 | restify | 31,623 | 31.13 | 63.00 | 5.70 | 31.8 | 114 | 0 | 73% |
| 11 | hapi | 30,569 | 32.21 | 60.00 | 6.82 | 33.1 | 120 | 0 | 70% |
| 12 | koa | 29,808 | 33.04 | 62.00 | 5.32 | 33.8 | 116 | 0 | 69% |
| 13 | tinyhttp | 23,658 | 41.75 | 87.00 | 3.99 | 58.1 | 169 | 0 | 54% |
| 14 | express | 11,306 | 87.88 | 124.00 | 2.02 | 100.7 | 160 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 106,114 | 9.04 | 13.00 | 15.28 | 8.7 | 58 | 0 | 243% |
| 2 | **kidlat** | 100,422 | 9.46 | 16.00 | 18.29 | 9.6 | 64 | 0 | 230% |
| 3 | hyper-express | 99,005 | 9.67 | 20.00 | 12.65 | 10.2 | 79 | 0 | 227% |
| 4 | node-http | 43,688 | 22.38 | 38.00 | 8.29 | 23.0 | 110 | 0 | 100% |
| 5 | fastify | 43,439 | 22.52 | 40.00 | 7.54 | 23.1 | 112 | 0 | 99% |
| 6 | 0http | 42,391 | 23.09 | 55.00 | 7.32 | 30.0 | 147 | 0 | 97% |
| 7 | polka | 41,338 | 23.71 | 47.00 | 7.14 | 24.3 | 107 | 0 | 95% |
| 8 | hono | 41,022 | 23.88 | 46.00 | 6.49 | 24.5 | 110 | 0 | 94% |
| 9 | h3 | 40,035 | 24.46 | 44.00 | 6.80 | 25.1 | 113 | 0 | 92% |
| 10 | restify | 31,723 | 31.01 | 61.00 | 5.54 | 31.7 | 125 | 0 | 73% |
| 11 | hapi | 29,067 | 33.89 | 66.00 | 6.32 | 34.9 | 129 | 0 | 67% |
| 12 | koa | 28,948 | 34.04 | 67.00 | 5.00 | 34.7 | 125 | 0 | 66% |
| 13 | tinyhttp | 23,305 | 42.40 | 82.00 | 3.80 | 58.4 | 175 | 0 | 53% |
| 14 | express | 11,293 | 87.97 | 122.00 | 1.95 | 99.7 | 161 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 106,896 | 9.02 | 13.00 | 53.21 | 9.2 | 65 | 0 | 606% |
| 2 | uws | 87,929 | 10.77 | 21.00 | 40.42 | 11.6 | 67 | 0 | 498% |
| 3 | hyper-express | 43,890 | 22.28 | 36.00 | 19.46 | 23.2 | 99 | 0 | 249% |
| 4 | 0http | 19,449 | 50.90 | 105.00 | 9.50 | 62.6 | 163 | 0 | 110% |
| 5 | node-http | 17,654 | 56.12 | 80.00 | 8.94 | 57.3 | 106 | 0 | 100% |
| 6 | fastify | 17,293 | 57.29 | 83.00 | 8.46 | 58.6 | 110 | 0 | 98% |
| 7 | h3 | 16,719 | 59.28 | 84.00 | 8.12 | 60.6 | 109 | 0 | 95% |
| 8 | hono | 16,174 | 61.29 | 99.00 | 7.67 | 62.7 | 110 | 0 | 92% |
| 9 | polka | 15,501 | 63.97 | 91.00 | 7.57 | 65.6 | 103 | 0 | 88% |
| 10 | restify | 12,285 | 80.82 | 118.00 | 6.02 | 82.5 | 113 | 0 | 70% |
| 11 | tinyhttp | 12,199 | 81.42 | 117.00 | 6.81 | 101.2 | 177 | 0 | 69% |
| 12 | koa | 10,714 | 92.75 | 128.00 | 5.23 | 94.9 | 113 | 0 | 61% |
| 13 | hapi | 9,124 | 108.96 | 146.00 | 4.67 | 110.7 | 130 | 0 | 52% |
| 14 | express | 5,962 | 166.87 | 210.00 | 2.91 | 184.2 | 161 | 0 | 34% |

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
