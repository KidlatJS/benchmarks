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
Run on 12/19/2026, 12:46:29 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 141,447 | 141,484 | 143,859 | 142,259 | 266% |
| 2 | uws | 20.71.0 | 138,283 | 150,240 | 131,878 | 139,929 | 262% |
| 3 | hyper-express | 7.0.2 | 154,381 | 146,787 | 74,361 | 118,999 | 223% |
| 4 | node-http | 22.24.0 | 67,552 | 68,150 | 33,121 | 53,424 | 100% |
| 5 | 0http | 5.2.0 | 64,086 | 61,629 | 36,841 | 52,597 | 98% |
| 6 | fastify | 5.12.7 | 69,225 | 64,492 | 30,429 | 51,407 | 96% |
| 7 | hono | 4.13.13 | 65,569 | 66,149 | 28,573 | 49,857 | 93% |
| 8 | h3 | 2.0.2 | 67,924 | 62,131 | 29,025 | 49,663 | 93% |
| 9 | polka | 0.5.2 | 66,730 | 63,491 | 27,350 | 48,752 | 91% |
| 10 | restify | 12.0.0 | 52,223 | 50,736 | 22,033 | 38,793 | 73% |
| 11 | koa | 3.2.1 | 49,650 | 49,128 | 19,723 | 36,370 | 68% |
| 12 | hapi | 21.4.10 | 47,038 | 45,713 | 15,122 | 31,918 | 60% |
| 13 | tinyhttp | 3.0.11 | 35,357 | 36,490 | 19,975 | 29,538 | 55% |
| 14 | express | 5.3.0 | 16,386 | 15,878 | 8,922 | 13,241 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 154,381 | 6.10 | 10.00 | 20.61 | 6.6 | 78 | 0 | 229% |
| 2 | **kidlat** | 141,447 | 6.50 | 10.00 | 26.58 | 6.8 | 63 | 0 | 209% |
| 3 | uws | 138,283 | 6.78 | 11.00 | 20.71 | 6.8 | 57 | 0 | 205% |
| 4 | fastify | 69,225 | 13.98 | 28.00 | 12.41 | 14.5 | 107 | 0 | 102% |
| 5 | h3 | 67,924 | 14.21 | 26.00 | 11.92 | 14.8 | 105 | 0 | 101% |
| 6 | node-http | 67,552 | 14.30 | 29.00 | 13.27 | 14.9 | 103 | 0 | 100% |
| 7 | polka | 66,730 | 14.49 | 28.00 | 11.90 | 15.1 | 102 | 0 | 99% |
| 8 | hono | 65,569 | 14.73 | 31.00 | 10.76 | 15.4 | 107 | 0 | 97% |
| 9 | 0http | 64,086 | 15.11 | 32.00 | 11.43 | 20.2 | 150 | 0 | 95% |
| 10 | restify | 52,223 | 18.67 | 36.00 | 9.41 | 19.3 | 113 | 0 | 77% |
| 11 | koa | 49,650 | 19.62 | 44.00 | 8.85 | 20.3 | 118 | 0 | 73% |
| 12 | hapi | 47,038 | 20.76 | 44.00 | 10.50 | 21.6 | 124 | 0 | 70% |
| 13 | tinyhttp | 35,357 | 27.78 | 58.00 | 5.97 | 40.5 | 181 | 0 | 52% |
| 14 | express | 16,386 | 60.50 | 82.00 | 2.92 | 70.7 | 165 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 150,240 | 6.17 | 10.00 | 21.64 | 6.3 | 59 | 0 | 220% |
| 2 | hyper-express | 146,787 | 6.18 | 11.00 | 18.76 | 7.0 | 78 | 0 | 215% |
| 3 | **kidlat** | 141,484 | 6.54 | 10.00 | 25.77 | 6.8 | 63 | 0 | 208% |
| 4 | node-http | 68,150 | 14.17 | 25.00 | 12.93 | 14.7 | 108 | 0 | 100% |
| 5 | hono | 66,149 | 14.62 | 29.00 | 10.47 | 15.2 | 112 | 0 | 97% |
| 6 | fastify | 64,492 | 15.00 | 30.00 | 11.19 | 15.6 | 112 | 0 | 95% |
| 7 | polka | 63,491 | 15.24 | 32.00 | 10.96 | 15.8 | 107 | 0 | 93% |
| 8 | h3 | 62,131 | 15.60 | 31.00 | 10.55 | 16.2 | 110 | 0 | 91% |
| 9 | 0http | 61,629 | 15.73 | 35.00 | 10.64 | 21.0 | 152 | 0 | 90% |
| 10 | restify | 50,736 | 19.24 | 40.00 | 8.85 | 19.8 | 124 | 0 | 74% |
| 11 | koa | 49,128 | 19.86 | 42.00 | 8.48 | 20.5 | 127 | 0 | 72% |
| 12 | hapi | 45,713 | 21.37 | 45.00 | 9.94 | 22.2 | 134 | 0 | 67% |
| 13 | tinyhttp | 36,490 | 26.91 | 54.00 | 5.95 | 39.9 | 181 | 0 | 54% |
| 14 | express | 15,878 | 62.45 | 86.00 | 2.74 | 72.9 | 165 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 143,859 | 6.41 | 10.00 | 71.60 | 6.8 | 68 | 0 | 434% |
| 2 | uws | 131,878 | 7.19 | 12.00 | 60.62 | 7.8 | 67 | 0 | 398% |
| 3 | hyper-express | 74,361 | 13.02 | 21.00 | 32.98 | 13.9 | 100 | 0 | 225% |
| 4 | 0http | 36,841 | 26.64 | 57.00 | 17.99 | 28.0 | 168 | 0 | 111% |
| 5 | node-http | 33,121 | 29.69 | 62.00 | 16.77 | 30.7 | 110 | 0 | 100% |
| 6 | fastify | 30,429 | 32.35 | 67.00 | 14.89 | 33.4 | 110 | 0 | 92% |
| 7 | h3 | 29,025 | 33.95 | 71.00 | 14.09 | 35.0 | 111 | 0 | 88% |
| 8 | hono | 28,573 | 34.48 | 70.00 | 13.54 | 35.5 | 118 | 0 | 86% |
| 9 | polka | 27,350 | 36.05 | 72.00 | 13.35 | 37.3 | 103 | 0 | 83% |
| 10 | restify | 22,033 | 44.87 | 79.00 | 10.80 | 46.2 | 116 | 0 | 67% |
| 11 | tinyhttp | 19,975 | 49.55 | 79.00 | 11.14 | 65.6 | 185 | 0 | 60% |
| 12 | koa | 19,723 | 50.17 | 80.00 | 9.63 | 51.5 | 127 | 0 | 60% |
| 13 | hapi | 15,122 | 65.55 | 99.00 | 7.74 | 66.8 | 134 | 0 | 46% |
| 14 | express | 8,922 | 111.45 | 146.00 | 4.36 | 126.0 | 167 | 0 | 27% |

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
