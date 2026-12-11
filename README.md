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
Run on 12/11/2026, 11:11:40 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 144,991 | 150,374 | 126,150 | 140,109 | 231% |
| 2 | **kidlat** | 2.6.0 | 126,844 | 125,816 | 156,464 | 135,667 | 224% |
| 3 | hyper-express | 7.0.2 | 160,874 | 144,128 | 71,787 | 118,511 | 196% |
| 4 | 0http | 5.2.0 | 82,458 | 81,275 | 40,764 | 64,887 | 107% |
| 5 | node-http | 22.23.5 | 76,602 | 75,578 | 38,372 | 60,564 | 100% |
| 6 | fastify | 5.12.7 | 76,602 | 75,395 | 36,931 | 59,748 | 99% |
| 7 | h3 | 2.0.2 | 74,626 | 71,676 | 36,296 | 57,904 | 96% |
| 8 | polka | 0.5.2 | 77,867 | 74,364 | 32,856 | 57,514 | 95% |
| 9 | hono | 4.13.13 | 74,456 | 72,493 | 33,861 | 56,750 | 94% |
| 10 | koa | 3.2.1 | 54,027 | 52,873 | 24,697 | 41,320 | 68% |
| 11 | restify | 12.0.0 | 53,182 | 52,402 | 24,960 | 41,126 | 68% |
| 12 | hapi | 21.4.10 | 47,763 | 48,653 | 20,956 | 36,517 | 60% |
| 13 | tinyhttp | 3.0.11 | 38,894 | 39,446 | 23,449 | 33,012 | 55% |
| 14 | express | 5.3.0 | 16,546 | 16,319 | 10,482 | 14,145 | 23% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 160,874 | 5.74 | 9.00 | 21.48 | 6.5 | 78 | 0 | 210% |
| 2 | uws | 144,991 | 6.34 | 10.00 | 21.71 | 5.9 | 58 | 0 | 189% |
| 3 | **kidlat** | 126,844 | 7.35 | 11.00 | 23.83 | 6.4 | 64 | 0 | 166% |
| 4 | 0http | 82,458 | 11.63 | 19.00 | 14.71 | 12.7 | 102 | 0 | 108% |
| 5 | polka | 77,867 | 12.36 | 20.00 | 13.89 | 12.9 | 101 | 0 | 102% |
| 6 | node-http | 76,602 | 12.55 | 22.00 | 15.05 | 13.1 | 103 | 0 | 100% |
| 7 | fastify | 76,602 | 12.55 | 21.00 | 13.73 | 13.2 | 108 | 0 | 100% |
| 8 | h3 | 74,626 | 12.89 | 22.00 | 13.09 | 13.5 | 106 | 0 | 97% |
| 9 | hono | 74,456 | 12.93 | 21.00 | 12.21 | 13.5 | 104 | 0 | 97% |
| 10 | koa | 54,027 | 18.00 | 36.00 | 9.63 | 18.7 | 118 | 0 | 71% |
| 11 | restify | 53,182 | 18.30 | 35.00 | 9.59 | 19.0 | 114 | 0 | 69% |
| 12 | hapi | 47,763 | 20.43 | 39.00 | 10.66 | 21.4 | 119 | 0 | 62% |
| 13 | tinyhttp | 38,894 | 25.22 | 48.00 | 6.57 | 41.2 | 184 | 0 | 51% |
| 14 | express | 16,546 | 59.90 | 79.00 | 2.95 | 70.2 | 172 | 0 | 22% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 150,374 | 6.17 | 10.00 | 21.65 | 5.8 | 60 | 0 | 199% |
| 2 | hyper-express | 144,128 | 6.43 | 10.00 | 18.42 | 7.2 | 79 | 0 | 191% |
| 3 | **kidlat** | 125,816 | 7.41 | 11.00 | 22.92 | 6.5 | 64 | 0 | 166% |
| 4 | 0http | 81,275 | 11.81 | 21.00 | 14.03 | 12.7 | 106 | 0 | 108% |
| 5 | node-http | 75,578 | 12.72 | 22.00 | 14.34 | 13.3 | 108 | 0 | 100% |
| 6 | fastify | 75,395 | 12.76 | 23.00 | 13.09 | 13.3 | 113 | 0 | 100% |
| 7 | polka | 74,364 | 12.94 | 23.00 | 12.84 | 13.5 | 107 | 0 | 98% |
| 8 | hono | 72,493 | 13.27 | 24.00 | 11.48 | 13.9 | 108 | 0 | 96% |
| 9 | h3 | 71,676 | 13.43 | 23.00 | 12.17 | 14.0 | 110 | 0 | 95% |
| 10 | koa | 52,873 | 18.42 | 37.00 | 9.13 | 19.0 | 127 | 0 | 70% |
| 11 | restify | 52,402 | 18.58 | 35.00 | 9.14 | 19.2 | 125 | 0 | 69% |
| 12 | hapi | 48,653 | 20.05 | 38.00 | 10.58 | 20.9 | 140 | 0 | 64% |
| 13 | tinyhttp | 39,446 | 24.86 | 47.00 | 6.43 | 40.6 | 190 | 0 | 52% |
| 14 | express | 16,319 | 60.74 | 80.00 | 2.82 | 70.6 | 172 | 0 | 22% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 156,464 | 6.00 | 10.00 | 77.90 | 6.2 | 70 | 0 | 408% |
| 2 | uws | 126,150 | 7.48 | 12.00 | 57.99 | 8.3 | 67 | 0 | 329% |
| 3 | hyper-express | 71,787 | 13.46 | 19.00 | 31.84 | 14.6 | 101 | 0 | 187% |
| 4 | 0http | 40,764 | 24.03 | 49.00 | 19.90 | 25.8 | 111 | 0 | 106% |
| 5 | node-http | 38,372 | 25.56 | 54.00 | 19.43 | 26.7 | 114 | 0 | 100% |
| 6 | fastify | 36,931 | 26.57 | 58.00 | 18.07 | 27.7 | 112 | 0 | 96% |
| 7 | h3 | 36,296 | 27.04 | 58.00 | 17.62 | 28.1 | 113 | 0 | 95% |
| 8 | hono | 33,861 | 29.02 | 62.00 | 16.05 | 30.2 | 110 | 0 | 88% |
| 9 | polka | 32,856 | 29.93 | 62.00 | 16.04 | 31.5 | 109 | 0 | 86% |
| 10 | restify | 24,960 | 39.54 | 78.00 | 12.23 | 41.0 | 126 | 0 | 65% |
| 11 | koa | 24,697 | 39.98 | 78.00 | 12.06 | 41.6 | 130 | 0 | 64% |
| 12 | tinyhttp | 23,449 | 42.14 | 85.00 | 13.08 | 62.5 | 195 | 0 | 61% |
| 13 | hapi | 20,956 | 47.21 | 71.00 | 10.73 | 48.5 | 141 | 0 | 55% |
| 14 | express | 10,482 | 94.81 | 126.00 | 5.12 | 109.8 | 178 | 0 | 27% |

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
