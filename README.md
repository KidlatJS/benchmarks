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
Run on 12/16/2026, 08:59:16 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 103,845 | 102,599 | 111,368 | 105,867 | 323% |
| 2 | uws | 20.71.0 | 102,069 | 104,922 | 88,352 | 98,173 | 299% |
| 3 | hyper-express | 7.0.2 | 105,664 | 99,488 | 43,351 | 76,954 | 235% |
| 4 | 0http | 5.2.0 | 43,873 | 43,261 | 19,769 | 33,478 | 102% |
| 5 | node-http | 22.23.5 | 44,486 | 43,952 | 18,058 | 32,807 | 100% |
| 6 | fastify | 5.12.7 | 43,334 | 43,306 | 17,002 | 31,717 | 97% |
| 7 | polka | 0.5.2 | 44,159 | 42,222 | 15,571 | 30,734 | 94% |
| 8 | hono | 4.13.13 | 41,595 | 40,320 | 16,378 | 30,172 | 92% |
| 9 | h3 | 2.0.2 | 41,320 | 39,634 | 16,604 | 30,071 | 92% |
| 10 | restify | 12.0.0 | 32,685 | 32,516 | 12,117 | 23,440 | 71% |
| 11 | koa | 3.2.1 | 30,284 | 30,012 | 10,802 | 21,413 | 65% |
| 12 | hapi | 21.4.10 | 30,485 | 29,568 | 9,239 | 20,269 | 62% |
| 13 | tinyhttp | 3.0.11 | 23,725 | 22,779 | 11,924 | 18,609 | 57% |
| 14 | express | 5.3.0 | 11,030 | 10,918 | 5,986 | 8,966 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 105,664 | 8.99 | 17.00 | 14.11 | 9.6 | 70 | 0 | 238% |
| 2 | **kidlat** | 103,845 | 9.20 | 13.00 | 19.51 | 9.4 | 64 | 0 | 233% |
| 3 | uws | 102,069 | 9.30 | 15.00 | 15.28 | 8.9 | 57 | 0 | 229% |
| 4 | node-http | 44,486 | 21.98 | 38.00 | 8.74 | 22.6 | 105 | 0 | 100% |
| 5 | polka | 44,159 | 22.16 | 43.00 | 7.87 | 22.8 | 101 | 0 | 99% |
| 6 | 0http | 43,873 | 22.29 | 49.00 | 7.82 | 28.3 | 143 | 0 | 99% |
| 7 | fastify | 43,334 | 22.57 | 40.00 | 7.77 | 23.2 | 107 | 0 | 97% |
| 8 | hono | 41,595 | 23.54 | 47.00 | 6.82 | 24.2 | 106 | 0 | 94% |
| 9 | h3 | 41,320 | 23.70 | 46.00 | 7.25 | 24.3 | 107 | 0 | 93% |
| 10 | restify | 32,685 | 30.09 | 59.00 | 5.89 | 30.8 | 113 | 0 | 73% |
| 11 | hapi | 30,485 | 32.30 | 61.00 | 6.80 | 33.3 | 121 | 0 | 69% |
| 12 | koa | 30,284 | 32.51 | 64.00 | 5.40 | 33.2 | 120 | 0 | 68% |
| 13 | tinyhttp | 23,725 | 41.63 | 84.00 | 4.00 | 56.8 | 174 | 0 | 53% |
| 14 | express | 11,030 | 90.08 | 131.00 | 1.97 | 101.6 | 161 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 104,922 | 9.10 | 14.00 | 15.11 | 8.8 | 58 | 0 | 239% |
| 2 | **kidlat** | 102,599 | 9.33 | 17.00 | 18.69 | 9.5 | 64 | 0 | 233% |
| 3 | hyper-express | 99,488 | 9.52 | 21.00 | 12.71 | 10.2 | 78 | 0 | 226% |
| 4 | node-http | 43,952 | 22.27 | 44.00 | 8.34 | 22.8 | 110 | 0 | 100% |
| 5 | fastify | 43,306 | 22.58 | 38.00 | 7.52 | 23.2 | 112 | 0 | 99% |
| 6 | 0http | 43,261 | 22.61 | 51.00 | 7.47 | 28.6 | 145 | 0 | 98% |
| 7 | polka | 42,222 | 23.19 | 39.00 | 7.29 | 23.8 | 107 | 0 | 96% |
| 8 | hono | 40,320 | 24.29 | 46.00 | 6.38 | 24.9 | 110 | 0 | 92% |
| 9 | h3 | 39,634 | 24.72 | 44.00 | 6.73 | 25.3 | 112 | 0 | 90% |
| 10 | restify | 32,516 | 30.25 | 58.00 | 5.67 | 30.9 | 124 | 0 | 74% |
| 11 | koa | 30,012 | 32.81 | 61.00 | 5.18 | 33.5 | 130 | 0 | 68% |
| 12 | hapi | 29,568 | 33.31 | 62.00 | 6.43 | 34.2 | 138 | 0 | 67% |
| 13 | tinyhttp | 22,779 | 43.40 | 84.00 | 3.71 | 58.8 | 175 | 0 | 52% |
| 14 | express | 10,918 | 91.01 | 132.00 | 1.88 | 103.0 | 160 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 111,368 | 8.43 | 14.00 | 55.44 | 8.9 | 69 | 0 | 617% |
| 2 | uws | 88,352 | 10.78 | 21.00 | 40.61 | 11.6 | 68 | 0 | 489% |
| 3 | hyper-express | 43,351 | 22.57 | 36.00 | 19.23 | 23.6 | 101 | 0 | 240% |
| 4 | 0http | 19,769 | 50.07 | 103.00 | 9.65 | 61.2 | 164 | 0 | 109% |
| 5 | node-http | 18,058 | 54.84 | 81.00 | 9.15 | 56.1 | 108 | 0 | 100% |
| 6 | fastify | 17,002 | 58.28 | 86.00 | 8.32 | 59.6 | 109 | 0 | 94% |
| 7 | h3 | 16,604 | 59.70 | 88.00 | 8.06 | 61.1 | 110 | 0 | 92% |
| 8 | hono | 16,378 | 60.50 | 93.00 | 7.76 | 61.9 | 111 | 0 | 91% |
| 9 | polka | 15,571 | 63.68 | 91.00 | 7.60 | 65.4 | 99 | 0 | 86% |
| 10 | restify | 12,117 | 81.95 | 120.00 | 5.94 | 83.6 | 113 | 0 | 67% |
| 11 | tinyhttp | 11,924 | 83.32 | 116.00 | 6.65 | 103.0 | 178 | 0 | 66% |
| 12 | koa | 10,802 | 91.98 | 127.00 | 5.27 | 94.2 | 119 | 0 | 60% |
| 13 | hapi | 9,239 | 107.61 | 145.00 | 4.73 | 109.3 | 139 | 0 | 51% |
| 14 | express | 5,986 | 166.27 | 211.00 | 2.92 | 183.9 | 161 | 0 | 33% |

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
