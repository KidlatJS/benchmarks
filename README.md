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
Run on 12/07/2026, 00:18:17 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 149,936 | 151,402 | 131,040 | 143,818 | 268% |
| 2 | **kidlat** | 2.6.0 | 137,309 | 135,387 | 150,378 | 140,870 | 262% |
| 3 | hyper-express | 7.0.2 | 143,904 | 141,035 | 74,464 | 114,758 | 214% |
| 4 | node-http | 22.23.5 | 69,283 | 68,699 | 32,611 | 53,742 | 100% |
| 5 | fastify | 5.12.7 | 67,430 | 66,574 | 31,639 | 52,175 | 97% |
| 6 | polka | 0.5.2 | 69,845 | 67,708 | 28,165 | 51,070 | 95% |
| 7 | h3 | 2.0.2 | 66,802 | 64,169 | 30,817 | 50,929 | 95% |
| 8 | hono | 4.13.13 | 64,542 | 62,824 | 28,024 | 48,436 | 90% |
| 9 | 0http | 5.2.0 | 59,230 | 57,830 | 32,164 | 47,939 | 89% |
| 10 | restify | 12.0.0 | 50,811 | 51,110 | 22,822 | 38,988 | 73% |
| 11 | koa | 3.2.1 | 49,098 | 48,382 | 19,174 | 35,712 | 66% |
| 12 | hapi | 21.4.10 | 47,572 | 46,592 | 15,033 | 32,179 | 60% |
| 13 | tinyhttp | 3.0.11 | 34,247 | 35,104 | 20,349 | 29,030 | 54% |
| 14 | express | 5.3.0 | 15,737 | 15,679 | 8,858 | 12,978 | 24% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 149,936 | 6.16 | 10.00 | 22.45 | 6.3 | 58 | 0 | 216% |
| 2 | hyper-express | 143,904 | 6.32 | 11.00 | 19.21 | 7.1 | 70 | 0 | 208% |
| 3 | **kidlat** | 137,309 | 6.91 | 10.00 | 25.80 | 7.0 | 63 | 0 | 198% |
| 4 | polka | 69,845 | 13.83 | 28.00 | 12.46 | 14.4 | 99 | 0 | 101% |
| 5 | node-http | 69,283 | 13.98 | 26.00 | 13.61 | 14.5 | 101 | 0 | 100% |
| 6 | fastify | 67,430 | 14.34 | 27.00 | 12.09 | 14.9 | 107 | 0 | 97% |
| 7 | h3 | 66,802 | 14.47 | 28.00 | 11.72 | 15.1 | 107 | 0 | 96% |
| 8 | hono | 64,542 | 14.99 | 27.00 | 10.59 | 15.6 | 109 | 0 | 93% |
| 9 | 0http | 59,230 | 16.39 | 36.00 | 10.56 | 22.3 | 146 | 0 | 85% |
| 10 | restify | 50,811 | 19.18 | 40.00 | 9.16 | 19.9 | 113 | 0 | 73% |
| 11 | koa | 49,098 | 19.86 | 41.00 | 8.76 | 20.5 | 118 | 0 | 71% |
| 12 | hapi | 47,572 | 20.53 | 45.00 | 10.62 | 21.3 | 123 | 0 | 69% |
| 13 | tinyhttp | 34,247 | 28.69 | 60.00 | 5.78 | 43.9 | 186 | 0 | 49% |
| 14 | express | 15,737 | 63.01 | 86.00 | 2.81 | 76.1 | 169 | 0 | 23% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 151,402 | 6.11 | 9.00 | 21.80 | 6.3 | 59 | 0 | 220% |
| 2 | hyper-express | 141,035 | 6.53 | 11.00 | 18.02 | 7.2 | 78 | 0 | 205% |
| 3 | **kidlat** | 135,387 | 7.05 | 10.00 | 24.66 | 7.1 | 64 | 0 | 197% |
| 4 | node-http | 68,699 | 14.09 | 27.00 | 13.04 | 14.6 | 106 | 0 | 100% |
| 5 | polka | 67,708 | 14.26 | 26.00 | 11.69 | 14.8 | 105 | 0 | 99% |
| 6 | fastify | 66,574 | 14.53 | 29.00 | 11.55 | 15.1 | 111 | 0 | 97% |
| 7 | h3 | 64,169 | 15.07 | 29.00 | 10.89 | 15.6 | 112 | 0 | 93% |
| 8 | hono | 62,824 | 15.42 | 32.00 | 9.95 | 16.0 | 114 | 0 | 91% |
| 9 | 0http | 57,830 | 16.79 | 36.00 | 9.98 | 22.8 | 156 | 0 | 84% |
| 10 | restify | 51,110 | 19.07 | 38.00 | 8.92 | 19.7 | 124 | 0 | 74% |
| 11 | koa | 48,382 | 20.17 | 42.00 | 8.35 | 20.8 | 127 | 0 | 70% |
| 12 | hapi | 46,592 | 20.97 | 43.00 | 10.13 | 21.7 | 158 | 0 | 68% |
| 13 | tinyhttp | 35,104 | 27.99 | 56.00 | 5.72 | 43.4 | 186 | 0 | 51% |
| 14 | express | 15,679 | 63.22 | 85.00 | 2.71 | 75.7 | 169 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 150,378 | 6.15 | 9.00 | 74.86 | 6.5 | 68 | 0 | 461% |
| 2 | uws | 131,040 | 7.14 | 12.00 | 60.24 | 7.8 | 67 | 0 | 402% |
| 3 | hyper-express | 74,464 | 13.00 | 21.00 | 33.02 | 13.9 | 100 | 0 | 228% |
| 4 | node-http | 32,611 | 30.14 | 62.00 | 16.51 | 31.1 | 115 | 0 | 100% |
| 5 | 0http | 32,164 | 30.58 | 70.00 | 15.71 | 41.5 | 168 | 0 | 99% |
| 6 | fastify | 31,639 | 31.09 | 64.00 | 15.48 | 32.1 | 113 | 0 | 97% |
| 7 | h3 | 30,817 | 31.93 | 65.00 | 14.96 | 32.9 | 114 | 0 | 94% |
| 8 | polka | 28,165 | 35.00 | 72.00 | 13.75 | 36.2 | 108 | 0 | 86% |
| 9 | hono | 28,024 | 35.17 | 72.00 | 13.28 | 36.3 | 106 | 0 | 86% |
| 10 | restify | 22,822 | 43.30 | 78.00 | 11.19 | 44.5 | 113 | 0 | 70% |
| 11 | tinyhttp | 20,349 | 48.64 | 78.00 | 11.35 | 66.8 | 190 | 0 | 62% |
| 12 | koa | 19,174 | 51.64 | 86.00 | 9.36 | 53.2 | 118 | 0 | 59% |
| 13 | hapi | 15,033 | 65.96 | 99.00 | 7.70 | 67.2 | 159 | 0 | 46% |
| 14 | express | 8,858 | 112.26 | 148.00 | 4.33 | 130.5 | 170 | 0 | 27% |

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
