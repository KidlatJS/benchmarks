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
Run on 12/31/2026, 03:18:52 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 140,490 | 139,392 | 149,731 | 143,130 | 270% |
| 2 | uws | 20.71.0 | 146,512 | 146,336 | 129,327 | 140,488 | 265% |
| 3 | hyper-express | 7.0.2 | 151,549 | 145,010 | 74,826 | 118,032 | 223% |
| 4 | node-http | 22.24.0 | 67,808 | 67,332 | 32,598 | 52,995 | 100% |
| 5 | polka | 0.5.2 | 68,861 | 65,489 | 28,119 | 50,240 | 95% |
| 6 | fastify | 5.12.7 | 64,792 | 62,271 | 30,491 | 49,735 | 94% |
| 7 | hono | 4.13.13 | 66,640 | 64,698 | 28,165 | 49,519 | 93% |
| 8 | h3 | 2.0.2 | 64,774 | 62,653 | 29,192 | 49,114 | 93% |
| 9 | 0http | 5.2.0 | 58,165 | 56,158 | 31,725 | 46,971 | 89% |
| 10 | restify | 12.0.0 | 49,052 | 47,785 | 21,872 | 37,149 | 70% |
| 11 | koa | 3.2.1 | 49,346 | 48,639 | 19,403 | 35,978 | 68% |
| 12 | hapi | 21.4.10 | 45,264 | 43,172 | 15,409 | 31,111 | 59% |
| 13 | tinyhttp | 3.0.11 | 35,499 | 34,286 | 20,317 | 29,134 | 55% |
| 14 | express | 5.3.0 | 16,292 | 15,988 | 9,057 | 13,312 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 151,549 | 6.16 | 11.00 | 20.23 | 6.7 | 78 | 0 | 223% |
| 2 | uws | 146,512 | 6.32 | 10.00 | 21.94 | 6.4 | 57 | 0 | 216% |
| 3 | **kidlat** | 140,490 | 6.61 | 10.00 | 26.40 | 6.9 | 62 | 0 | 207% |
| 4 | polka | 68,861 | 14.05 | 25.00 | 12.28 | 14.6 | 97 | 0 | 102% |
| 5 | node-http | 67,808 | 14.27 | 26.00 | 13.32 | 14.8 | 105 | 0 | 100% |
| 6 | hono | 66,640 | 14.49 | 27.00 | 10.93 | 15.1 | 103 | 0 | 98% |
| 7 | fastify | 64,792 | 14.92 | 29.00 | 11.62 | 15.6 | 107 | 0 | 96% |
| 8 | h3 | 64,774 | 14.93 | 31.00 | 11.37 | 15.5 | 108 | 0 | 96% |
| 9 | 0http | 58,165 | 16.69 | 37.00 | 10.37 | 22.7 | 146 | 0 | 86% |
| 10 | koa | 49,346 | 19.78 | 40.00 | 8.80 | 20.4 | 115 | 0 | 73% |
| 11 | restify | 49,052 | 19.88 | 40.00 | 8.84 | 20.6 | 113 | 0 | 72% |
| 12 | hapi | 45,264 | 21.60 | 43.00 | 10.10 | 22.5 | 123 | 0 | 67% |
| 13 | tinyhttp | 35,499 | 27.67 | 57.00 | 5.99 | 42.1 | 179 | 0 | 52% |
| 14 | express | 16,292 | 60.85 | 83.00 | 2.91 | 73.0 | 159 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 146,336 | 6.29 | 10.00 | 21.07 | 6.5 | 59 | 0 | 217% |
| 2 | hyper-express | 145,010 | 6.30 | 10.00 | 18.53 | 7.0 | 79 | 0 | 215% |
| 3 | **kidlat** | 139,392 | 6.76 | 10.00 | 25.39 | 6.9 | 63 | 0 | 207% |
| 4 | node-http | 67,332 | 14.35 | 25.00 | 12.78 | 14.9 | 110 | 0 | 100% |
| 5 | polka | 65,489 | 14.75 | 28.00 | 11.30 | 15.3 | 104 | 0 | 97% |
| 6 | hono | 64,698 | 14.95 | 30.00 | 10.24 | 15.5 | 108 | 0 | 96% |
| 7 | h3 | 62,653 | 15.46 | 32.00 | 10.64 | 16.0 | 114 | 0 | 93% |
| 8 | fastify | 62,271 | 15.55 | 33.00 | 10.81 | 16.1 | 111 | 0 | 92% |
| 9 | 0http | 56,158 | 17.31 | 37.00 | 9.69 | 23.5 | 147 | 0 | 83% |
| 10 | koa | 48,639 | 20.07 | 40.00 | 8.39 | 20.7 | 125 | 0 | 72% |
| 11 | restify | 47,785 | 20.44 | 43.00 | 8.34 | 21.1 | 123 | 0 | 71% |
| 12 | hapi | 43,172 | 22.65 | 45.00 | 9.39 | 23.5 | 147 | 0 | 64% |
| 13 | tinyhttp | 34,286 | 28.66 | 58.00 | 5.59 | 43.9 | 178 | 0 | 51% |
| 14 | express | 15,988 | 62.01 | 85.00 | 2.76 | 73.3 | 172 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 149,731 | 6.15 | 9.00 | 74.54 | 6.5 | 67 | 0 | 459% |
| 2 | uws | 129,327 | 7.24 | 12.00 | 59.44 | 8.0 | 66 | 0 | 397% |
| 3 | hyper-express | 74,826 | 12.92 | 22.00 | 33.18 | 13.9 | 99 | 0 | 230% |
| 4 | node-http | 32,598 | 30.17 | 62.00 | 16.51 | 31.2 | 109 | 0 | 100% |
| 5 | 0http | 31,725 | 31.02 | 68.00 | 15.49 | 42.2 | 168 | 0 | 97% |
| 6 | fastify | 30,491 | 32.29 | 66.00 | 14.92 | 33.4 | 104 | 0 | 94% |
| 7 | h3 | 29,192 | 33.74 | 69.00 | 14.17 | 34.8 | 114 | 0 | 90% |
| 8 | hono | 28,165 | 35.00 | 71.00 | 13.35 | 36.1 | 106 | 0 | 86% |
| 9 | polka | 28,119 | 35.05 | 71.00 | 13.73 | 36.4 | 106 | 0 | 86% |
| 10 | restify | 21,872 | 45.20 | 79.00 | 10.72 | 46.6 | 113 | 0 | 67% |
| 11 | tinyhttp | 20,317 | 48.70 | 82.00 | 11.33 | 67.5 | 182 | 0 | 62% |
| 12 | koa | 19,403 | 51.02 | 86.00 | 9.47 | 52.5 | 114 | 0 | 60% |
| 13 | hapi | 15,409 | 64.35 | 97.00 | 7.89 | 65.8 | 148 | 0 | 47% |
| 14 | express | 9,057 | 109.79 | 150.00 | 4.42 | 126.7 | 173 | 0 | 28% |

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
