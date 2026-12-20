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
Run on 12/21/2026, 07:18:07 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 202,448 | 204,122 | 189,594 | 198,613 | 208% |
| 2 | **kidlat** | 2.6.0 | 177,542 | 172,480 | 212,509 | 186,698 | 196% |
| 3 | hyper-express | 7.0.2 | 239,411 | 229,155 | 105,733 | 179,678 | 188% |
| 4 | node-http | 22.24.0 | 114,979 | 114,650 | 65,775 | 95,357 | 100% |
| 5 | fastify | 5.12.7 | 117,909 | 117,934 | 61,310 | 94,821 | 99% |
| 6 | hono | 4.13.13 | 115,342 | 111,270 | 58,736 | 91,010 | 95% |
| 7 | polka | 0.5.2 | 118,413 | 111,912 | 55,668 | 90,357 | 95% |
| 8 | h3 | 2.0.2 | 113,461 | 108,195 | 60,003 | 90,311 | 95% |
| 9 | 0http | 5.2.0 | 104,346 | 102,181 | 55,802 | 84,107 | 88% |
| 10 | restify | 12.0.0 | 85,499 | 83,560 | 43,405 | 67,686 | 71% |
| 11 | koa | 3.2.1 | 82,790 | 81,477 | 39,829 | 64,526 | 68% |
| 12 | hapi | 21.4.10 | 75,914 | 73,067 | 32,603 | 56,550 | 59% |
| 13 | tinyhttp | 3.0.11 | 57,243 | 56,854 | 36,181 | 49,014 | 51% |
| 14 | express | 5.3.0 | 22,383 | 22,048 | 15,113 | 19,538 | 20% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 239,411 | 3.66 | 6.00 | 31.97 | 4.4 | 79 | 0 | 208% |
| 2 | uws | 202,448 | 4.29 | 7.00 | 30.31 | 4.6 | 57 | 0 | 176% |
| 3 | **kidlat** | 177,542 | 5.13 | 8.00 | 33.36 | 5.3 | 64 | 0 | 154% |
| 4 | polka | 118,413 | 7.95 | 12.00 | 21.12 | 8.5 | 97 | 0 | 103% |
| 5 | fastify | 117,909 | 7.98 | 12.00 | 21.14 | 8.5 | 106 | 0 | 103% |
| 6 | hono | 115,342 | 8.12 | 13.00 | 18.92 | 8.7 | 104 | 0 | 100% |
| 7 | node-http | 114,979 | 8.21 | 12.00 | 22.59 | 8.8 | 105 | 0 | 100% |
| 8 | h3 | 113,461 | 8.31 | 13.00 | 19.91 | 8.9 | 108 | 0 | 99% |
| 9 | 0http | 104,346 | 9.05 | 19.00 | 18.61 | 13.1 | 140 | 0 | 91% |
| 10 | restify | 85,499 | 11.16 | 21.00 | 15.41 | 11.8 | 113 | 0 | 74% |
| 11 | koa | 82,790 | 11.51 | 22.00 | 14.76 | 12.2 | 114 | 0 | 72% |
| 12 | hapi | 75,914 | 12.79 | 23.00 | 16.94 | 13.4 | 124 | 0 | 66% |
| 13 | tinyhttp | 57,243 | 16.96 | 34.00 | 9.66 | 28.5 | 197 | 0 | 50% |
| 14 | express | 22,383 | 44.17 | 85.00 | 3.99 | 52.2 | 189 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 229,155 | 4.03 | 6.00 | 29.28 | 4.6 | 79 | 0 | 200% |
| 2 | uws | 204,122 | 4.24 | 7.00 | 29.39 | 4.5 | 59 | 0 | 178% |
| 3 | **kidlat** | 172,480 | 5.23 | 8.00 | 31.42 | 5.3 | 64 | 0 | 150% |
| 4 | fastify | 117,934 | 7.95 | 11.00 | 20.47 | 8.5 | 111 | 0 | 103% |
| 5 | node-http | 114,650 | 8.24 | 12.00 | 21.76 | 8.8 | 110 | 0 | 100% |
| 6 | polka | 111,912 | 8.46 | 12.00 | 19.32 | 9.0 | 103 | 0 | 98% |
| 7 | hono | 111,270 | 8.53 | 14.00 | 17.62 | 9.0 | 109 | 0 | 97% |
| 8 | h3 | 108,195 | 8.74 | 13.00 | 18.37 | 9.3 | 112 | 0 | 94% |
| 9 | 0http | 102,181 | 9.29 | 19.00 | 17.64 | 13.3 | 142 | 0 | 89% |
| 10 | restify | 83,560 | 11.48 | 22.00 | 14.58 | 12.1 | 124 | 0 | 73% |
| 11 | koa | 81,477 | 11.71 | 22.00 | 14.06 | 12.4 | 123 | 0 | 71% |
| 12 | hapi | 73,067 | 13.15 | 24.00 | 15.89 | 14.1 | 140 | 0 | 64% |
| 13 | tinyhttp | 56,854 | 17.11 | 32.00 | 9.27 | 28.8 | 196 | 0 | 50% |
| 14 | express | 22,048 | 44.83 | 84.00 | 3.81 | 52.7 | 189 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 212,509 | 4.15 | 7.00 | 105.79 | 4.6 | 67 | 0 | 323% |
| 2 | uws | 189,594 | 4.78 | 8.00 | 87.15 | 5.6 | 68 | 0 | 288% |
| 3 | hyper-express | 105,733 | 9.01 | 12.00 | 46.89 | 10.0 | 100 | 0 | 161% |
| 4 | node-http | 65,775 | 14.68 | 33.00 | 33.31 | 15.6 | 109 | 0 | 100% |
| 5 | fastify | 61,310 | 15.80 | 37.00 | 29.99 | 16.7 | 114 | 0 | 93% |
| 6 | h3 | 60,003 | 16.15 | 37.00 | 29.13 | 17.0 | 113 | 0 | 91% |
| 7 | hono | 58,736 | 16.59 | 37.00 | 27.84 | 17.4 | 114 | 0 | 89% |
| 8 | 0http | 55,802 | 17.43 | 37.00 | 27.25 | 24.3 | 179 | 0 | 85% |
| 9 | polka | 55,668 | 17.46 | 40.00 | 27.18 | 18.6 | 106 | 0 | 85% |
| 10 | restify | 43,405 | 22.59 | 50.00 | 21.28 | 23.6 | 123 | 0 | 66% |
| 11 | koa | 39,829 | 24.60 | 54.00 | 19.45 | 25.8 | 115 | 0 | 61% |
| 12 | tinyhttp | 36,181 | 27.14 | 60.00 | 20.18 | 41.6 | 202 | 0 | 55% |
| 13 | hapi | 32,603 | 30.18 | 66.00 | 16.70 | 31.2 | 141 | 0 | 50% |
| 14 | express | 15,113 | 65.61 | 84.00 | 7.38 | 76.6 | 190 | 0 | 23% |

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
