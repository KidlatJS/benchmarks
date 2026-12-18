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
Run on 12/18/2026, 22:53:49 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 96,548 | 96,744 | 103,574 | 98,902 | 313% |
| 2 | uws | 20.71.0 | 98,426 | 103,496 | 86,917 | 96,024 | 304% |
| 3 | hyper-express | 7.0.2 | 108,275 | 101,400 | 42,583 | 77,613 | 246% |
| 4 | 0http | 5.2.0 | 42,590 | 40,665 | 19,179 | 32,146 | 102% |
| 5 | node-http | 22.24.0 | 42,159 | 42,262 | 17,673 | 31,578 | 100% |
| 6 | fastify | 5.12.7 | 41,870 | 41,275 | 16,972 | 30,839 | 98% |
| 7 | polka | 0.5.2 | 43,259 | 40,440 | 15,102 | 29,784 | 94% |
| 8 | h3 | 2.0.2 | 41,622 | 38,394 | 16,228 | 29,600 | 94% |
| 9 | hono | 4.13.13 | 40,294 | 38,585 | 15,811 | 29,076 | 92% |
| 10 | restify | 12.0.0 | 31,388 | 30,876 | 12,079 | 22,705 | 72% |
| 11 | koa | 3.2.1 | 29,722 | 28,889 | 10,629 | 20,898 | 66% |
| 12 | hapi | 21.4.10 | 29,251 | 28,752 | 9,038 | 19,662 | 62% |
| 13 | tinyhttp | 3.0.11 | 22,224 | 21,724 | 11,343 | 17,627 | 56% |
| 14 | express | 5.3.0 | 10,844 | 10,590 | 5,879 | 8,772 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 108,275 | 8.71 | 16.00 | 14.46 | 9.4 | 70 | 0 | 257% |
| 2 | uws | 98,426 | 9.67 | 17.00 | 14.74 | 9.2 | 58 | 0 | 233% |
| 3 | **kidlat** | 96,548 | 9.89 | 19.00 | 18.14 | 9.8 | 63 | 0 | 229% |
| 4 | polka | 43,259 | 22.62 | 41.00 | 7.71 | 23.2 | 97 | 0 | 103% |
| 5 | 0http | 42,590 | 22.98 | 51.00 | 7.60 | 30.0 | 145 | 0 | 101% |
| 6 | node-http | 42,159 | 23.22 | 43.00 | 8.28 | 23.8 | 105 | 0 | 100% |
| 7 | fastify | 41,870 | 23.38 | 46.00 | 7.51 | 24.0 | 107 | 0 | 99% |
| 8 | h3 | 41,622 | 23.53 | 41.00 | 7.30 | 24.2 | 108 | 0 | 99% |
| 9 | hono | 40,294 | 24.32 | 50.00 | 6.61 | 25.0 | 103 | 0 | 96% |
| 10 | restify | 31,388 | 31.35 | 59.00 | 5.66 | 32.1 | 112 | 0 | 74% |
| 11 | koa | 29,722 | 33.13 | 61.00 | 5.30 | 33.9 | 112 | 0 | 71% |
| 12 | hapi | 29,251 | 33.68 | 65.00 | 6.53 | 34.7 | 124 | 0 | 69% |
| 13 | tinyhttp | 22,224 | 44.49 | 89.00 | 3.75 | 62.5 | 172 | 0 | 53% |
| 14 | express | 10,844 | 91.65 | 133.00 | 1.93 | 106.2 | 156 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 103,496 | 9.21 | 14.00 | 14.90 | 8.9 | 58 | 0 | 245% |
| 2 | hyper-express | 101,400 | 9.43 | 20.00 | 12.96 | 10.1 | 78 | 0 | 240% |
| 3 | **kidlat** | 96,744 | 9.86 | 16.00 | 17.62 | 9.8 | 63 | 0 | 229% |
| 4 | node-http | 42,262 | 23.16 | 40.00 | 8.02 | 23.7 | 110 | 0 | 100% |
| 5 | fastify | 41,275 | 23.73 | 50.00 | 7.16 | 24.3 | 112 | 0 | 98% |
| 6 | 0http | 40,665 | 24.09 | 57.00 | 7.02 | 31.1 | 146 | 0 | 96% |
| 7 | polka | 40,440 | 24.23 | 51.00 | 6.98 | 24.8 | 103 | 0 | 96% |
| 8 | hono | 38,585 | 25.41 | 54.00 | 6.11 | 26.0 | 107 | 0 | 91% |
| 9 | h3 | 38,394 | 25.55 | 52.00 | 6.52 | 26.1 | 112 | 0 | 91% |
| 10 | restify | 30,876 | 31.88 | 64.00 | 5.39 | 32.6 | 123 | 0 | 73% |
| 11 | koa | 28,889 | 34.11 | 63.00 | 4.99 | 34.8 | 121 | 0 | 68% |
| 12 | hapi | 28,752 | 34.27 | 62.00 | 6.25 | 35.2 | 123 | 0 | 68% |
| 13 | tinyhttp | 21,724 | 45.54 | 88.00 | 3.54 | 63.7 | 179 | 0 | 51% |
| 14 | express | 10,590 | 93.84 | 133.00 | 1.83 | 108.3 | 160 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 103,574 | 9.25 | 17.00 | 51.56 | 9.5 | 64 | 0 | 586% |
| 2 | uws | 86,917 | 11.04 | 19.00 | 39.95 | 11.8 | 67 | 0 | 492% |
| 3 | hyper-express | 42,583 | 22.97 | 36.00 | 18.88 | 24.1 | 101 | 0 | 241% |
| 4 | 0http | 19,179 | 51.62 | 108.00 | 9.36 | 64.6 | 162 | 0 | 109% |
| 5 | node-http | 17,673 | 56.06 | 89.00 | 8.95 | 57.4 | 113 | 0 | 100% |
| 6 | fastify | 16,972 | 58.38 | 89.00 | 8.30 | 59.8 | 108 | 0 | 96% |
| 7 | h3 | 16,228 | 61.09 | 98.00 | 7.88 | 62.5 | 109 | 0 | 92% |
| 8 | hono | 15,811 | 62.68 | 90.00 | 7.49 | 64.2 | 104 | 0 | 89% |
| 9 | polka | 15,102 | 65.68 | 100.00 | 7.37 | 67.4 | 103 | 0 | 85% |
| 10 | restify | 12,079 | 82.22 | 121.00 | 5.92 | 84.2 | 117 | 0 | 68% |
| 11 | tinyhttp | 11,343 | 87.58 | 120.00 | 6.33 | 110.5 | 183 | 0 | 64% |
| 12 | koa | 10,629 | 93.48 | 129.00 | 5.19 | 95.7 | 112 | 0 | 60% |
| 13 | hapi | 9,038 | 110.02 | 148.00 | 4.63 | 111.8 | 124 | 0 | 51% |
| 14 | express | 5,879 | 169.32 | 206.00 | 2.87 | 189.8 | 161 | 0 | 33% |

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
