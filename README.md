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
Run on 12/10/2026, 04:28:30 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 200,883 | 200,016 | 202,035 | 200,976 | 287% |
| 2 | uws | 20.71.0 | 207,366 | 207,069 | 173,904 | 195,458 | 279% |
| 3 | hyper-express | 7.0.2 | 184,378 | 179,904 | 108,430 | 153,215 | 219% |
| 4 | fastify | 5.12.7 | 83,586 | 84,067 | 50,679 | 70,881 | 101% |
| 5 | node-http | 22.23.5 | 81,622 | 85,352 | 49,159 | 69,964 | 100% |
| 6 | h3 | 2.0.2 | 83,438 | 81,974 | 49,729 | 69,805 | 100% |
| 7 | hono | 4.13.13 | 82,264 | 81,037 | 47,107 | 67,971 | 97% |
| 8 | polka | 0.5.2 | 80,190 | 81,486 | 47,415 | 67,667 | 97% |
| 9 | 0http | 5.2.0 | 83,477 | 80,235 | 45,815 | 67,450 | 96% |
| 10 | restify | 12.0.0 | 63,942 | 64,975 | 35,488 | 52,829 | 76% |
| 11 | koa | 3.2.1 | 60,301 | 60,980 | 33,927 | 49,967 | 71% |
| 12 | tinyhttp | 3.0.11 | 51,357 | 50,485 | 31,822 | 43,534 | 62% |
| 13 | hapi | 21.4.10 | 50,505 | 51,296 | 28,364 | 41,885 | 60% |
| 14 | express | 5.3.0 | 22,162 | 22,062 | 16,248 | 19,954 | 29% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 207,366 | 4.18 | 6.00 | 31.05 | 4.7 | 58 | 0 | 254% |
| 2 | **kidlat** | 200,883 | 4.32 | 7.00 | 37.75 | 4.9 | 64 | 0 | 246% |
| 3 | hyper-express | 184,378 | 5.04 | 7.00 | 24.62 | 5.5 | 79 | 0 | 226% |
| 4 | fastify | 83,586 | 11.47 | 23.00 | 14.99 | 12.0 | 104 | 0 | 102% |
| 5 | 0http | 83,477 | 11.48 | 22.00 | 14.89 | 12.2 | 106 | 0 | 102% |
| 6 | h3 | 83,438 | 11.49 | 22.00 | 14.64 | 12.0 | 106 | 0 | 102% |
| 7 | hono | 82,264 | 11.65 | 23.00 | 13.49 | 12.2 | 107 | 0 | 101% |
| 8 | node-http | 81,622 | 11.76 | 23.00 | 16.04 | 12.3 | 101 | 0 | 100% |
| 9 | polka | 80,190 | 11.97 | 23.00 | 14.30 | 12.5 | 97 | 0 | 98% |
| 10 | restify | 63,942 | 15.14 | 29.00 | 11.53 | 15.8 | 116 | 0 | 78% |
| 11 | koa | 60,301 | 16.08 | 32.00 | 10.75 | 16.7 | 115 | 0 | 74% |
| 12 | tinyhttp | 51,357 | 18.98 | 38.00 | 8.67 | 29.8 | 196 | 0 | 63% |
| 13 | hapi | 50,505 | 19.30 | 41.00 | 11.27 | 20.2 | 119 | 0 | 62% |
| 14 | express | 22,162 | 44.60 | 82.00 | 3.95 | 53.5 | 190 | 0 | 27% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 207,069 | 4.17 | 6.00 | 29.82 | 4.7 | 60 | 0 | 243% |
| 2 | **kidlat** | 200,016 | 4.38 | 7.00 | 36.43 | 4.9 | 64 | 0 | 234% |
| 3 | hyper-express | 179,904 | 5.11 | 7.00 | 22.99 | 5.7 | 78 | 0 | 211% |
| 4 | node-http | 85,352 | 11.21 | 20.00 | 16.20 | 11.8 | 107 | 0 | 100% |
| 5 | fastify | 84,067 | 11.40 | 22.00 | 14.59 | 11.9 | 110 | 0 | 98% |
| 6 | h3 | 81,974 | 11.70 | 23.00 | 13.92 | 12.2 | 110 | 0 | 96% |
| 7 | polka | 81,486 | 11.77 | 24.00 | 14.07 | 12.3 | 103 | 0 | 95% |
| 8 | hono | 81,037 | 11.84 | 23.00 | 12.83 | 12.4 | 112 | 0 | 95% |
| 9 | 0http | 80,235 | 11.97 | 23.00 | 13.85 | 12.7 | 110 | 0 | 94% |
| 10 | restify | 64,975 | 14.90 | 29.00 | 11.34 | 15.5 | 126 | 0 | 76% |
| 11 | koa | 60,980 | 15.90 | 31.00 | 10.53 | 16.5 | 124 | 0 | 71% |
| 12 | hapi | 51,296 | 18.99 | 39.00 | 11.15 | 19.8 | 139 | 0 | 60% |
| 13 | tinyhttp | 50,485 | 19.31 | 38.00 | 8.23 | 30.8 | 196 | 0 | 59% |
| 14 | express | 22,062 | 44.81 | 83.00 | 3.81 | 53.5 | 189 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 202,035 | 4.31 | 6.00 | 100.58 | 4.9 | 68 | 0 | 411% |
| 2 | uws | 173,904 | 5.14 | 8.00 | 79.94 | 5.9 | 68 | 0 | 354% |
| 3 | hyper-express | 108,430 | 8.63 | 12.00 | 48.08 | 9.5 | 100 | 0 | 221% |
| 4 | fastify | 50,679 | 19.24 | 43.00 | 24.79 | 20.0 | 112 | 0 | 103% |
| 5 | h3 | 49,729 | 19.60 | 42.00 | 24.14 | 20.4 | 113 | 0 | 101% |
| 6 | node-http | 49,159 | 19.84 | 43.00 | 24.89 | 20.8 | 114 | 0 | 100% |
| 7 | polka | 47,415 | 20.60 | 46.00 | 23.15 | 21.5 | 113 | 0 | 96% |
| 8 | hono | 47,107 | 20.72 | 46.00 | 22.33 | 21.6 | 113 | 0 | 96% |
| 9 | 0http | 45,815 | 21.32 | 46.00 | 22.37 | 22.6 | 112 | 0 | 93% |
| 10 | restify | 35,488 | 27.67 | 62.00 | 17.40 | 28.9 | 126 | 0 | 72% |
| 11 | koa | 33,927 | 28.97 | 67.00 | 16.57 | 30.2 | 127 | 0 | 69% |
| 12 | tinyhttp | 31,822 | 30.92 | 68.00 | 17.75 | 45.5 | 202 | 0 | 65% |
| 13 | hapi | 28,364 | 34.74 | 71.00 | 14.53 | 35.8 | 141 | 0 | 58% |
| 14 | express | 16,248 | 61.00 | 80.00 | 7.93 | 72.9 | 190 | 0 | 33% |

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
