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
Run on 12/22/2026, 19:15:59 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 166,944 | 166,685 | 130,568 | 153,733 | 286% |
| 2 | **kidlat** | 2.6.0 | 136,959 | 133,950 | 147,254 | 139,273 | 259% |
| 3 | hyper-express | 7.0.2 | 153,443 | 145,376 | 77,146 | 119,835 | 223% |
| 4 | node-http | 22.24.0 | 67,890 | 68,858 | 33,294 | 53,791 | 100% |
| 5 | fastify | 5.12.7 | 67,655 | 67,089 | 30,505 | 51,734 | 96% |
| 6 | h3 | 2.0.2 | 67,028 | 64,680 | 30,275 | 50,820 | 94% |
| 7 | polka | 0.5.2 | 67,002 | 64,939 | 28,144 | 49,658 | 92% |
| 8 | hono | 4.13.13 | 64,654 | 63,230 | 28,113 | 48,619 | 90% |
| 9 | 0http | 5.2.0 | 58,811 | 57,498 | 31,361 | 47,334 | 88% |
| 10 | restify | 12.0.0 | 51,020 | 49,702 | 22,504 | 38,500 | 72% |
| 11 | koa | 3.2.1 | 51,333 | 50,113 | 19,927 | 37,148 | 69% |
| 12 | hapi | 21.4.10 | 46,582 | 45,497 | 15,576 | 32,078 | 60% |
| 13 | tinyhttp | 3.0.11 | 35,287 | 35,085 | 19,896 | 29,096 | 54% |
| 14 | express | 5.3.0 | 16,101 | 16,047 | 8,989 | 13,243 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 166,944 | 5.37 | 10.00 | 25.00 | 5.8 | 57 | 0 | 246% |
| 2 | hyper-express | 153,443 | 6.14 | 11.00 | 20.49 | 6.7 | 78 | 0 | 226% |
| 3 | **kidlat** | 136,959 | 6.92 | 10.00 | 25.73 | 7.0 | 63 | 0 | 202% |
| 4 | node-http | 67,890 | 14.21 | 27.00 | 13.34 | 14.8 | 103 | 0 | 100% |
| 5 | fastify | 67,655 | 14.28 | 28.00 | 12.13 | 14.9 | 105 | 0 | 100% |
| 6 | h3 | 67,028 | 14.40 | 30.00 | 11.76 | 15.0 | 103 | 0 | 99% |
| 7 | polka | 67,002 | 14.43 | 29.00 | 11.95 | 15.0 | 96 | 0 | 99% |
| 8 | hono | 64,654 | 14.96 | 30.00 | 10.61 | 15.6 | 102 | 0 | 95% |
| 9 | 0http | 58,811 | 16.50 | 36.00 | 10.49 | 22.2 | 145 | 0 | 87% |
| 10 | koa | 51,333 | 18.99 | 38.00 | 9.15 | 19.6 | 117 | 0 | 76% |
| 11 | restify | 51,020 | 19.10 | 40.00 | 9.20 | 19.8 | 113 | 0 | 75% |
| 12 | hapi | 46,582 | 20.99 | 44.00 | 10.39 | 21.8 | 121 | 0 | 69% |
| 13 | tinyhttp | 35,287 | 27.84 | 57.00 | 5.96 | 41.0 | 183 | 0 | 52% |
| 14 | express | 16,101 | 61.56 | 83.00 | 2.87 | 72.1 | 167 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 166,685 | 5.35 | 10.00 | 24.00 | 5.9 | 59 | 0 | 242% |
| 2 | hyper-express | 145,376 | 6.25 | 10.00 | 18.58 | 7.0 | 78 | 0 | 211% |
| 3 | **kidlat** | 133,950 | 7.12 | 10.00 | 24.40 | 7.1 | 63 | 0 | 195% |
| 4 | node-http | 68,858 | 14.01 | 26.00 | 13.07 | 14.6 | 108 | 0 | 100% |
| 5 | fastify | 67,089 | 14.40 | 27.00 | 11.64 | 15.0 | 110 | 0 | 97% |
| 6 | polka | 64,939 | 14.89 | 29.00 | 11.21 | 15.5 | 103 | 0 | 94% |
| 7 | h3 | 64,680 | 14.96 | 30.00 | 10.98 | 15.5 | 108 | 0 | 94% |
| 8 | hono | 63,230 | 15.33 | 29.00 | 10.01 | 15.9 | 107 | 0 | 92% |
| 9 | 0http | 57,498 | 16.90 | 36.00 | 9.93 | 22.8 | 147 | 0 | 84% |
| 10 | koa | 50,113 | 19.43 | 39.00 | 8.65 | 20.1 | 126 | 0 | 73% |
| 11 | restify | 49,702 | 19.61 | 39.00 | 8.67 | 20.3 | 124 | 0 | 72% |
| 12 | hapi | 45,497 | 21.46 | 44.00 | 9.89 | 22.3 | 139 | 0 | 66% |
| 13 | tinyhttp | 35,085 | 28.00 | 57.00 | 5.72 | 41.4 | 183 | 0 | 51% |
| 14 | express | 16,047 | 61.78 | 84.00 | 2.77 | 71.5 | 167 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 147,254 | 6.29 | 10.00 | 73.31 | 6.7 | 68 | 0 | 442% |
| 2 | uws | 130,568 | 7.25 | 13.00 | 60.02 | 7.9 | 67 | 0 | 392% |
| 3 | hyper-express | 77,146 | 12.53 | 21.00 | 34.21 | 13.3 | 99 | 0 | 232% |
| 4 | node-http | 33,294 | 29.53 | 62.00 | 16.86 | 30.5 | 110 | 0 | 100% |
| 5 | 0http | 31,361 | 31.39 | 73.00 | 15.31 | 42.4 | 169 | 0 | 94% |
| 6 | fastify | 30,505 | 32.27 | 69.00 | 14.92 | 33.3 | 111 | 0 | 92% |
| 7 | h3 | 30,275 | 32.52 | 69.00 | 14.70 | 33.5 | 114 | 0 | 91% |
| 8 | polka | 28,144 | 35.03 | 70.00 | 13.74 | 36.4 | 108 | 0 | 85% |
| 9 | hono | 28,113 | 35.07 | 71.00 | 13.32 | 36.2 | 116 | 0 | 84% |
| 10 | restify | 22,504 | 43.92 | 79.00 | 11.03 | 45.2 | 112 | 0 | 68% |
| 11 | koa | 19,927 | 49.66 | 84.00 | 9.73 | 51.0 | 114 | 0 | 60% |
| 12 | tinyhttp | 19,896 | 49.76 | 82.00 | 11.10 | 67.6 | 187 | 0 | 60% |
| 13 | hapi | 15,576 | 63.69 | 100.00 | 7.98 | 64.9 | 141 | 0 | 47% |
| 14 | express | 8,989 | 110.63 | 146.00 | 4.39 | 124.7 | 167 | 0 | 27% |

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
