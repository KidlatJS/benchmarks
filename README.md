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
Run on 12/28/2026, 13:48:40 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 102,822 | 102,221 | 107,339 | 104,103 | 321% |
| 2 | uws | 20.71.0 | 100,966 | 107,989 | 88,394 | 98,778 | 305% |
| 3 | hyper-express | 7.0.2 | 105,878 | 101,397 | 43,275 | 77,450 | 239% |
| 4 | 0http | 5.2.0 | 50,659 | 49,309 | 21,072 | 37,477 | 116% |
| 5 | node-http | 22.24.0 | 43,277 | 43,187 | 18,260 | 32,437 | 100% |
| 6 | fastify | 5.12.7 | 42,614 | 41,544 | 16,957 | 31,079 | 96% |
| 7 | polka | 0.5.2 | 44,048 | 41,680 | 15,512 | 30,538 | 94% |
| 8 | hono | 4.13.13 | 41,135 | 39,934 | 16,559 | 30,075 | 93% |
| 9 | h3 | 2.0.2 | 41,474 | 39,079 | 16,689 | 30,018 | 93% |
| 10 | restify | 12.0.0 | 32,164 | 32,147 | 12,049 | 23,182 | 71% |
| 11 | koa | 3.2.1 | 30,555 | 30,001 | 10,547 | 21,303 | 66% |
| 12 | hapi | 21.4.10 | 30,814 | 29,875 | 9,226 | 20,403 | 63% |
| 13 | tinyhttp | 3.0.11 | 23,645 | 23,207 | 11,832 | 18,656 | 58% |
| 14 | express | 5.3.0 | 11,227 | 10,962 | 5,882 | 8,979 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 105,878 | 8.99 | 17.00 | 14.14 | 9.6 | 70 | 0 | 245% |
| 2 | **kidlat** | 102,822 | 9.31 | 15.00 | 19.32 | 9.4 | 63 | 0 | 238% |
| 3 | uws | 100,966 | 9.41 | 15.00 | 15.12 | 8.9 | 57 | 0 | 233% |
| 4 | 0http | 50,659 | 19.24 | 34.00 | 9.03 | 20.0 | 102 | 0 | 117% |
| 5 | polka | 44,048 | 22.20 | 36.00 | 7.86 | 22.8 | 101 | 0 | 102% |
| 6 | node-http | 43,277 | 22.60 | 42.00 | 8.50 | 23.2 | 105 | 0 | 100% |
| 7 | fastify | 42,614 | 22.96 | 42.00 | 7.64 | 23.6 | 106 | 0 | 98% |
| 8 | h3 | 41,474 | 23.61 | 47.00 | 7.28 | 24.2 | 106 | 0 | 96% |
| 9 | hono | 41,135 | 23.81 | 50.00 | 6.75 | 24.5 | 107 | 0 | 95% |
| 10 | restify | 32,164 | 30.59 | 60.00 | 5.80 | 31.3 | 113 | 0 | 74% |
| 11 | hapi | 30,814 | 31.94 | 61.00 | 6.88 | 32.9 | 119 | 0 | 71% |
| 12 | koa | 30,555 | 32.22 | 62.00 | 5.45 | 33.0 | 115 | 0 | 71% |
| 13 | tinyhttp | 23,645 | 41.78 | 86.00 | 3.99 | 56.3 | 173 | 0 | 55% |
| 14 | express | 11,227 | 88.49 | 118.00 | 2.00 | 100.3 | 160 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 107,989 | 8.77 | 15.00 | 15.55 | 8.6 | 57 | 0 | 250% |
| 2 | **kidlat** | 102,221 | 9.32 | 14.00 | 18.62 | 9.5 | 63 | 0 | 237% |
| 3 | hyper-express | 101,397 | 9.34 | 18.00 | 12.96 | 10.0 | 78 | 0 | 235% |
| 4 | 0http | 49,309 | 19.78 | 40.00 | 8.51 | 20.6 | 107 | 0 | 114% |
| 5 | node-http | 43,187 | 22.65 | 45.00 | 8.20 | 23.2 | 110 | 0 | 100% |
| 6 | polka | 41,680 | 23.50 | 40.00 | 7.19 | 24.1 | 106 | 0 | 97% |
| 7 | fastify | 41,544 | 23.57 | 51.00 | 7.21 | 24.2 | 111 | 0 | 96% |
| 8 | hono | 39,934 | 24.53 | 48.00 | 6.32 | 25.1 | 112 | 0 | 92% |
| 9 | h3 | 39,079 | 25.09 | 49.00 | 6.63 | 25.7 | 112 | 0 | 90% |
| 10 | restify | 32,147 | 30.60 | 57.00 | 5.61 | 31.2 | 124 | 0 | 74% |
| 11 | koa | 30,001 | 32.82 | 64.00 | 5.18 | 33.5 | 125 | 0 | 69% |
| 12 | hapi | 29,875 | 32.96 | 63.00 | 6.50 | 33.8 | 130 | 0 | 69% |
| 13 | tinyhttp | 23,207 | 42.58 | 84.00 | 3.78 | 57.4 | 173 | 0 | 54% |
| 14 | express | 10,962 | 90.64 | 132.00 | 1.89 | 102.1 | 161 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 107,339 | 8.79 | 15.00 | 53.44 | 9.2 | 64 | 0 | 588% |
| 2 | uws | 88,394 | 10.73 | 21.00 | 40.63 | 11.6 | 67 | 0 | 484% |
| 3 | hyper-express | 43,275 | 22.62 | 36.00 | 19.19 | 23.6 | 101 | 0 | 237% |
| 4 | 0http | 21,072 | 46.93 | 97.00 | 10.29 | 48.7 | 110 | 0 | 115% |
| 5 | node-http | 18,260 | 54.25 | 77.00 | 9.25 | 55.5 | 107 | 0 | 100% |
| 6 | fastify | 16,957 | 58.44 | 87.00 | 8.30 | 59.7 | 108 | 0 | 93% |
| 7 | h3 | 16,689 | 59.39 | 87.00 | 8.10 | 60.7 | 108 | 0 | 91% |
| 8 | hono | 16,559 | 59.86 | 90.00 | 7.85 | 61.2 | 104 | 0 | 91% |
| 9 | polka | 15,512 | 63.93 | 93.00 | 7.57 | 65.5 | 98 | 0 | 85% |
| 10 | restify | 12,049 | 82.43 | 116.00 | 5.91 | 84.2 | 112 | 0 | 66% |
| 11 | tinyhttp | 11,832 | 83.96 | 114.00 | 6.60 | 103.2 | 177 | 0 | 65% |
| 12 | koa | 10,547 | 94.22 | 128.00 | 5.15 | 96.2 | 117 | 0 | 58% |
| 13 | hapi | 9,226 | 107.76 | 147.00 | 4.72 | 109.4 | 135 | 0 | 51% |
| 14 | express | 5,882 | 169.14 | 211.00 | 2.87 | 186.5 | 162 | 0 | 32% |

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
