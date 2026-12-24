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
Run on 12/24/2026, 09:17:23 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 203,018 | 209,149 | 190,490 | 200,734 | 210% |
| 2 | **kidlat** | 2.6.0 | 178,861 | 175,286 | 205,610 | 186,110 | 195% |
| 3 | hyper-express | 7.0.2 | 244,243 | 232,480 | 110,398 | 184,384 | 193% |
| 4 | node-http | 22.24.0 | 116,485 | 116,728 | 63,834 | 95,389 | 100% |
| 5 | fastify | 5.12.7 | 117,542 | 116,251 | 62,326 | 94,788 | 99% |
| 6 | h3 | 2.0.2 | 116,187 | 109,866 | 61,625 | 92,312 | 97% |
| 7 | hono | 4.13.13 | 118,016 | 113,003 | 57,706 | 91,640 | 96% |
| 8 | polka | 0.5.2 | 119,501 | 113,077 | 55,546 | 90,879 | 95% |
| 9 | 0http | 5.2.0 | 104,370 | 100,214 | 54,311 | 82,819 | 87% |
| 10 | restify | 12.0.0 | 84,608 | 83,797 | 43,528 | 67,578 | 71% |
| 11 | koa | 3.2.1 | 81,926 | 81,862 | 40,604 | 64,818 | 68% |
| 12 | hapi | 21.4.10 | 76,451 | 74,449 | 33,130 | 57,344 | 60% |
| 13 | tinyhttp | 3.0.11 | 60,559 | 59,312 | 37,902 | 51,443 | 54% |
| 14 | express | 5.3.0 | 22,273 | 22,045 | 15,186 | 19,536 | 20% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 244,243 | 3.62 | 6.00 | 32.61 | 4.3 | 79 | 0 | 210% |
| 2 | uws | 203,018 | 4.29 | 7.00 | 30.40 | 4.5 | 57 | 0 | 174% |
| 3 | **kidlat** | 178,861 | 5.10 | 8.00 | 33.61 | 5.2 | 63 | 0 | 154% |
| 4 | polka | 119,501 | 7.90 | 11.00 | 21.31 | 8.4 | 99 | 0 | 103% |
| 5 | hono | 118,016 | 7.98 | 11.00 | 19.36 | 8.5 | 102 | 0 | 101% |
| 6 | fastify | 117,542 | 7.99 | 12.00 | 21.08 | 8.6 | 107 | 0 | 101% |
| 7 | node-http | 116,485 | 8.09 | 13.00 | 22.89 | 8.6 | 102 | 0 | 100% |
| 8 | h3 | 116,187 | 8.05 | 12.00 | 20.39 | 8.7 | 104 | 0 | 100% |
| 9 | 0http | 104,370 | 9.08 | 19.00 | 18.61 | 13.3 | 140 | 0 | 90% |
| 10 | restify | 84,608 | 11.31 | 22.00 | 15.25 | 11.9 | 116 | 0 | 73% |
| 11 | koa | 81,926 | 11.63 | 23.00 | 14.61 | 12.3 | 117 | 0 | 70% |
| 12 | hapi | 76,451 | 12.64 | 24.00 | 17.06 | 13.3 | 125 | 0 | 66% |
| 13 | tinyhttp | 60,559 | 16.02 | 30.00 | 10.22 | 26.4 | 169 | 0 | 52% |
| 14 | express | 22,273 | 44.38 | 84.00 | 3.97 | 52.1 | 191 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 232,480 | 4.01 | 6.00 | 29.71 | 4.5 | 79 | 0 | 199% |
| 2 | uws | 209,149 | 4.22 | 6.00 | 30.12 | 4.4 | 59 | 0 | 179% |
| 3 | **kidlat** | 175,286 | 5.21 | 7.00 | 31.93 | 5.1 | 64 | 0 | 150% |
| 4 | node-http | 116,728 | 8.08 | 12.00 | 22.15 | 8.6 | 107 | 0 | 100% |
| 5 | fastify | 116,251 | 8.06 | 13.00 | 20.18 | 8.6 | 111 | 0 | 100% |
| 6 | polka | 113,077 | 8.32 | 14.00 | 19.52 | 8.9 | 105 | 0 | 97% |
| 7 | hono | 113,003 | 8.32 | 15.00 | 17.89 | 8.9 | 107 | 0 | 97% |
| 8 | h3 | 109,866 | 8.66 | 13.00 | 18.65 | 9.1 | 109 | 0 | 94% |
| 9 | 0http | 100,214 | 9.52 | 20.00 | 17.30 | 13.8 | 142 | 0 | 86% |
| 10 | restify | 83,797 | 11.38 | 22.00 | 14.63 | 12.0 | 127 | 0 | 72% |
| 11 | koa | 81,862 | 11.76 | 23.00 | 14.13 | 12.3 | 127 | 0 | 70% |
| 12 | hapi | 74,449 | 12.98 | 24.00 | 16.19 | 13.7 | 135 | 0 | 64% |
| 13 | tinyhttp | 59,312 | 16.35 | 31.00 | 9.67 | 26.8 | 182 | 0 | 51% |
| 14 | express | 22,045 | 44.84 | 84.00 | 3.81 | 52.5 | 190 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 205,610 | 4.36 | 7.00 | 102.35 | 4.8 | 68 | 0 | 322% |
| 2 | uws | 190,490 | 4.75 | 7.00 | 87.56 | 5.5 | 68 | 0 | 298% |
| 3 | hyper-express | 110,398 | 8.64 | 11.00 | 48.95 | 9.6 | 100 | 0 | 173% |
| 4 | node-http | 63,834 | 15.13 | 36.00 | 32.33 | 16.0 | 102 | 0 | 100% |
| 5 | fastify | 62,326 | 15.54 | 37.00 | 30.49 | 16.4 | 116 | 0 | 98% |
| 6 | h3 | 61,625 | 15.76 | 36.00 | 29.91 | 16.6 | 113 | 0 | 97% |
| 7 | hono | 57,706 | 16.78 | 40.00 | 27.35 | 17.7 | 104 | 0 | 90% |
| 8 | polka | 55,546 | 17.50 | 41.00 | 27.12 | 18.6 | 101 | 0 | 87% |
| 9 | 0http | 54,311 | 17.90 | 38.00 | 26.52 | 25.6 | 167 | 0 | 85% |
| 10 | restify | 43,528 | 22.50 | 50.00 | 21.34 | 23.5 | 113 | 0 | 68% |
| 11 | koa | 40,604 | 24.13 | 53.00 | 19.83 | 25.3 | 113 | 0 | 64% |
| 12 | tinyhttp | 37,902 | 25.88 | 57.00 | 21.15 | 39.3 | 189 | 0 | 59% |
| 13 | hapi | 33,130 | 29.69 | 64.00 | 16.97 | 30.8 | 144 | 0 | 52% |
| 14 | express | 15,186 | 65.31 | 84.00 | 7.42 | 76.8 | 191 | 0 | 24% |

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
