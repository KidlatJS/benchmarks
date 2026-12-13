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
Run on 12/13/2026, 10:42:52 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 135,154 | 133,896 | 149,046 | 139,200 | 271% |
| 2 | uws | 20.71.0 | 138,414 | 138,564 | 127,383 | 134,683 | 262% |
| 3 | hyper-express | 7.0.2 | 143,948 | 138,972 | 74,243 | 114,094 | 222% |
| 4 | 0http | 5.2.0 | 70,385 | 68,520 | 35,049 | 55,291 | 107% |
| 5 | node-http | 22.23.5 | 64,946 | 65,620 | 31,963 | 51,453 | 100% |
| 6 | fastify | 5.12.7 | 65,949 | 65,006 | 31,247 | 51,167 | 99% |
| 7 | polka | 0.5.2 | 65,383 | 62,346 | 27,411 | 48,165 | 94% |
| 8 | h3 | 2.0.2 | 63,338 | 60,232 | 28,676 | 47,827 | 93% |
| 9 | hono | 4.13.13 | 62,241 | 61,052 | 26,895 | 46,754 | 91% |
| 10 | restify | 12.0.0 | 49,449 | 47,796 | 22,183 | 37,427 | 73% |
| 11 | koa | 3.2.1 | 47,434 | 47,335 | 18,557 | 34,668 | 67% |
| 12 | hapi | 21.4.10 | 44,199 | 42,899 | 15,135 | 30,616 | 60% |
| 13 | tinyhttp | 3.0.11 | 36,124 | 34,937 | 20,009 | 29,338 | 57% |
| 14 | express | 5.3.0 | 15,905 | 15,519 | 8,692 | 12,898 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 143,948 | 6.34 | 11.00 | 19.22 | 7.1 | 72 | 0 | 222% |
| 2 | uws | 138,414 | 6.82 | 10.00 | 20.72 | 6.8 | 58 | 0 | 213% |
| 3 | **kidlat** | 135,154 | 7.01 | 10.00 | 25.40 | 7.1 | 64 | 0 | 208% |
| 4 | 0http | 70,385 | 13.71 | 25.00 | 12.55 | 14.5 | 105 | 0 | 108% |
| 5 | fastify | 65,949 | 14.67 | 30.00 | 11.82 | 15.2 | 104 | 0 | 102% |
| 6 | polka | 65,383 | 14.77 | 27.00 | 11.66 | 15.4 | 101 | 0 | 101% |
| 7 | node-http | 64,946 | 14.89 | 27.00 | 12.76 | 15.5 | 106 | 0 | 100% |
| 8 | h3 | 63,338 | 15.27 | 31.00 | 11.11 | 15.9 | 109 | 0 | 98% |
| 9 | hono | 62,241 | 15.58 | 30.00 | 10.21 | 16.2 | 103 | 0 | 96% |
| 10 | restify | 49,449 | 19.71 | 41.00 | 8.91 | 20.4 | 114 | 0 | 76% |
| 11 | koa | 47,434 | 20.57 | 42.00 | 8.46 | 21.3 | 122 | 0 | 73% |
| 12 | hapi | 44,199 | 22.13 | 47.00 | 9.86 | 23.0 | 125 | 0 | 68% |
| 13 | tinyhttp | 36,124 | 27.17 | 56.00 | 6.10 | 40.9 | 172 | 0 | 56% |
| 14 | express | 15,905 | 62.35 | 85.00 | 2.84 | 74.8 | 169 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 138,972 | 6.67 | 12.00 | 17.76 | 7.4 | 80 | 0 | 212% |
| 2 | uws | 138,564 | 6.77 | 11.00 | 19.95 | 6.8 | 60 | 0 | 211% |
| 3 | **kidlat** | 133,896 | 7.10 | 10.00 | 24.39 | 7.1 | 64 | 0 | 204% |
| 4 | 0http | 68,520 | 14.10 | 26.00 | 11.83 | 14.9 | 109 | 0 | 104% |
| 5 | node-http | 65,620 | 14.73 | 27.00 | 12.45 | 15.3 | 111 | 0 | 100% |
| 6 | fastify | 65,006 | 14.88 | 29.00 | 11.28 | 15.4 | 109 | 0 | 99% |
| 7 | polka | 62,346 | 15.56 | 30.00 | 10.76 | 16.1 | 106 | 0 | 95% |
| 8 | hono | 61,052 | 15.88 | 31.00 | 9.66 | 16.5 | 108 | 0 | 93% |
| 9 | h3 | 60,232 | 16.11 | 32.00 | 10.22 | 16.7 | 113 | 0 | 92% |
| 10 | restify | 47,796 | 20.42 | 43.00 | 8.34 | 21.1 | 124 | 0 | 73% |
| 11 | koa | 47,335 | 20.61 | 41.00 | 8.17 | 21.3 | 130 | 0 | 72% |
| 12 | hapi | 42,899 | 22.81 | 49.00 | 9.33 | 23.7 | 125 | 0 | 65% |
| 13 | tinyhttp | 34,937 | 28.12 | 57.00 | 5.70 | 42.3 | 172 | 0 | 53% |
| 14 | express | 15,519 | 63.89 | 87.00 | 2.68 | 75.7 | 175 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 149,046 | 6.21 | 10.00 | 74.19 | 6.6 | 68 | 0 | 466% |
| 2 | uws | 127,383 | 7.29 | 12.00 | 58.56 | 8.1 | 67 | 0 | 399% |
| 3 | hyper-express | 74,243 | 13.04 | 22.00 | 32.92 | 14.0 | 102 | 0 | 232% |
| 4 | 0http | 35,049 | 28.02 | 63.00 | 17.11 | 29.7 | 108 | 0 | 110% |
| 5 | node-http | 31,963 | 30.78 | 65.00 | 16.19 | 31.9 | 112 | 0 | 100% |
| 6 | fastify | 31,247 | 31.49 | 64.00 | 15.29 | 32.6 | 112 | 0 | 98% |
| 7 | h3 | 28,676 | 34.35 | 70.00 | 13.92 | 35.5 | 116 | 0 | 90% |
| 8 | polka | 27,411 | 35.97 | 72.00 | 13.38 | 37.5 | 108 | 0 | 86% |
| 9 | hono | 26,895 | 36.67 | 76.00 | 12.75 | 37.9 | 115 | 0 | 84% |
| 10 | restify | 22,183 | 44.57 | 80.00 | 10.87 | 46.0 | 119 | 0 | 69% |
| 11 | tinyhttp | 20,009 | 49.46 | 80.00 | 11.16 | 67.9 | 177 | 0 | 63% |
| 12 | koa | 18,557 | 53.36 | 88.00 | 9.06 | 55.0 | 122 | 0 | 58% |
| 13 | hapi | 15,135 | 65.54 | 99.00 | 7.75 | 66.9 | 129 | 0 | 47% |
| 14 | express | 8,692 | 114.42 | 153.00 | 4.24 | 131.7 | 175 | 0 | 27% |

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
