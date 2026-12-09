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
Run on 12/09/2026, 13:26:36 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 152,058 | 158,448 | 133,162 | 147,488 | 276% |
| 2 | **kidlat** | 2.6.0 | 145,075 | 142,893 | 150,755 | 146,204 | 274% |
| 3 | hyper-express | 7.0.2 | 146,452 | 142,611 | 74,740 | 116,002 | 217% |
| 4 | node-http | 22.23.5 | 67,423 | 66,841 | 33,853 | 53,434 | 100% |
| 5 | fastify | 5.12.7 | 68,810 | 66,994 | 31,459 | 52,539 | 98% |
| 6 | h3 | 2.0.2 | 67,452 | 65,295 | 29,536 | 50,669 | 95% |
| 7 | 0http | 5.2.0 | 62,299 | 62,190 | 33,557 | 50,660 | 95% |
| 8 | polka | 0.5.2 | 69,268 | 65,934 | 27,961 | 50,357 | 94% |
| 9 | hono | 4.13.13 | 60,714 | 59,548 | 25,969 | 45,450 | 85% |
| 10 | restify | 12.0.0 | 52,135 | 50,097 | 22,650 | 38,964 | 73% |
| 11 | koa | 3.2.1 | 48,670 | 47,835 | 18,571 | 35,098 | 66% |
| 12 | hapi | 21.4.10 | 45,085 | 44,405 | 14,777 | 30,928 | 58% |
| 13 | tinyhttp | 3.0.11 | 36,974 | 36,887 | 19,623 | 29,912 | 56% |
| 14 | express | 5.3.0 | 16,122 | 16,257 | 9,065 | 13,344 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 152,058 | 6.17 | 10.00 | 22.77 | 6.3 | 58 | 0 | 226% |
| 2 | hyper-express | 146,452 | 6.26 | 11.00 | 19.55 | 7.0 | 71 | 0 | 217% |
| 3 | **kidlat** | 145,075 | 6.28 | 8.00 | 27.26 | 6.7 | 64 | 0 | 215% |
| 4 | polka | 69,268 | 13.98 | 28.00 | 12.35 | 14.5 | 103 | 0 | 103% |
| 5 | fastify | 68,810 | 14.06 | 26.00 | 12.34 | 14.6 | 105 | 0 | 102% |
| 6 | h3 | 67,452 | 14.39 | 29.00 | 11.84 | 14.9 | 104 | 0 | 100% |
| 7 | node-http | 67,423 | 14.32 | 26.00 | 13.25 | 14.9 | 105 | 0 | 100% |
| 8 | 0http | 62,299 | 15.54 | 34.00 | 11.11 | 20.9 | 146 | 0 | 92% |
| 9 | hono | 60,714 | 15.97 | 33.00 | 9.96 | 16.6 | 108 | 0 | 90% |
| 10 | restify | 52,135 | 18.67 | 39.00 | 9.40 | 19.3 | 114 | 0 | 77% |
| 11 | koa | 48,670 | 20.05 | 41.00 | 8.68 | 20.7 | 117 | 0 | 72% |
| 12 | hapi | 45,085 | 21.70 | 50.00 | 10.06 | 22.5 | 125 | 0 | 67% |
| 13 | tinyhttp | 36,974 | 26.54 | 56.00 | 6.24 | 38.7 | 181 | 0 | 55% |
| 14 | express | 16,122 | 61.47 | 83.00 | 2.88 | 71.4 | 174 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 158,448 | 5.85 | 9.00 | 22.82 | 6.1 | 59 | 0 | 237% |
| 2 | **kidlat** | 142,893 | 6.33 | 9.00 | 26.03 | 6.7 | 64 | 0 | 214% |
| 3 | hyper-express | 142,611 | 6.43 | 10.00 | 18.23 | 7.2 | 79 | 0 | 213% |
| 4 | fastify | 66,994 | 14.45 | 29.00 | 11.63 | 15.0 | 111 | 0 | 100% |
| 5 | node-http | 66,841 | 14.44 | 29.00 | 12.69 | 15.0 | 110 | 0 | 100% |
| 6 | polka | 65,934 | 14.65 | 28.00 | 11.38 | 15.2 | 108 | 0 | 99% |
| 7 | h3 | 65,295 | 14.80 | 28.00 | 11.08 | 15.4 | 110 | 0 | 98% |
| 8 | 0http | 62,190 | 15.57 | 36.00 | 10.74 | 20.6 | 153 | 0 | 93% |
| 9 | hono | 59,548 | 16.29 | 35.00 | 9.43 | 16.9 | 113 | 0 | 89% |
| 10 | restify | 50,097 | 19.47 | 46.00 | 8.74 | 20.1 | 125 | 0 | 75% |
| 11 | koa | 47,835 | 20.41 | 40.00 | 8.26 | 21.1 | 127 | 0 | 72% |
| 12 | hapi | 44,405 | 22.00 | 44.00 | 9.65 | 22.8 | 147 | 0 | 66% |
| 13 | tinyhttp | 36,887 | 26.60 | 54.00 | 6.02 | 38.7 | 180 | 0 | 55% |
| 14 | express | 16,257 | 60.98 | 83.00 | 2.81 | 70.2 | 174 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 150,755 | 6.18 | 10.00 | 75.05 | 6.5 | 69 | 0 | 445% |
| 2 | uws | 133,162 | 7.14 | 12.00 | 61.22 | 7.7 | 67 | 0 | 393% |
| 3 | hyper-express | 74,740 | 12.92 | 21.00 | 33.14 | 13.7 | 98 | 0 | 221% |
| 4 | node-http | 33,853 | 29.02 | 60.00 | 17.14 | 30.0 | 110 | 0 | 100% |
| 5 | 0http | 33,557 | 29.29 | 65.00 | 16.39 | 38.8 | 169 | 0 | 99% |
| 6 | fastify | 31,459 | 31.28 | 66.00 | 15.39 | 32.3 | 118 | 0 | 93% |
| 7 | h3 | 29,536 | 33.35 | 72.00 | 14.34 | 34.3 | 111 | 0 | 87% |
| 8 | polka | 27,961 | 35.25 | 71.00 | 13.65 | 36.5 | 107 | 0 | 83% |
| 9 | hono | 25,969 | 37.99 | 77.00 | 12.31 | 39.2 | 106 | 0 | 77% |
| 10 | restify | 22,650 | 43.63 | 78.00 | 11.10 | 44.8 | 121 | 0 | 67% |
| 11 | tinyhttp | 19,623 | 50.45 | 84.00 | 10.95 | 67.3 | 184 | 0 | 58% |
| 12 | koa | 18,571 | 53.32 | 86.00 | 9.07 | 54.9 | 115 | 0 | 55% |
| 13 | hapi | 14,777 | 67.13 | 100.00 | 7.57 | 68.5 | 147 | 0 | 44% |
| 14 | express | 9,065 | 109.65 | 144.00 | 4.43 | 124.1 | 174 | 0 | 27% |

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
