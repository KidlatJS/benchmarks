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
Run on 11/29/2026, 08:21:50 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 104,144 | 103,523 | 111,026 | 106,177 | 323% |
| 2 | uws | 20.71.0 | 99,659 | 103,851 | 88,640 | 97,167 | 296% |
| 3 | hyper-express | 7.0.2 | 110,378 | 99,909 | 45,247 | 79,316 | 242% |
| 4 | 0http | 5.2.0 | 53,085 | 51,538 | 20,926 | 38,541 | 117% |
| 5 | node-http | 22.23.5 | 43,629 | 44,720 | 18,150 | 32,839 | 100% |
| 6 | fastify | 5.12.7 | 43,030 | 41,788 | 17,400 | 31,511 | 96% |
| 7 | polka | 0.5.2 | 44,334 | 41,673 | 16,172 | 31,030 | 94% |
| 8 | h3 | 2.0.2 | 42,588 | 40,573 | 16,659 | 30,647 | 93% |
| 9 | hono | 4.13.13 | 42,104 | 41,279 | 16,398 | 30,546 | 93% |
| 10 | restify | 12.0.0 | 32,117 | 32,123 | 12,396 | 23,386 | 71% |
| 11 | koa | 3.2.1 | 30,891 | 30,406 | 10,936 | 21,738 | 66% |
| 12 | hapi | 21.4.10 | 30,980 | 30,017 | 9,155 | 20,419 | 62% |
| 13 | tinyhttp | 3.0.11 | 23,394 | 23,309 | 11,915 | 18,660 | 57% |
| 14 | express | 5.3.0 | 11,306 | 10,959 | 6,014 | 9,066 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 110,378 | 8.41 | 14.00 | 14.74 | 9.2 | 71 | 0 | 253% |
| 2 | **kidlat** | 104,144 | 9.19 | 14.00 | 19.57 | 9.4 | 64 | 0 | 239% |
| 3 | uws | 99,659 | 9.49 | 15.00 | 14.92 | 9.1 | 58 | 0 | 228% |
| 4 | 0http | 53,085 | 18.34 | 30.00 | 9.47 | 19.2 | 102 | 0 | 122% |
| 5 | polka | 44,334 | 22.08 | 48.00 | 7.91 | 22.7 | 99 | 0 | 102% |
| 6 | node-http | 43,629 | 22.42 | 46.00 | 8.57 | 23.0 | 105 | 0 | 100% |
| 7 | fastify | 43,030 | 22.73 | 42.00 | 7.71 | 23.4 | 109 | 0 | 99% |
| 8 | h3 | 42,588 | 22.96 | 45.00 | 7.47 | 23.6 | 108 | 0 | 98% |
| 9 | hono | 42,104 | 23.22 | 46.00 | 6.91 | 23.9 | 105 | 0 | 97% |
| 10 | restify | 32,117 | 30.62 | 58.00 | 5.79 | 31.4 | 113 | 0 | 74% |
| 11 | hapi | 30,980 | 31.77 | 62.00 | 6.91 | 32.7 | 119 | 0 | 71% |
| 12 | koa | 30,891 | 31.86 | 61.00 | 5.51 | 32.6 | 118 | 0 | 71% |
| 13 | tinyhttp | 23,394 | 42.24 | 88.00 | 3.95 | 57.0 | 172 | 0 | 54% |
| 14 | express | 11,306 | 87.86 | 119.00 | 2.02 | 100.1 | 156 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 103,851 | 9.11 | 14.00 | 14.95 | 8.8 | 58 | 0 | 232% |
| 2 | **kidlat** | 103,523 | 9.22 | 16.00 | 18.85 | 9.4 | 64 | 0 | 231% |
| 3 | hyper-express | 99,909 | 9.57 | 20.00 | 12.77 | 10.2 | 79 | 0 | 223% |
| 4 | 0http | 51,538 | 18.92 | 31.00 | 8.90 | 19.8 | 107 | 0 | 115% |
| 5 | node-http | 44,720 | 21.85 | 35.00 | 8.49 | 22.4 | 110 | 0 | 100% |
| 6 | fastify | 41,788 | 23.43 | 49.00 | 7.25 | 24.0 | 114 | 0 | 93% |
| 7 | polka | 41,673 | 23.48 | 52.00 | 7.19 | 24.1 | 104 | 0 | 93% |
| 8 | hono | 41,279 | 23.71 | 43.00 | 6.53 | 24.3 | 110 | 0 | 92% |
| 9 | h3 | 40,573 | 24.13 | 40.00 | 6.89 | 24.7 | 113 | 0 | 91% |
| 10 | restify | 32,123 | 30.63 | 57.00 | 5.61 | 31.3 | 124 | 0 | 72% |
| 11 | koa | 30,406 | 32.39 | 62.00 | 5.25 | 33.0 | 127 | 0 | 68% |
| 12 | hapi | 30,017 | 32.80 | 62.00 | 6.53 | 33.6 | 147 | 0 | 67% |
| 13 | tinyhttp | 23,309 | 42.39 | 85.00 | 3.80 | 57.0 | 173 | 0 | 52% |
| 14 | express | 10,959 | 90.66 | 136.00 | 1.89 | 102.5 | 160 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 111,026 | 8.43 | 15.00 | 55.27 | 8.9 | 64 | 0 | 612% |
| 2 | uws | 88,640 | 10.67 | 20.00 | 40.75 | 11.5 | 67 | 0 | 488% |
| 3 | hyper-express | 45,247 | 21.56 | 35.00 | 20.07 | 22.5 | 101 | 0 | 249% |
| 4 | 0http | 20,926 | 47.26 | 94.00 | 10.22 | 49.0 | 112 | 0 | 115% |
| 5 | node-http | 18,150 | 54.56 | 79.00 | 9.19 | 55.7 | 106 | 0 | 100% |
| 6 | fastify | 17,400 | 56.93 | 84.00 | 8.51 | 58.2 | 108 | 0 | 96% |
| 7 | h3 | 16,659 | 59.50 | 91.00 | 8.09 | 60.7 | 106 | 0 | 92% |
| 8 | hono | 16,398 | 60.43 | 92.00 | 7.77 | 61.8 | 104 | 0 | 90% |
| 9 | polka | 16,172 | 61.29 | 86.00 | 7.90 | 62.8 | 99 | 0 | 89% |
| 10 | restify | 12,396 | 80.10 | 113.00 | 6.08 | 81.7 | 113 | 0 | 68% |
| 11 | tinyhttp | 11,915 | 83.37 | 116.00 | 6.65 | 102.1 | 175 | 0 | 66% |
| 12 | koa | 10,936 | 90.86 | 129.00 | 5.34 | 92.9 | 117 | 0 | 60% |
| 13 | hapi | 9,155 | 108.60 | 146.00 | 4.69 | 110.4 | 158 | 0 | 50% |
| 14 | express | 6,014 | 165.47 | 211.00 | 2.94 | 182.9 | 161 | 0 | 33% |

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
