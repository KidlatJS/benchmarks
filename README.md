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
Run on 12/17/2026, 05:37:07 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 183,552 | 184,422 | 161,091 | 176,014 | 265% |
| 2 | **kidlat** | 2.6.0 | 161,194 | 165,786 | 175,498 | 167,387 | 252% |
| 3 | hyper-express | 7.0.2 | 187,350 | 176,045 | 99,486 | 148,598 | 224% |
| 4 | node-http | 22.23.5 | 78,283 | 79,422 | 47,199 | 66,453 | 100% |
| 5 | fastify | 5.12.7 | 80,237 | 79,275 | 45,590 | 66,190 | 100% |
| 6 | h3 | 2.0.2 | 76,856 | 76,010 | 45,302 | 64,203 | 97% |
| 7 | polka | 0.5.2 | 78,069 | 76,003 | 42,928 | 63,389 | 95% |
| 8 | hono | 4.13.13 | 69,039 | 69,324 | 40,501 | 57,874 | 87% |
| 9 | 0http | 5.2.0 | 69,839 | 66,516 | 39,979 | 57,054 | 86% |
| 10 | restify | 12.0.0 | 60,299 | 57,993 | 33,073 | 48,721 | 73% |
| 11 | koa | 3.2.1 | 57,980 | 58,745 | 32,487 | 48,009 | 72% |
| 12 | hapi | 21.4.10 | 58,042 | 55,774 | 29,098 | 45,501 | 68% |
| 13 | tinyhttp | 3.0.11 | 46,735 | 46,909 | 29,246 | 40,024 | 60% |
| 14 | express | 5.3.0 | 21,211 | 21,297 | 15,090 | 18,961 | 29% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 187,350 | 5.04 | 7.00 | 25.01 | 5.5 | 79 | 0 | 239% |
| 2 | uws | 183,552 | 5.16 | 8.00 | 27.48 | 5.3 | 58 | 0 | 234% |
| 3 | **kidlat** | 161,194 | 5.74 | 8.00 | 30.28 | 5.8 | 63 | 0 | 206% |
| 4 | fastify | 80,237 | 11.95 | 25.00 | 14.39 | 12.5 | 107 | 0 | 102% |
| 5 | node-http | 78,283 | 12.27 | 25.00 | 15.38 | 12.8 | 103 | 0 | 100% |
| 6 | polka | 78,069 | 12.34 | 24.00 | 13.92 | 12.9 | 101 | 0 | 100% |
| 7 | h3 | 76,856 | 12.53 | 26.00 | 13.49 | 13.1 | 109 | 0 | 98% |
| 8 | 0http | 69,839 | 13.82 | 29.00 | 12.45 | 18.6 | 152 | 0 | 89% |
| 9 | hono | 69,039 | 13.99 | 28.00 | 11.33 | 14.6 | 104 | 0 | 88% |
| 10 | restify | 60,299 | 16.08 | 32.00 | 10.87 | 16.7 | 114 | 0 | 77% |
| 11 | hapi | 58,042 | 16.73 | 33.00 | 12.95 | 17.6 | 128 | 0 | 74% |
| 12 | koa | 57,980 | 16.75 | 34.00 | 10.34 | 17.4 | 116 | 0 | 74% |
| 13 | tinyhttp | 46,735 | 20.90 | 44.00 | 7.89 | 32.9 | 197 | 0 | 60% |
| 14 | express | 21,211 | 46.62 | 83.00 | 3.78 | 56.2 | 188 | 0 | 27% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 184,422 | 5.08 | 7.00 | 26.56 | 5.3 | 60 | 0 | 232% |
| 2 | hyper-express | 176,045 | 5.16 | 8.00 | 22.50 | 5.8 | 78 | 0 | 222% |
| 3 | **kidlat** | 165,786 | 5.48 | 8.00 | 30.20 | 5.7 | 64 | 0 | 209% |
| 4 | node-http | 79,422 | 12.09 | 25.00 | 15.07 | 12.6 | 108 | 0 | 100% |
| 5 | fastify | 79,275 | 12.13 | 24.00 | 13.76 | 12.7 | 112 | 0 | 100% |
| 6 | h3 | 76,010 | 12.66 | 25.00 | 12.90 | 13.2 | 113 | 0 | 96% |
| 7 | polka | 76,003 | 12.67 | 25.00 | 13.12 | 13.2 | 108 | 0 | 96% |
| 8 | hono | 69,324 | 13.92 | 27.00 | 10.97 | 14.5 | 109 | 0 | 87% |
| 9 | 0http | 66,516 | 14.53 | 30.00 | 11.48 | 19.6 | 153 | 0 | 84% |
| 10 | koa | 58,745 | 16.53 | 33.00 | 10.14 | 17.2 | 125 | 0 | 74% |
| 11 | restify | 57,993 | 16.75 | 32.00 | 10.12 | 17.4 | 125 | 0 | 73% |
| 12 | hapi | 55,774 | 17.43 | 35.00 | 12.13 | 18.3 | 128 | 0 | 70% |
| 13 | tinyhttp | 46,909 | 20.82 | 41.00 | 7.65 | 33.2 | 197 | 0 | 59% |
| 14 | express | 21,297 | 46.43 | 84.00 | 3.68 | 55.3 | 187 | 0 | 27% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 175,498 | 5.18 | 8.00 | 87.37 | 5.6 | 69 | 0 | 372% |
| 2 | uws | 161,091 | 5.68 | 9.00 | 74.05 | 6.4 | 67 | 0 | 341% |
| 3 | hyper-express | 99,486 | 9.61 | 13.00 | 44.11 | 10.4 | 101 | 0 | 211% |
| 4 | node-http | 47,199 | 20.68 | 48.00 | 23.90 | 21.6 | 113 | 0 | 100% |
| 5 | fastify | 45,590 | 21.43 | 49.00 | 22.30 | 22.4 | 110 | 0 | 97% |
| 6 | h3 | 45,302 | 21.57 | 50.00 | 21.99 | 22.5 | 109 | 0 | 96% |
| 7 | polka | 42,928 | 22.79 | 52.00 | 20.96 | 24.0 | 106 | 0 | 91% |
| 8 | hono | 40,501 | 24.18 | 54.00 | 19.20 | 25.4 | 108 | 0 | 86% |
| 9 | 0http | 39,979 | 24.52 | 52.00 | 19.52 | 33.8 | 176 | 0 | 85% |
| 10 | restify | 33,073 | 29.72 | 67.00 | 16.21 | 31.1 | 118 | 0 | 70% |
| 11 | koa | 32,487 | 30.28 | 69.00 | 15.86 | 31.6 | 113 | 0 | 69% |
| 12 | tinyhttp | 29,246 | 33.69 | 72.00 | 16.32 | 50.5 | 201 | 0 | 62% |
| 13 | hapi | 29,098 | 33.85 | 69.00 | 14.90 | 35.0 | 136 | 0 | 62% |
| 14 | express | 15,090 | 65.71 | 89.00 | 7.37 | 79.0 | 188 | 0 | 32% |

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
