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
Run on 12/06/2026, 07:05:31 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 157,597 | 161,827 | 132,482 | 150,056 | 274% |
| 2 | **kidlat** | 2.6.0 | 144,464 | 141,561 | 156,422 | 147,344 | 269% |
| 3 | hyper-express | 7.0.2 | 151,446 | 145,805 | 74,882 | 118,250 | 216% |
| 4 | node-http | 22.23.5 | 69,724 | 69,930 | 33,551 | 54,691 | 100% |
| 5 | fastify | 5.12.7 | 69,587 | 67,464 | 32,159 | 53,248 | 97% |
| 6 | polka | 0.5.2 | 70,966 | 67,978 | 29,490 | 52,204 | 95% |
| 7 | 0http | 5.2.0 | 63,710 | 62,755 | 34,819 | 51,827 | 95% |
| 8 | h3 | 2.0.2 | 68,249 | 64,560 | 31,037 | 51,521 | 94% |
| 9 | hono | 4.13.13 | 68,538 | 66,579 | 29,944 | 51,506 | 94% |
| 10 | restify | 12.0.0 | 52,369 | 51,500 | 23,114 | 39,651 | 72% |
| 11 | koa | 3.2.1 | 50,510 | 51,302 | 20,576 | 37,638 | 69% |
| 12 | hapi | 21.4.10 | 47,103 | 45,853 | 15,166 | 31,996 | 59% |
| 13 | tinyhttp | 3.0.11 | 38,060 | 37,254 | 20,481 | 30,737 | 56% |
| 14 | express | 5.3.0 | 16,566 | 16,046 | 8,767 | 13,258 | 24% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 157,597 | 6.07 | 9.00 | 23.60 | 6.1 | 58 | 0 | 226% |
| 2 | hyper-express | 151,446 | 6.14 | 10.00 | 20.22 | 6.7 | 71 | 0 | 217% |
| 3 | **kidlat** | 144,464 | 6.32 | 10.00 | 27.14 | 6.7 | 63 | 0 | 207% |
| 4 | polka | 70,966 | 13.60 | 26.00 | 12.66 | 14.2 | 98 | 0 | 102% |
| 5 | node-http | 69,724 | 13.84 | 24.00 | 13.70 | 14.4 | 105 | 0 | 100% |
| 6 | fastify | 69,587 | 13.92 | 27.00 | 12.48 | 14.4 | 107 | 0 | 100% |
| 7 | hono | 68,538 | 14.08 | 27.00 | 11.24 | 14.7 | 110 | 0 | 98% |
| 8 | h3 | 68,249 | 14.15 | 27.00 | 11.98 | 14.7 | 108 | 0 | 98% |
| 9 | 0http | 63,710 | 15.19 | 32.00 | 11.36 | 20.0 | 145 | 0 | 91% |
| 10 | restify | 52,369 | 18.57 | 39.00 | 9.44 | 19.2 | 114 | 0 | 75% |
| 11 | koa | 50,510 | 19.33 | 43.00 | 9.01 | 19.9 | 117 | 0 | 72% |
| 12 | hapi | 47,103 | 20.77 | 43.00 | 10.51 | 21.5 | 125 | 0 | 68% |
| 13 | tinyhttp | 38,060 | 25.78 | 54.00 | 6.42 | 38.1 | 182 | 0 | 55% |
| 14 | express | 16,566 | 59.82 | 83.00 | 2.95 | 70.0 | 170 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 161,827 | 5.68 | 10.00 | 23.30 | 6.0 | 59 | 0 | 231% |
| 2 | hyper-express | 145,805 | 6.20 | 11.00 | 18.63 | 7.0 | 78 | 0 | 209% |
| 3 | **kidlat** | 141,561 | 6.39 | 10.00 | 25.78 | 6.8 | 64 | 0 | 202% |
| 4 | node-http | 69,930 | 13.82 | 25.00 | 13.27 | 14.3 | 110 | 0 | 100% |
| 5 | polka | 67,978 | 14.20 | 26.00 | 11.73 | 14.8 | 104 | 0 | 97% |
| 6 | fastify | 67,464 | 14.33 | 30.00 | 11.71 | 14.9 | 113 | 0 | 96% |
| 7 | hono | 66,579 | 14.50 | 28.00 | 10.54 | 15.1 | 115 | 0 | 95% |
| 8 | h3 | 64,560 | 15.00 | 30.00 | 10.96 | 15.5 | 112 | 0 | 92% |
| 9 | 0http | 62,755 | 15.43 | 33.00 | 10.83 | 20.2 | 154 | 0 | 90% |
| 10 | restify | 51,500 | 18.94 | 39.00 | 8.99 | 19.5 | 125 | 0 | 74% |
| 11 | koa | 51,302 | 19.01 | 37.00 | 8.85 | 19.6 | 126 | 0 | 73% |
| 12 | hapi | 45,853 | 21.28 | 42.00 | 9.97 | 22.1 | 152 | 0 | 66% |
| 13 | tinyhttp | 37,254 | 26.34 | 54.00 | 6.08 | 38.8 | 182 | 0 | 53% |
| 14 | express | 16,046 | 61.78 | 84.00 | 2.77 | 71.7 | 173 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 156,422 | 6.07 | 9.00 | 77.87 | 6.3 | 68 | 0 | 466% |
| 2 | uws | 132,482 | 7.19 | 13.00 | 60.90 | 7.7 | 68 | 0 | 395% |
| 3 | hyper-express | 74,882 | 12.85 | 21.00 | 33.21 | 13.7 | 100 | 0 | 223% |
| 4 | 0http | 34,819 | 28.22 | 63.00 | 17.00 | 36.8 | 166 | 0 | 104% |
| 5 | node-http | 33,551 | 29.29 | 61.00 | 16.99 | 30.2 | 116 | 0 | 100% |
| 6 | fastify | 32,159 | 30.59 | 64.00 | 15.73 | 31.5 | 112 | 0 | 96% |
| 7 | h3 | 31,037 | 31.73 | 66.00 | 15.07 | 32.7 | 113 | 0 | 93% |
| 8 | hono | 29,944 | 32.89 | 68.00 | 14.19 | 33.9 | 104 | 0 | 89% |
| 9 | polka | 29,490 | 33.40 | 68.00 | 14.40 | 34.6 | 106 | 0 | 88% |
| 10 | restify | 23,114 | 42.76 | 78.00 | 11.33 | 43.9 | 113 | 0 | 69% |
| 11 | koa | 20,576 | 48.06 | 83.00 | 10.05 | 49.4 | 126 | 0 | 61% |
| 12 | tinyhttp | 20,481 | 48.31 | 84.00 | 11.43 | 64.4 | 186 | 0 | 61% |
| 13 | hapi | 15,166 | 65.37 | 99.00 | 7.77 | 66.6 | 160 | 0 | 45% |
| 14 | express | 8,767 | 113.40 | 147.00 | 4.28 | 127.5 | 174 | 0 | 26% |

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
