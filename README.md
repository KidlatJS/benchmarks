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
Run on 01/01/2027, 06:34:16 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 100,869 | 100,558 | 110,053 | 103,735 | 333% |
| 2 | uws | 20.71.0 | 100,576 | 106,322 | 88,146 | 98,048 | 314% |
| 3 | hyper-express | 7.0.2 | 106,126 | 96,483 | 45,802 | 77,694 | 249% |
| 4 | 0http | 5.2.0 | 44,560 | 45,195 | 20,253 | 34,422 | 110% |
| 5 | node-http | 22.24.0 | 41,849 | 41,779 | 17,346 | 31,185 | 100% |
| 6 | fastify | 5.12.7 | 41,955 | 41,293 | 16,565 | 30,616 | 98% |
| 7 | polka | 0.5.2 | 43,358 | 40,776 | 15,311 | 30,025 | 96% |
| 8 | hono | 4.13.13 | 41,428 | 40,436 | 15,734 | 29,760 | 95% |
| 9 | h3 | 2.0.2 | 40,750 | 38,651 | 16,239 | 29,463 | 94% |
| 10 | restify | 12.0.0 | 32,335 | 31,705 | 11,995 | 23,082 | 74% |
| 11 | koa | 3.2.1 | 29,433 | 28,707 | 10,346 | 20,600 | 66% |
| 12 | hapi | 21.4.10 | 31,054 | 30,206 | 9,207 | 20,517 | 66% |
| 13 | tinyhttp | 3.0.11 | 22,699 | 22,648 | 11,523 | 18,094 | 58% |
| 14 | express | 5.3.0 | 10,828 | 10,816 | 5,854 | 8,817 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 106,126 | 8.93 | 17.00 | 14.17 | 9.6 | 70 | 0 | 254% |
| 2 | **kidlat** | 100,869 | 9.47 | 18.00 | 18.95 | 9.6 | 63 | 0 | 241% |
| 3 | uws | 100,576 | 9.43 | 16.00 | 15.06 | 9.0 | 57 | 0 | 240% |
| 4 | 0http | 44,560 | 21.94 | 49.00 | 7.95 | 28.1 | 145 | 0 | 106% |
| 5 | polka | 43,358 | 22.56 | 42.00 | 7.73 | 23.2 | 97 | 0 | 104% |
| 6 | fastify | 41,955 | 23.35 | 41.00 | 7.52 | 24.0 | 103 | 0 | 100% |
| 7 | node-http | 41,849 | 23.40 | 42.00 | 8.22 | 24.0 | 104 | 0 | 100% |
| 8 | hono | 41,428 | 23.63 | 42.00 | 6.80 | 24.3 | 107 | 0 | 99% |
| 9 | h3 | 40,750 | 24.05 | 49.00 | 7.15 | 24.7 | 108 | 0 | 97% |
| 10 | restify | 32,335 | 30.44 | 60.00 | 5.83 | 31.1 | 113 | 0 | 77% |
| 11 | hapi | 31,054 | 31.70 | 63.00 | 6.93 | 32.6 | 120 | 0 | 74% |
| 12 | koa | 29,433 | 33.46 | 65.00 | 5.25 | 34.2 | 114 | 0 | 70% |
| 13 | tinyhttp | 22,699 | 43.54 | 90.00 | 3.83 | 59.0 | 173 | 0 | 54% |
| 14 | express | 10,828 | 91.78 | 131.00 | 1.93 | 105.6 | 154 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 106,322 | 9.00 | 13.00 | 15.31 | 8.7 | 57 | 0 | 254% |
| 2 | **kidlat** | 100,558 | 9.47 | 17.00 | 18.31 | 9.6 | 63 | 0 | 241% |
| 3 | hyper-express | 96,483 | 9.85 | 20.00 | 12.33 | 10.5 | 78 | 0 | 231% |
| 4 | 0http | 45,195 | 21.63 | 51.00 | 7.80 | 27.5 | 146 | 0 | 108% |
| 5 | node-http | 41,779 | 23.45 | 42.00 | 7.93 | 24.0 | 108 | 0 | 100% |
| 6 | fastify | 41,293 | 23.72 | 40.00 | 7.17 | 24.3 | 108 | 0 | 99% |
| 7 | polka | 40,776 | 24.02 | 45.00 | 7.04 | 24.6 | 103 | 0 | 98% |
| 8 | hono | 40,436 | 24.22 | 43.00 | 6.40 | 24.8 | 112 | 0 | 97% |
| 9 | h3 | 38,651 | 25.37 | 49.00 | 6.56 | 26.0 | 112 | 0 | 93% |
| 10 | restify | 31,705 | 31.02 | 61.00 | 5.53 | 31.7 | 124 | 0 | 76% |
| 11 | hapi | 30,206 | 32.60 | 62.00 | 6.57 | 33.4 | 137 | 0 | 72% |
| 12 | koa | 28,707 | 34.32 | 65.00 | 4.96 | 35.0 | 123 | 0 | 69% |
| 13 | tinyhttp | 22,648 | 43.64 | 84.00 | 3.69 | 59.3 | 178 | 0 | 54% |
| 14 | express | 10,816 | 91.87 | 139.00 | 1.87 | 104.8 | 154 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 110,053 | 8.52 | 16.00 | 54.79 | 8.9 | 64 | 0 | 634% |
| 2 | uws | 88,146 | 10.79 | 20.00 | 40.52 | 11.6 | 67 | 0 | 508% |
| 3 | hyper-express | 45,802 | 21.31 | 35.00 | 20.31 | 22.3 | 100 | 0 | 264% |
| 4 | 0http | 20,253 | 48.87 | 101.00 | 9.89 | 59.7 | 167 | 0 | 117% |
| 5 | node-http | 17,346 | 57.12 | 86.00 | 8.78 | 58.5 | 112 | 0 | 100% |
| 6 | fastify | 16,565 | 59.83 | 88.00 | 8.10 | 61.1 | 111 | 0 | 96% |
| 7 | h3 | 16,239 | 61.04 | 99.00 | 7.88 | 62.4 | 105 | 0 | 94% |
| 8 | hono | 15,734 | 63.02 | 92.00 | 7.46 | 64.5 | 110 | 0 | 91% |
| 9 | polka | 15,311 | 64.77 | 93.00 | 7.48 | 66.4 | 101 | 0 | 88% |
| 10 | restify | 11,995 | 82.79 | 121.00 | 5.88 | 84.5 | 112 | 0 | 69% |
| 11 | tinyhttp | 11,523 | 86.21 | 121.00 | 6.43 | 106.6 | 182 | 0 | 66% |
| 12 | koa | 10,346 | 96.03 | 131.00 | 5.05 | 98.3 | 112 | 0 | 60% |
| 13 | hapi | 9,207 | 108.01 | 144.00 | 4.71 | 109.6 | 138 | 0 | 53% |
| 14 | express | 5,854 | 170.01 | 212.00 | 2.86 | 189.7 | 155 | 0 | 34% |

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
