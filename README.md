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
Run on 12/01/2026, 05:06:01 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 155,878 | 162,877 | 132,142 | 149,703 | 281% |
| 2 | **kidlat** | 2.6.0 | 143,334 | 139,795 | 153,994 | 145,584 | 274% |
| 3 | hyper-express | 7.0.2 | 147,766 | 144,253 | 74,922 | 116,888 | 220% |
| 4 | 0http | 5.2.0 | 72,308 | 71,026 | 36,796 | 57,385 | 108% |
| 5 | fastify | 5.12.7 | 68,378 | 67,719 | 32,754 | 53,329 | 100% |
| 6 | node-http | 22.23.5 | 66,172 | 66,859 | 34,088 | 53,229 | 100% |
| 7 | h3 | 2.0.2 | 67,653 | 64,459 | 31,088 | 51,371 | 97% |
| 8 | polka | 0.5.2 | 69,436 | 67,261 | 28,472 | 51,042 | 96% |
| 9 | hono | 4.13.13 | 65,938 | 64,814 | 29,399 | 50,086 | 94% |
| 10 | restify | 12.0.0 | 51,618 | 51,767 | 23,312 | 39,641 | 74% |
| 11 | koa | 3.2.1 | 51,207 | 50,167 | 20,178 | 37,286 | 70% |
| 12 | hapi | 21.4.10 | 45,069 | 45,250 | 15,129 | 31,364 | 59% |
| 13 | tinyhttp | 3.0.11 | 37,533 | 37,179 | 20,372 | 30,520 | 57% |
| 14 | express | 5.3.0 | 15,999 | 16,156 | 8,704 | 13,103 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 155,878 | 6.02 | 10.00 | 23.34 | 6.1 | 58 | 0 | 236% |
| 2 | hyper-express | 147,766 | 6.20 | 11.00 | 19.73 | 6.9 | 71 | 0 | 223% |
| 3 | **kidlat** | 143,334 | 6.37 | 10.00 | 26.93 | 6.7 | 64 | 0 | 217% |
| 4 | 0http | 72,308 | 13.32 | 25.00 | 12.90 | 14.1 | 105 | 0 | 109% |
| 5 | polka | 69,436 | 13.95 | 31.00 | 12.38 | 14.5 | 99 | 0 | 105% |
| 6 | fastify | 68,378 | 14.12 | 26.00 | 12.26 | 14.7 | 107 | 0 | 103% |
| 7 | h3 | 67,653 | 14.29 | 29.00 | 11.87 | 14.9 | 106 | 0 | 102% |
| 8 | node-http | 66,172 | 14.63 | 30.00 | 13.00 | 15.2 | 102 | 0 | 100% |
| 9 | hono | 65,938 | 14.65 | 31.00 | 10.82 | 15.3 | 104 | 0 | 100% |
| 10 | restify | 51,618 | 18.87 | 40.00 | 9.30 | 19.5 | 114 | 0 | 78% |
| 11 | koa | 51,207 | 19.06 | 39.00 | 9.13 | 19.7 | 116 | 0 | 77% |
| 12 | hapi | 45,069 | 21.67 | 48.00 | 10.06 | 22.6 | 128 | 0 | 68% |
| 13 | tinyhttp | 37,533 | 26.15 | 55.00 | 6.34 | 38.3 | 183 | 0 | 57% |
| 14 | express | 15,999 | 61.96 | 82.00 | 2.85 | 71.9 | 166 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 162,877 | 5.60 | 8.00 | 23.45 | 6.0 | 60 | 0 | 244% |
| 2 | hyper-express | 144,253 | 6.32 | 11.00 | 18.43 | 7.1 | 79 | 0 | 216% |
| 3 | **kidlat** | 139,795 | 6.67 | 10.00 | 25.46 | 6.8 | 64 | 0 | 209% |
| 4 | 0http | 71,026 | 13.59 | 24.00 | 12.26 | 14.3 | 109 | 0 | 106% |
| 5 | fastify | 67,719 | 14.25 | 28.00 | 11.75 | 14.8 | 113 | 0 | 101% |
| 6 | polka | 67,261 | 14.35 | 27.00 | 11.61 | 14.9 | 105 | 0 | 101% |
| 7 | node-http | 66,859 | 14.45 | 29.00 | 12.69 | 15.0 | 107 | 0 | 100% |
| 8 | hono | 64,814 | 14.93 | 30.00 | 10.26 | 15.5 | 109 | 0 | 97% |
| 9 | h3 | 64,459 | 15.00 | 29.00 | 10.94 | 15.6 | 111 | 0 | 96% |
| 10 | restify | 51,767 | 18.83 | 38.00 | 9.03 | 19.4 | 124 | 0 | 77% |
| 11 | koa | 50,167 | 19.42 | 41.00 | 8.66 | 20.0 | 125 | 0 | 75% |
| 12 | hapi | 45,250 | 21.57 | 44.00 | 9.84 | 22.4 | 138 | 0 | 68% |
| 13 | tinyhttp | 37,179 | 26.39 | 54.00 | 6.06 | 38.6 | 183 | 0 | 56% |
| 14 | express | 16,156 | 61.33 | 83.00 | 2.79 | 70.9 | 166 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 153,994 | 6.17 | 10.00 | 76.66 | 6.4 | 68 | 0 | 452% |
| 2 | uws | 132,142 | 7.21 | 13.00 | 60.74 | 7.8 | 68 | 0 | 388% |
| 3 | hyper-express | 74,922 | 12.93 | 21.00 | 33.23 | 13.9 | 100 | 0 | 220% |
| 4 | 0http | 36,796 | 26.68 | 62.00 | 17.97 | 28.1 | 106 | 0 | 108% |
| 5 | node-http | 34,088 | 28.84 | 60.00 | 17.26 | 29.8 | 116 | 0 | 100% |
| 6 | fastify | 32,754 | 30.02 | 63.00 | 16.02 | 31.0 | 112 | 0 | 96% |
| 7 | h3 | 31,088 | 31.67 | 65.00 | 15.09 | 32.6 | 115 | 0 | 91% |
| 8 | hono | 29,399 | 33.49 | 70.00 | 13.93 | 34.5 | 112 | 0 | 86% |
| 9 | polka | 28,472 | 34.61 | 70.00 | 13.90 | 35.8 | 106 | 0 | 84% |
| 10 | restify | 23,312 | 42.38 | 77.00 | 11.43 | 43.5 | 114 | 0 | 68% |
| 11 | tinyhttp | 20,372 | 48.58 | 84.00 | 11.37 | 65.2 | 187 | 0 | 60% |
| 12 | koa | 20,178 | 49.04 | 84.00 | 9.85 | 50.4 | 113 | 0 | 59% |
| 13 | hapi | 15,129 | 65.56 | 97.00 | 7.75 | 66.8 | 139 | 0 | 44% |
| 14 | express | 8,704 | 114.23 | 148.00 | 4.25 | 129.3 | 167 | 0 | 26% |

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
