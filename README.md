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
Run on 12/14/2026, 15:37:26 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 159,274 | 160,614 | 134,062 | 150,804 | 284% |
| 2 | **kidlat** | 2.6.0 | 144,691 | 142,480 | 155,453 | 147,434 | 278% |
| 3 | hyper-express | 7.0.2 | 153,142 | 143,926 | 76,204 | 118,870 | 224% |
| 4 | fastify | 5.12.7 | 69,216 | 68,616 | 31,629 | 53,158 | 100% |
| 5 | node-http | 22.23.5 | 67,583 | 67,757 | 32,729 | 53,118 | 100% |
| 6 | 0http | 5.2.0 | 63,520 | 62,490 | 35,173 | 51,877 | 98% |
| 7 | polka | 0.5.2 | 69,107 | 66,962 | 27,593 | 50,356 | 95% |
| 8 | h3 | 2.0.2 | 66,372 | 62,239 | 29,679 | 49,678 | 94% |
| 9 | hono | 4.13.13 | 63,274 | 62,601 | 29,388 | 48,827 | 92% |
| 10 | restify | 12.0.0 | 51,926 | 50,734 | 22,232 | 38,835 | 73% |
| 11 | koa | 3.2.1 | 48,466 | 49,774 | 19,715 | 36,230 | 68% |
| 12 | hapi | 21.4.10 | 46,898 | 44,613 | 15,932 | 32,183 | 61% |
| 13 | tinyhttp | 3.0.11 | 37,389 | 37,500 | 20,585 | 30,674 | 58% |
| 14 | express | 5.3.0 | 16,245 | 16,252 | 9,038 | 13,363 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 159,274 | 6.01 | 8.00 | 23.85 | 6.0 | 58 | 0 | 236% |
| 2 | hyper-express | 153,142 | 6.13 | 10.00 | 20.45 | 6.7 | 79 | 0 | 227% |
| 3 | **kidlat** | 144,691 | 6.32 | 10.00 | 27.19 | 6.7 | 63 | 0 | 214% |
| 4 | fastify | 69,216 | 14.00 | 26.00 | 12.41 | 14.5 | 109 | 0 | 102% |
| 5 | polka | 69,107 | 14.01 | 28.00 | 12.32 | 14.5 | 101 | 0 | 102% |
| 6 | node-http | 67,583 | 14.29 | 27.00 | 13.28 | 14.9 | 105 | 0 | 100% |
| 7 | h3 | 66,372 | 14.56 | 28.00 | 11.65 | 15.1 | 105 | 0 | 98% |
| 8 | 0http | 63,520 | 15.25 | 33.00 | 11.33 | 20.2 | 146 | 0 | 94% |
| 9 | hono | 63,274 | 15.31 | 30.00 | 10.38 | 15.9 | 105 | 0 | 94% |
| 10 | restify | 51,926 | 18.75 | 40.00 | 9.36 | 19.4 | 114 | 0 | 77% |
| 11 | koa | 48,466 | 20.12 | 44.00 | 8.64 | 20.8 | 119 | 0 | 72% |
| 12 | hapi | 46,898 | 20.84 | 43.00 | 10.47 | 21.6 | 135 | 0 | 69% |
| 13 | tinyhttp | 37,389 | 26.24 | 55.00 | 6.31 | 38.2 | 183 | 0 | 55% |
| 14 | express | 16,245 | 61.03 | 82.00 | 2.90 | 71.0 | 169 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 160,614 | 5.72 | 10.00 | 23.13 | 6.0 | 59 | 0 | 237% |
| 2 | hyper-express | 143,926 | 6.31 | 11.00 | 18.39 | 7.1 | 79 | 0 | 212% |
| 3 | **kidlat** | 142,480 | 6.36 | 10.00 | 25.95 | 6.7 | 64 | 0 | 210% |
| 4 | fastify | 68,616 | 14.11 | 26.00 | 11.91 | 14.6 | 113 | 0 | 101% |
| 5 | node-http | 67,757 | 14.26 | 27.00 | 12.86 | 14.8 | 111 | 0 | 100% |
| 6 | polka | 66,962 | 14.43 | 28.00 | 11.56 | 15.0 | 107 | 0 | 99% |
| 7 | hono | 62,601 | 15.49 | 31.00 | 9.91 | 16.0 | 110 | 0 | 92% |
| 8 | 0http | 62,490 | 15.48 | 34.00 | 10.79 | 20.5 | 147 | 0 | 92% |
| 9 | h3 | 62,239 | 15.58 | 32.00 | 10.57 | 16.1 | 111 | 0 | 92% |
| 10 | restify | 50,734 | 19.24 | 42.00 | 8.85 | 19.8 | 124 | 0 | 75% |
| 11 | koa | 49,774 | 19.56 | 41.00 | 8.59 | 20.2 | 128 | 0 | 73% |
| 12 | hapi | 44,613 | 21.90 | 47.00 | 9.70 | 22.7 | 136 | 0 | 66% |
| 13 | tinyhttp | 37,500 | 26.17 | 53.00 | 6.12 | 38.2 | 183 | 0 | 55% |
| 14 | express | 16,252 | 61.00 | 83.00 | 2.81 | 70.5 | 174 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 155,453 | 6.11 | 10.00 | 77.39 | 6.3 | 68 | 0 | 475% |
| 2 | uws | 134,062 | 7.15 | 12.00 | 61.63 | 7.6 | 67 | 0 | 410% |
| 3 | hyper-express | 76,204 | 12.63 | 21.00 | 33.79 | 13.5 | 99 | 0 | 233% |
| 4 | 0http | 35,173 | 27.92 | 59.00 | 17.17 | 37.0 | 169 | 0 | 107% |
| 5 | node-http | 32,729 | 30.04 | 62.00 | 16.58 | 31.0 | 104 | 0 | 100% |
| 6 | fastify | 31,629 | 31.12 | 65.00 | 15.47 | 32.1 | 112 | 0 | 97% |
| 7 | h3 | 29,679 | 33.20 | 69.00 | 14.41 | 34.1 | 114 | 0 | 91% |
| 8 | hono | 29,388 | 33.53 | 70.00 | 13.93 | 34.5 | 110 | 0 | 90% |
| 9 | polka | 27,593 | 35.74 | 72.00 | 13.47 | 36.8 | 101 | 0 | 84% |
| 10 | restify | 22,232 | 44.46 | 78.00 | 10.90 | 45.6 | 113 | 0 | 68% |
| 11 | tinyhttp | 20,585 | 48.06 | 84.00 | 11.48 | 64.0 | 187 | 0 | 63% |
| 12 | koa | 19,715 | 50.21 | 83.00 | 9.63 | 51.6 | 125 | 0 | 60% |
| 13 | hapi | 15,932 | 62.22 | 96.00 | 8.16 | 63.4 | 138 | 0 | 49% |
| 14 | express | 9,038 | 110.02 | 146.00 | 4.41 | 123.8 | 175 | 0 | 28% |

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
