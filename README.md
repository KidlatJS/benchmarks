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
Run on 01/02/2027, 16:57:23 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 102,325 | 100,411 | 108,042 | 103,542 | 320% |
| 2 | uws | 20.71.0 | 100,991 | 108,867 | 89,491 | 99,461 | 307% |
| 3 | hyper-express | 7.0.2 | 104,107 | 100,710 | 45,482 | 78,127 | 242% |
| 4 | 0http | 5.2.0 | 52,546 | 49,675 | 21,566 | 38,325 | 118% |
| 5 | node-http | 22.24.0 | 42,800 | 42,864 | 18,446 | 32,345 | 100% |
| 6 | fastify | 5.12.7 | 43,930 | 43,363 | 17,228 | 32,017 | 99% |
| 7 | h3 | 2.0.2 | 42,811 | 40,503 | 16,981 | 30,879 | 95% |
| 8 | hono | 4.13.13 | 42,532 | 41,348 | 16,375 | 30,652 | 95% |
| 9 | polka | 0.5.2 | 44,456 | 41,625 | 15,102 | 30,346 | 94% |
| 10 | restify | 12.0.0 | 32,702 | 32,280 | 12,247 | 23,470 | 73% |
| 11 | koa | 3.2.1 | 30,700 | 29,846 | 11,098 | 21,665 | 67% |
| 12 | hapi | 21.4.10 | 30,687 | 29,971 | 9,185 | 20,366 | 63% |
| 13 | tinyhttp | 3.0.11 | 23,400 | 22,990 | 11,958 | 18,598 | 57% |
| 14 | express | 5.3.0 | 11,007 | 10,798 | 5,984 | 8,926 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 104,107 | 9.19 | 17.00 | 13.90 | 9.8 | 70 | 0 | 243% |
| 2 | **kidlat** | 102,325 | 9.34 | 17.00 | 19.22 | 9.5 | 63 | 0 | 239% |
| 3 | uws | 100,991 | 9.39 | 15.00 | 15.12 | 9.0 | 57 | 0 | 236% |
| 4 | 0http | 52,546 | 18.54 | 32.00 | 9.37 | 19.4 | 102 | 0 | 123% |
| 5 | polka | 44,456 | 22.00 | 38.00 | 7.93 | 22.6 | 101 | 0 | 104% |
| 6 | fastify | 43,930 | 22.26 | 38.00 | 7.88 | 22.9 | 108 | 0 | 103% |
| 7 | h3 | 42,811 | 22.84 | 42.00 | 7.51 | 23.5 | 107 | 0 | 100% |
| 8 | node-http | 42,800 | 22.85 | 42.00 | 8.41 | 23.5 | 102 | 0 | 100% |
| 9 | hono | 42,532 | 23.00 | 40.00 | 6.98 | 23.6 | 103 | 0 | 99% |
| 10 | restify | 32,702 | 30.08 | 58.00 | 5.89 | 30.8 | 112 | 0 | 76% |
| 11 | koa | 30,700 | 32.06 | 58.00 | 5.47 | 32.8 | 115 | 0 | 72% |
| 12 | hapi | 30,687 | 32.08 | 61.00 | 6.85 | 33.0 | 127 | 0 | 72% |
| 13 | tinyhttp | 23,400 | 42.22 | 87.00 | 3.95 | 58.0 | 171 | 0 | 55% |
| 14 | express | 11,007 | 90.29 | 134.00 | 1.96 | 102.5 | 163 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 108,867 | 8.76 | 14.00 | 15.68 | 8.6 | 57 | 0 | 254% |
| 2 | hyper-express | 100,710 | 9.31 | 16.00 | 12.87 | 10.1 | 79 | 0 | 235% |
| 3 | **kidlat** | 100,411 | 9.39 | 14.00 | 18.29 | 9.5 | 63 | 0 | 234% |
| 4 | 0http | 49,675 | 19.63 | 36.00 | 8.57 | 20.5 | 106 | 0 | 116% |
| 5 | fastify | 43,363 | 22.55 | 37.00 | 7.53 | 23.2 | 112 | 0 | 101% |
| 6 | node-http | 42,864 | 22.83 | 38.00 | 8.13 | 23.4 | 107 | 0 | 100% |
| 7 | polka | 41,625 | 23.54 | 45.00 | 7.18 | 24.1 | 107 | 0 | 97% |
| 8 | hono | 41,348 | 23.68 | 43.00 | 6.55 | 24.3 | 108 | 0 | 96% |
| 9 | h3 | 40,503 | 24.18 | 43.00 | 6.88 | 24.8 | 111 | 0 | 94% |
| 10 | restify | 32,280 | 30.47 | 59.00 | 5.63 | 31.1 | 123 | 0 | 75% |
| 11 | hapi | 29,971 | 32.86 | 62.00 | 6.52 | 33.7 | 134 | 0 | 70% |
| 12 | koa | 29,846 | 32.99 | 63.00 | 5.15 | 33.7 | 125 | 0 | 70% |
| 13 | tinyhttp | 22,990 | 42.98 | 83.00 | 3.75 | 58.7 | 176 | 0 | 54% |
| 14 | express | 10,798 | 92.00 | 126.00 | 1.86 | 103.8 | 162 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 108,042 | 8.72 | 15.00 | 53.79 | 9.1 | 68 | 0 | 586% |
| 2 | uws | 89,491 | 10.58 | 20.00 | 41.14 | 11.4 | 67 | 0 | 485% |
| 3 | hyper-express | 45,482 | 21.45 | 35.00 | 20.17 | 22.4 | 99 | 0 | 247% |
| 4 | 0http | 21,566 | 45.85 | 90.00 | 10.53 | 47.6 | 110 | 0 | 117% |
| 5 | node-http | 18,446 | 53.69 | 78.00 | 9.34 | 54.9 | 105 | 0 | 100% |
| 6 | fastify | 17,228 | 57.52 | 94.00 | 8.43 | 58.8 | 110 | 0 | 93% |
| 7 | h3 | 16,981 | 58.36 | 87.00 | 8.24 | 59.6 | 109 | 0 | 92% |
| 8 | hono | 16,375 | 60.54 | 93.00 | 7.76 | 61.9 | 103 | 0 | 89% |
| 9 | polka | 15,102 | 65.68 | 97.00 | 7.37 | 67.2 | 99 | 0 | 82% |
| 10 | restify | 12,247 | 81.05 | 119.00 | 6.00 | 82.8 | 111 | 0 | 66% |
| 11 | tinyhttp | 11,958 | 83.07 | 114.00 | 6.67 | 102.2 | 178 | 0 | 65% |
| 12 | koa | 11,098 | 89.52 | 123.00 | 5.42 | 91.5 | 121 | 0 | 60% |
| 13 | hapi | 9,185 | 108.25 | 147.00 | 4.70 | 109.9 | 135 | 0 | 50% |
| 14 | express | 5,984 | 166.31 | 210.00 | 2.92 | 183.3 | 162 | 0 | 32% |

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
