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
Run on 11/29/2026, 02:45:40 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 123,533 | 122,317 | 145,158 | 129,928 | 224% |
| 2 | uws | 20.71.0 | 135,603 | 132,475 | 120,086 | 129,211 | 223% |
| 3 | hyper-express | 7.0.2 | 152,368 | 138,266 | 68,327 | 112,911 | 195% |
| 4 | node-http | 22.23.5 | 72,598 | 71,414 | 37,646 | 58,007 | 100% |
| 5 | polka | 0.5.2 | 76,394 | 72,651 | 33,029 | 56,806 | 98% |
| 6 | fastify | 5.12.7 | 71,129 | 70,992 | 35,621 | 56,448 | 97% |
| 7 | h3 | 2.0.2 | 72,062 | 68,664 | 35,498 | 56,003 | 97% |
| 8 | hono | 4.13.13 | 71,376 | 70,611 | 33,198 | 55,103 | 95% |
| 9 | 0http | 5.2.0 | 64,716 | 63,602 | 35,664 | 52,752 | 91% |
| 10 | restify | 12.0.0 | 51,454 | 51,167 | 25,196 | 40,481 | 70% |
| 11 | koa | 3.2.1 | 51,650 | 50,761 | 23,642 | 39,576 | 68% |
| 12 | hapi | 21.4.10 | 45,565 | 44,744 | 19,893 | 34,358 | 59% |
| 13 | tinyhttp | 3.0.11 | 37,163 | 36,683 | 22,133 | 31,132 | 54% |
| 14 | express | 5.3.0 | 15,380 | 15,377 | 10,103 | 13,369 | 23% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 152,368 | 6.07 | 9.00 | 20.34 | 6.8 | 70 | 0 | 210% |
| 2 | uws | 135,603 | 6.90 | 10.00 | 20.31 | 6.2 | 58 | 0 | 187% |
| 3 | **kidlat** | 123,533 | 7.58 | 11.00 | 23.21 | 6.5 | 64 | 0 | 170% |
| 4 | polka | 76,394 | 12.60 | 21.00 | 13.62 | 13.2 | 102 | 0 | 105% |
| 5 | node-http | 72,598 | 13.28 | 22.00 | 14.26 | 13.9 | 103 | 0 | 100% |
| 6 | h3 | 72,062 | 13.38 | 23.00 | 12.65 | 14.0 | 107 | 0 | 99% |
| 7 | hono | 71,376 | 13.51 | 25.00 | 11.71 | 14.1 | 104 | 0 | 98% |
| 8 | fastify | 71,129 | 13.56 | 24.00 | 12.75 | 14.2 | 104 | 0 | 98% |
| 9 | 0http | 64,716 | 14.96 | 31.00 | 11.54 | 21.7 | 145 | 0 | 89% |
| 10 | koa | 51,650 | 18.86 | 37.00 | 9.21 | 19.6 | 115 | 0 | 71% |
| 11 | restify | 51,454 | 18.94 | 37.00 | 9.27 | 19.6 | 117 | 0 | 71% |
| 12 | hapi | 45,565 | 21.45 | 40.00 | 10.17 | 22.4 | 122 | 0 | 63% |
| 13 | tinyhttp | 37,163 | 26.42 | 50.00 | 6.27 | 43.2 | 177 | 0 | 51% |
| 14 | express | 15,380 | 64.48 | 85.00 | 2.74 | 76.7 | 174 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 138,266 | 6.72 | 10.00 | 17.67 | 7.5 | 78 | 0 | 194% |
| 2 | uws | 132,475 | 7.13 | 11.00 | 19.08 | 6.3 | 59 | 0 | 186% |
| 3 | **kidlat** | 122,317 | 7.67 | 12.00 | 22.28 | 6.6 | 64 | 0 | 171% |
| 4 | polka | 72,651 | 13.26 | 22.00 | 12.54 | 13.8 | 107 | 0 | 102% |
| 5 | node-http | 71,414 | 13.50 | 24.00 | 13.55 | 14.1 | 108 | 0 | 100% |
| 6 | fastify | 70,992 | 13.59 | 23.00 | 12.32 | 14.2 | 109 | 0 | 99% |
| 7 | hono | 70,611 | 13.66 | 25.00 | 11.18 | 14.2 | 109 | 0 | 99% |
| 8 | h3 | 68,664 | 14.07 | 25.00 | 11.66 | 14.6 | 111 | 0 | 96% |
| 9 | 0http | 63,602 | 15.23 | 32.00 | 10.98 | 21.9 | 145 | 0 | 89% |
| 10 | restify | 51,167 | 19.04 | 36.00 | 8.93 | 19.7 | 128 | 0 | 72% |
| 11 | koa | 50,761 | 19.20 | 37.00 | 8.76 | 19.9 | 124 | 0 | 71% |
| 12 | hapi | 44,744 | 21.85 | 40.00 | 9.73 | 22.8 | 138 | 0 | 63% |
| 13 | tinyhttp | 36,683 | 26.77 | 50.00 | 5.98 | 43.7 | 177 | 0 | 51% |
| 14 | express | 15,377 | 64.49 | 84.00 | 2.65 | 76.1 | 174 | 0 | 22% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 145,158 | 6.40 | 10.00 | 72.25 | 6.6 | 68 | 0 | 386% |
| 2 | uws | 120,086 | 7.83 | 12.00 | 55.20 | 8.8 | 67 | 0 | 319% |
| 3 | hyper-express | 68,327 | 14.13 | 20.00 | 30.30 | 15.5 | 100 | 0 | 181% |
| 4 | node-http | 37,646 | 26.06 | 55.00 | 19.06 | 27.2 | 115 | 0 | 100% |
| 5 | 0http | 35,664 | 27.54 | 58.00 | 17.41 | 39.4 | 169 | 0 | 95% |
| 6 | fastify | 35,621 | 27.57 | 61.00 | 17.43 | 28.8 | 111 | 0 | 95% |
| 7 | h3 | 35,498 | 27.67 | 59.00 | 17.23 | 28.9 | 116 | 0 | 94% |
| 8 | hono | 33,198 | 29.62 | 63.00 | 15.73 | 30.9 | 106 | 0 | 88% |
| 9 | polka | 33,029 | 29.77 | 62.00 | 16.13 | 31.4 | 109 | 0 | 88% |
| 10 | restify | 25,196 | 39.17 | 75.00 | 12.35 | 40.8 | 114 | 0 | 67% |
| 11 | koa | 23,642 | 41.78 | 78.00 | 11.54 | 43.4 | 137 | 0 | 63% |
| 12 | tinyhttp | 22,133 | 44.66 | 86.00 | 12.35 | 66.9 | 186 | 0 | 59% |
| 13 | hapi | 19,893 | 49.74 | 75.00 | 10.19 | 51.3 | 139 | 0 | 53% |
| 14 | express | 10,103 | 98.36 | 131.00 | 4.93 | 115.9 | 177 | 0 | 27% |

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
