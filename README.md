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
Run on 12/07/2026, 15:35:25 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6973P-C (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 163,475 | 165,834 | 158,176 | 162,463 | 225% |
| 2 | **kidlat** | 2.6.0 | 149,958 | 151,309 | 182,064 | 160,455 | 222% |
| 3 | hyper-express | 7.0.2 | 214,800 | 195,542 | 86,989 | 154,021 | 213% |
| 4 | 0http | 5.2.0 | 105,549 | 98,611 | 51,514 | 81,240 | 113% |
| 5 | fastify | 5.12.7 | 94,082 | 90,795 | 46,114 | 73,305 | 102% |
| 6 | node-http | 22.23.5 | 89,352 | 91,813 | 45,877 | 72,199 | 100% |
| 7 | h3 | 2.0.2 | 88,227 | 83,534 | 44,919 | 69,178 | 96% |
| 8 | polka | 0.5.2 | 92,979 | 88,315 | 39,720 | 68,835 | 95% |
| 9 | hono | 4.13.13 | 88,627 | 85,717 | 40,102 | 67,288 | 93% |
| 10 | koa | 3.2.1 | 66,656 | 67,562 | 31,138 | 51,953 | 72% |
| 11 | restify | 12.0.0 | 63,850 | 63,523 | 30,196 | 49,661 | 69% |
| 12 | hapi | 21.4.10 | 56,535 | 55,286 | 23,627 | 41,955 | 58% |
| 13 | tinyhttp | 3.0.11 | 44,763 | 43,745 | 26,335 | 37,222 | 52% |
| 14 | express | 5.3.0 | 19,581 | 19,365 | 12,300 | 16,708 | 23% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 214,800 | 4.17 | 7.00 | 28.68 | 4.9 | 70 | 0 | 240% |
| 2 | uws | 163,475 | 5.61 | 8.00 | 24.48 | 4.8 | 58 | 0 | 183% |
| 3 | **kidlat** | 149,958 | 6.20 | 9.00 | 28.17 | 5.4 | 63 | 0 | 168% |
| 4 | 0http | 105,549 | 8.98 | 14.00 | 18.82 | 9.9 | 102 | 0 | 118% |
| 5 | fastify | 94,082 | 10.13 | 16.00 | 16.87 | 10.7 | 104 | 0 | 105% |
| 6 | polka | 92,979 | 10.26 | 16.00 | 16.58 | 10.8 | 100 | 0 | 104% |
| 7 | node-http | 89,352 | 10.70 | 18.00 | 17.56 | 11.3 | 106 | 0 | 100% |
| 8 | hono | 88,627 | 10.79 | 17.00 | 14.54 | 11.4 | 105 | 0 | 99% |
| 9 | h3 | 88,227 | 10.84 | 18.00 | 15.48 | 11.4 | 108 | 0 | 99% |
| 10 | koa | 66,656 | 14.50 | 28.00 | 11.89 | 15.2 | 115 | 0 | 75% |
| 11 | restify | 63,850 | 15.16 | 29.00 | 11.51 | 15.8 | 113 | 0 | 71% |
| 12 | hapi | 56,535 | 17.18 | 31.00 | 12.62 | 18.1 | 126 | 0 | 63% |
| 13 | tinyhttp | 44,763 | 21.84 | 40.00 | 7.56 | 36.3 | 181 | 0 | 50% |
| 14 | express | 19,581 | 50.54 | 66.00 | 3.49 | 61.5 | 182 | 0 | 22% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 195,542 | 4.56 | 7.00 | 24.99 | 5.3 | 79 | 0 | 213% |
| 2 | uws | 165,834 | 5.47 | 8.00 | 23.88 | 4.9 | 60 | 0 | 181% |
| 3 | **kidlat** | 151,309 | 6.14 | 8.00 | 27.56 | 5.3 | 64 | 0 | 165% |
| 4 | 0http | 98,611 | 9.64 | 16.00 | 17.02 | 10.4 | 106 | 0 | 107% |
| 5 | node-http | 91,813 | 10.40 | 17.00 | 17.42 | 11.0 | 111 | 0 | 100% |
| 6 | fastify | 90,795 | 10.51 | 17.00 | 15.76 | 11.1 | 109 | 0 | 99% |
| 7 | polka | 88,315 | 10.83 | 17.00 | 15.24 | 11.4 | 106 | 0 | 96% |
| 8 | hono | 85,717 | 11.18 | 19.00 | 13.57 | 11.7 | 110 | 0 | 93% |
| 9 | h3 | 83,534 | 11.47 | 19.00 | 14.18 | 12.0 | 112 | 0 | 91% |
| 10 | koa | 67,562 | 14.30 | 27.00 | 11.66 | 14.9 | 125 | 0 | 74% |
| 11 | restify | 63,523 | 15.24 | 30.00 | 11.09 | 15.9 | 123 | 0 | 69% |
| 12 | hapi | 55,286 | 17.59 | 32.00 | 12.02 | 18.4 | 137 | 0 | 60% |
| 13 | tinyhttp | 43,745 | 22.37 | 41.00 | 7.13 | 37.2 | 182 | 0 | 48% |
| 14 | express | 19,365 | 51.10 | 68.00 | 3.34 | 62.3 | 182 | 0 | 21% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 182,064 | 5.04 | 6.00 | 90.63 | 5.2 | 67 | 0 | 397% |
| 2 | uws | 158,176 | 5.82 | 9.00 | 72.71 | 6.6 | 67 | 0 | 345% |
| 3 | hyper-express | 86,989 | 11.00 | 15.00 | 38.58 | 12.2 | 101 | 0 | 190% |
| 4 | 0http | 51,514 | 18.91 | 40.00 | 25.15 | 20.7 | 111 | 0 | 112% |
| 5 | fastify | 46,114 | 21.19 | 49.00 | 22.56 | 22.2 | 112 | 0 | 101% |
| 6 | node-http | 45,877 | 21.30 | 47.00 | 23.23 | 22.4 | 115 | 0 | 100% |
| 7 | h3 | 44,919 | 21.76 | 49.00 | 21.80 | 22.7 | 116 | 0 | 98% |
| 8 | hono | 40,102 | 24.44 | 53.00 | 19.01 | 25.5 | 106 | 0 | 87% |
| 9 | polka | 39,720 | 24.67 | 59.00 | 19.39 | 26.0 | 105 | 0 | 87% |
| 10 | koa | 31,138 | 31.60 | 66.00 | 15.20 | 33.0 | 115 | 0 | 68% |
| 11 | restify | 30,196 | 32.61 | 68.00 | 14.80 | 34.0 | 123 | 0 | 66% |
| 12 | tinyhttp | 26,335 | 37.47 | 78.00 | 14.69 | 57.1 | 190 | 0 | 57% |
| 13 | hapi | 23,627 | 41.81 | 79.00 | 12.10 | 43.1 | 138 | 0 | 52% |
| 14 | express | 12,300 | 80.73 | 105.00 | 6.01 | 96.4 | 183 | 0 | 27% |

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
