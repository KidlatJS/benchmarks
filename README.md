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
Run on 01/01/2027, 11:41:03 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 130,896 | 127,667 | 101,301 | 119,181 | 294% |
| 2 | **kidlat** | 2.6.0 | 110,616 | 108,968 | 120,430 | 113,227 | 279% |
| 3 | hyper-express | 7.0.2 | 116,520 | 109,704 | 56,550 | 89,747 | 221% |
| 4 | fastify | 5.12.7 | 53,192 | 53,273 | 24,118 | 40,885 | 101% |
| 5 | node-http | 22.24.0 | 51,849 | 51,566 | 24,920 | 40,540 | 100% |
| 6 | polka | 0.5.2 | 52,853 | 51,494 | 22,050 | 39,151 | 97% |
| 7 | hono | 4.13.13 | 52,036 | 50,818 | 22,428 | 38,997 | 96% |
| 8 | 0http | 5.2.0 | 45,194 | 44,831 | 25,842 | 37,411 | 92% |
| 9 | h3 | 2.0.2 | 49,816 | 47,686 | 21,080 | 36,859 | 91% |
| 10 | restify | 12.0.0 | 39,640 | 38,688 | 17,735 | 30,073 | 74% |
| 11 | koa | 3.2.1 | 38,974 | 38,249 | 14,889 | 28,103 | 69% |
| 12 | hapi | 21.4.10 | 35,397 | 34,494 | 12,001 | 24,470 | 60% |
| 13 | tinyhttp | 3.0.11 | 28,156 | 28,534 | 16,379 | 23,609 | 58% |
| 14 | express | 5.3.0 | 12,895 | 12,731 | 7,144 | 10,546 | 26% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 130,896 | 7.14 | 11.00 | 19.60 | 7.5 | 57 | 0 | 252% |
| 2 | hyper-express | 116,520 | 8.16 | 13.00 | 15.56 | 8.8 | 71 | 0 | 225% |
| 3 | **kidlat** | 110,616 | 8.44 | 12.00 | 20.78 | 8.6 | 63 | 0 | 213% |
| 4 | fastify | 53,192 | 18.30 | 36.00 | 9.54 | 18.9 | 103 | 0 | 103% |
| 5 | polka | 52,853 | 18.43 | 38.00 | 9.43 | 19.0 | 101 | 0 | 102% |
| 6 | hono | 52,036 | 18.71 | 36.00 | 8.54 | 19.3 | 103 | 0 | 100% |
| 7 | node-http | 51,849 | 18.79 | 35.00 | 10.19 | 19.4 | 107 | 0 | 100% |
| 8 | h3 | 49,816 | 19.58 | 38.00 | 8.74 | 20.2 | 104 | 0 | 96% |
| 9 | 0http | 45,194 | 21.63 | 45.00 | 8.06 | 29.0 | 145 | 0 | 87% |
| 10 | restify | 39,640 | 24.73 | 51.00 | 7.14 | 25.5 | 113 | 0 | 76% |
| 11 | koa | 38,974 | 25.15 | 52.00 | 6.95 | 25.9 | 116 | 0 | 75% |
| 12 | hapi | 35,397 | 27.75 | 57.00 | 7.90 | 28.7 | 124 | 0 | 68% |
| 13 | tinyhttp | 28,156 | 35.02 | 76.00 | 4.75 | 52.5 | 174 | 0 | 54% |
| 14 | express | 12,895 | 76.99 | 104.00 | 2.30 | 88.9 | 160 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 127,667 | 7.31 | 13.00 | 18.39 | 7.7 | 59 | 0 | 248% |
| 2 | hyper-express | 109,704 | 8.55 | 15.00 | 14.02 | 9.3 | 78 | 0 | 213% |
| 3 | **kidlat** | 108,968 | 8.63 | 13.00 | 19.85 | 8.6 | 64 | 0 | 211% |
| 4 | fastify | 53,273 | 18.26 | 33.00 | 9.25 | 18.8 | 109 | 0 | 103% |
| 5 | node-http | 51,566 | 18.90 | 34.00 | 9.79 | 19.5 | 111 | 0 | 100% |
| 6 | polka | 51,494 | 18.91 | 36.00 | 8.89 | 19.5 | 107 | 0 | 100% |
| 7 | hono | 50,818 | 19.19 | 40.00 | 8.05 | 19.8 | 108 | 0 | 99% |
| 8 | h3 | 47,686 | 20.46 | 40.00 | 8.10 | 21.1 | 109 | 0 | 92% |
| 9 | 0http | 44,831 | 21.82 | 48.00 | 7.74 | 29.1 | 147 | 0 | 87% |
| 10 | restify | 38,688 | 25.34 | 51.00 | 6.75 | 26.0 | 124 | 0 | 75% |
| 11 | koa | 38,249 | 25.64 | 51.00 | 6.60 | 26.3 | 125 | 0 | 74% |
| 12 | hapi | 34,494 | 28.48 | 56.00 | 7.50 | 29.4 | 141 | 0 | 67% |
| 13 | tinyhttp | 28,534 | 34.54 | 70.00 | 4.65 | 51.9 | 174 | 0 | 55% |
| 14 | express | 12,731 | 77.99 | 103.00 | 2.20 | 89.7 | 173 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 120,430 | 7.97 | 13.00 | 59.95 | 8.2 | 64 | 0 | 483% |
| 2 | uws | 101,301 | 9.38 | 16.00 | 46.56 | 10.1 | 66 | 0 | 407% |
| 3 | hyper-express | 56,550 | 17.18 | 28.00 | 25.08 | 18.2 | 101 | 0 | 227% |
| 4 | 0http | 25,842 | 38.19 | 82.00 | 12.62 | 50.7 | 167 | 0 | 104% |
| 5 | node-http | 24,920 | 39.62 | 79.00 | 12.62 | 40.9 | 110 | 0 | 100% |
| 6 | fastify | 24,118 | 40.94 | 80.00 | 11.80 | 42.1 | 105 | 0 | 97% |
| 7 | hono | 22,428 | 44.07 | 85.00 | 10.63 | 45.3 | 113 | 0 | 90% |
| 8 | polka | 22,050 | 44.84 | 85.00 | 10.77 | 46.3 | 103 | 0 | 88% |
| 9 | h3 | 21,080 | 46.92 | 88.00 | 10.23 | 48.3 | 112 | 0 | 85% |
| 10 | restify | 17,735 | 55.84 | 92.00 | 8.69 | 57.4 | 112 | 0 | 71% |
| 11 | tinyhttp | 16,379 | 60.53 | 98.00 | 9.14 | 81.9 | 178 | 0 | 66% |
| 12 | koa | 14,889 | 66.62 | 110.00 | 7.27 | 68.4 | 114 | 0 | 60% |
| 13 | hapi | 12,001 | 82.76 | 122.00 | 6.15 | 84.5 | 140 | 0 | 48% |
| 14 | express | 7,144 | 139.28 | 182.00 | 3.49 | 156.5 | 173 | 0 | 29% |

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
