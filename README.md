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
Run on 12/18/2026, 05:03:02 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 197,293 | 195,190 | 163,904 | 184,808 | 275% |
| 2 | **kidlat** | 2.6.0 | 178,435 | 169,264 | 164,390 | 170,598 | 254% |
| 3 | hyper-express | 7.0.2 | 182,941 | 176,048 | 100,992 | 148,164 | 220% |
| 4 | node-http | 22.23.5 | 79,184 | 79,411 | 48,318 | 67,227 | 100% |
| 5 | fastify | 5.12.7 | 80,792 | 78,659 | 44,164 | 65,473 | 97% |
| 6 | 0http | 5.2.0 | 80,688 | 77,861 | 43,675 | 64,981 | 97% |
| 7 | h3 | 2.0.2 | 73,998 | 73,374 | 45,506 | 62,750 | 93% |
| 8 | hono | 4.13.13 | 74,110 | 75,043 | 43,352 | 62,240 | 93% |
| 9 | polka | 0.5.2 | 76,568 | 74,694 | 42,002 | 62,164 | 92% |
| 10 | restify | 12.0.0 | 65,104 | 63,914 | 34,582 | 52,402 | 78% |
| 11 | koa | 3.2.1 | 62,338 | 62,696 | 33,615 | 50,836 | 76% |
| 12 | hapi | 21.4.10 | 58,832 | 54,914 | 28,139 | 44,964 | 67% |
| 13 | tinyhttp | 3.0.11 | 46,346 | 43,794 | 28,575 | 38,708 | 58% |
| 14 | express | 5.3.0 | 20,488 | 19,790 | 13,854 | 17,776 | 26% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 197,293 | 4.50 | 7.00 | 29.54 | 4.9 | 58 | 0 | 249% |
| 2 | hyper-express | 182,941 | 5.07 | 7.00 | 24.43 | 5.6 | 71 | 0 | 231% |
| 3 | **kidlat** | 178,435 | 5.17 | 8.00 | 33.53 | 5.3 | 63 | 0 | 225% |
| 4 | fastify | 80,792 | 11.87 | 23.00 | 14.49 | 12.4 | 109 | 0 | 102% |
| 5 | 0http | 80,688 | 11.91 | 23.00 | 14.39 | 12.7 | 131 | 0 | 102% |
| 6 | node-http | 79,184 | 12.13 | 22.00 | 15.56 | 12.7 | 102 | 0 | 100% |
| 7 | polka | 76,568 | 12.57 | 25.00 | 13.65 | 13.1 | 99 | 0 | 97% |
| 8 | hono | 74,110 | 12.99 | 26.00 | 12.16 | 13.6 | 104 | 0 | 94% |
| 9 | h3 | 73,998 | 13.01 | 26.00 | 12.98 | 13.6 | 107 | 0 | 93% |
| 10 | restify | 65,104 | 14.87 | 30.00 | 11.73 | 15.5 | 114 | 0 | 82% |
| 11 | koa | 62,338 | 15.54 | 32.00 | 11.12 | 16.2 | 122 | 0 | 79% |
| 12 | hapi | 58,832 | 16.49 | 32.00 | 13.13 | 17.3 | 119 | 0 | 74% |
| 13 | tinyhttp | 46,346 | 21.08 | 41.00 | 7.82 | 33.2 | 190 | 0 | 59% |
| 14 | express | 20,488 | 48.29 | 77.00 | 3.65 | 59.0 | 189 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 195,190 | 4.63 | 6.00 | 28.11 | 5.0 | 59 | 0 | 246% |
| 2 | hyper-express | 176,048 | 5.22 | 8.00 | 22.50 | 5.8 | 79 | 0 | 222% |
| 3 | **kidlat** | 169,264 | 5.43 | 8.00 | 30.83 | 5.6 | 64 | 0 | 213% |
| 4 | node-http | 79,411 | 12.09 | 22.00 | 15.07 | 12.6 | 107 | 0 | 100% |
| 5 | fastify | 78,659 | 12.22 | 22.00 | 13.65 | 12.8 | 113 | 0 | 99% |
| 6 | 0http | 77,861 | 12.35 | 26.00 | 13.44 | 13.2 | 131 | 0 | 98% |
| 7 | hono | 75,043 | 12.83 | 25.00 | 11.88 | 13.4 | 109 | 0 | 94% |
| 8 | polka | 74,694 | 12.89 | 25.00 | 12.89 | 13.5 | 104 | 0 | 94% |
| 9 | h3 | 73,374 | 13.13 | 26.00 | 12.46 | 13.7 | 111 | 0 | 92% |
| 10 | restify | 63,914 | 15.15 | 30.00 | 11.15 | 15.7 | 125 | 0 | 80% |
| 11 | koa | 62,696 | 15.45 | 31.00 | 10.82 | 16.0 | 131 | 0 | 79% |
| 12 | hapi | 54,914 | 17.71 | 35.00 | 11.94 | 18.5 | 131 | 0 | 69% |
| 13 | tinyhttp | 43,794 | 22.34 | 45.00 | 7.14 | 36.1 | 190 | 0 | 55% |
| 14 | express | 19,790 | 50.02 | 64.00 | 3.42 | 60.7 | 189 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 164,390 | 5.57 | 9.00 | 81.82 | 5.9 | 68 | 0 | 340% |
| 2 | uws | 163,904 | 5.55 | 8.00 | 75.34 | 6.3 | 67 | 0 | 339% |
| 3 | hyper-express | 100,992 | 9.38 | 14.00 | 44.79 | 10.4 | 101 | 0 | 209% |
| 4 | node-http | 48,318 | 20.20 | 44.00 | 24.47 | 21.1 | 113 | 0 | 100% |
| 5 | h3 | 45,506 | 21.48 | 48.00 | 22.09 | 22.5 | 113 | 0 | 94% |
| 6 | fastify | 44,164 | 22.14 | 50.00 | 21.61 | 23.2 | 114 | 0 | 91% |
| 7 | 0http | 43,675 | 22.40 | 49.00 | 21.33 | 24.0 | 134 | 0 | 90% |
| 8 | hono | 43,352 | 22.56 | 52.00 | 20.55 | 23.6 | 107 | 0 | 90% |
| 9 | polka | 42,002 | 23.31 | 52.00 | 20.51 | 24.8 | 101 | 0 | 87% |
| 10 | restify | 34,582 | 28.42 | 65.00 | 16.95 | 29.5 | 117 | 0 | 72% |
| 11 | koa | 33,615 | 29.24 | 68.00 | 16.41 | 30.7 | 121 | 0 | 70% |
| 12 | tinyhttp | 28,575 | 34.49 | 73.00 | 15.94 | 52.3 | 196 | 0 | 59% |
| 13 | hapi | 28,139 | 35.03 | 70.00 | 14.41 | 36.4 | 138 | 0 | 58% |
| 14 | express | 13,854 | 71.62 | 101.00 | 6.76 | 87.0 | 190 | 0 | 29% |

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
