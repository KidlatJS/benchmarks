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
Run on 12/03/2026, 19:11:06 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 194,915 | 197,645 | 167,683 | 186,240 | 277% |
| 2 | **kidlat** | 2.6.0 | 163,398 | 163,056 | 172,019 | 166,107 | 247% |
| 3 | hyper-express | 7.0.2 | 176,707 | 171,050 | 93,520 | 141,393 | 210% |
| 4 | node-http | 22.23.5 | 78,925 | 80,750 | 47,895 | 67,331 | 100% |
| 5 | fastify | 5.12.7 | 77,224 | 79,819 | 47,420 | 66,365 | 99% |
| 6 | h3 | 2.0.2 | 75,227 | 73,907 | 44,934 | 62,981 | 94% |
| 7 | polka | 0.5.2 | 77,838 | 74,587 | 41,617 | 62,284 | 93% |
| 8 | hono | 4.13.13 | 73,544 | 73,461 | 43,749 | 61,829 | 92% |
| 9 | 0http | 5.2.0 | 64,520 | 63,151 | 39,181 | 54,248 | 81% |
| 10 | restify | 12.0.0 | 65,354 | 63,761 | 35,121 | 52,699 | 78% |
| 11 | koa | 3.2.1 | 59,749 | 60,092 | 33,361 | 49,294 | 73% |
| 12 | hapi | 21.4.10 | 56,598 | 54,413 | 28,886 | 44,641 | 66% |
| 13 | tinyhttp | 3.0.11 | 45,431 | 44,722 | 29,703 | 39,225 | 58% |
| 14 | express | 5.3.0 | 20,731 | 20,661 | 14,852 | 18,529 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 194,915 | 4.63 | 7.00 | 29.18 | 5.0 | 58 | 0 | 247% |
| 2 | hyper-express | 176,707 | 5.17 | 8.00 | 23.59 | 5.8 | 79 | 0 | 224% |
| 3 | **kidlat** | 163,398 | 5.64 | 9.00 | 30.70 | 5.7 | 63 | 0 | 207% |
| 4 | node-http | 78,925 | 12.17 | 23.00 | 15.51 | 12.8 | 106 | 0 | 100% |
| 5 | polka | 77,838 | 12.34 | 24.00 | 13.88 | 12.9 | 100 | 0 | 99% |
| 6 | fastify | 77,224 | 12.45 | 25.00 | 13.85 | 13.0 | 107 | 0 | 98% |
| 7 | h3 | 75,227 | 12.81 | 26.00 | 13.20 | 13.4 | 103 | 0 | 95% |
| 8 | hono | 73,544 | 13.10 | 26.00 | 12.06 | 13.7 | 106 | 0 | 93% |
| 9 | restify | 65,354 | 14.81 | 30.00 | 11.78 | 15.4 | 114 | 0 | 83% |
| 10 | 0http | 64,520 | 15.00 | 32.00 | 11.51 | 20.2 | 151 | 0 | 82% |
| 11 | koa | 59,749 | 16.24 | 33.00 | 10.65 | 16.9 | 120 | 0 | 76% |
| 12 | hapi | 56,598 | 17.17 | 35.00 | 12.63 | 18.0 | 117 | 0 | 72% |
| 13 | tinyhttp | 45,431 | 21.52 | 45.00 | 7.67 | 34.0 | 191 | 0 | 58% |
| 14 | express | 20,731 | 47.72 | 74.00 | 3.70 | 57.9 | 184 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 197,645 | 4.53 | 6.00 | 28.46 | 4.9 | 59 | 0 | 245% |
| 2 | hyper-express | 171,050 | 5.24 | 9.00 | 21.86 | 6.0 | 79 | 0 | 212% |
| 3 | **kidlat** | 163,056 | 5.69 | 9.00 | 29.70 | 5.7 | 63 | 0 | 202% |
| 4 | node-http | 80,750 | 11.90 | 21.00 | 15.32 | 12.4 | 111 | 0 | 100% |
| 5 | fastify | 79,819 | 12.03 | 23.00 | 13.85 | 12.6 | 111 | 0 | 99% |
| 6 | polka | 74,587 | 12.91 | 24.00 | 12.88 | 13.5 | 106 | 0 | 92% |
| 7 | h3 | 73,907 | 13.03 | 25.00 | 12.55 | 13.6 | 108 | 0 | 92% |
| 8 | hono | 73,461 | 13.11 | 25.00 | 11.63 | 13.7 | 110 | 0 | 91% |
| 9 | restify | 63,761 | 15.19 | 30.00 | 11.13 | 15.8 | 124 | 0 | 79% |
| 10 | 0http | 63,151 | 15.33 | 33.00 | 10.90 | 20.7 | 153 | 0 | 78% |
| 11 | koa | 60,092 | 16.13 | 33.00 | 10.37 | 16.8 | 129 | 0 | 74% |
| 12 | hapi | 54,413 | 17.87 | 36.00 | 11.83 | 18.9 | 132 | 0 | 67% |
| 13 | tinyhttp | 44,722 | 21.87 | 45.00 | 7.29 | 35.0 | 191 | 0 | 55% |
| 14 | express | 20,661 | 47.88 | 63.00 | 3.57 | 57.7 | 183 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 172,019 | 5.32 | 9.00 | 85.64 | 5.7 | 68 | 0 | 359% |
| 2 | uws | 167,683 | 5.36 | 9.00 | 77.08 | 6.2 | 67 | 0 | 350% |
| 3 | hyper-express | 93,520 | 10.16 | 14.00 | 41.47 | 11.3 | 101 | 0 | 195% |
| 4 | node-http | 47,895 | 20.37 | 45.00 | 24.25 | 21.4 | 109 | 0 | 100% |
| 5 | fastify | 47,420 | 20.59 | 46.00 | 23.20 | 21.6 | 112 | 0 | 99% |
| 6 | h3 | 44,934 | 21.76 | 50.00 | 21.81 | 22.8 | 110 | 0 | 94% |
| 7 | hono | 43,749 | 22.36 | 50.00 | 20.74 | 23.4 | 105 | 0 | 91% |
| 8 | polka | 41,617 | 23.53 | 53.00 | 20.32 | 25.0 | 110 | 0 | 87% |
| 9 | 0http | 39,181 | 25.02 | 53.00 | 19.13 | 34.7 | 180 | 0 | 82% |
| 10 | restify | 35,121 | 27.97 | 65.00 | 17.22 | 29.1 | 119 | 0 | 73% |
| 11 | koa | 33,361 | 29.47 | 66.00 | 16.29 | 31.0 | 113 | 0 | 70% |
| 12 | tinyhttp | 29,703 | 33.17 | 71.00 | 16.57 | 50.1 | 196 | 0 | 62% |
| 13 | hapi | 28,886 | 34.10 | 72.00 | 14.79 | 35.4 | 136 | 0 | 60% |
| 14 | express | 14,852 | 66.78 | 93.00 | 7.25 | 81.0 | 187 | 0 | 31% |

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
