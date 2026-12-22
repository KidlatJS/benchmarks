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
Run on 12/22/2026, 11:45:08 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 189,744 | 190,704 | 160,038 | 179,577 | 284% |
| 2 | **kidlat** | 2.6.0 | 150,579 | 165,923 | 171,475 | 162,414 | 257% |
| 3 | hyper-express | 7.0.2 | 172,675 | 169,750 | 97,171 | 141,751 | 224% |
| 4 | node-http | 22.24.0 | 75,282 | 74,760 | 44,797 | 63,174 | 100% |
| 5 | polka | 0.5.2 | 76,458 | 74,525 | 43,541 | 62,836 | 99% |
| 6 | fastify | 5.12.7 | 75,259 | 73,941 | 44,574 | 62,831 | 99% |
| 7 | hono | 4.13.13 | 71,874 | 70,948 | 41,660 | 59,668 | 94% |
| 8 | h3 | 2.0.2 | 70,320 | 68,768 | 42,914 | 59,204 | 94% |
| 9 | restify | 12.0.0 | 60,821 | 58,827 | 34,983 | 50,022 | 79% |
| 10 | 0http | 5.2.0 | 57,545 | 55,775 | 35,675 | 48,559 | 77% |
| 11 | koa | 3.2.1 | 59,329 | 53,730 | 31,033 | 46,249 | 73% |
| 12 | hapi | 21.4.10 | 56,135 | 54,942 | 27,436 | 43,902 | 69% |
| 13 | tinyhttp | 3.0.11 | 43,013 | 43,808 | 27,761 | 37,399 | 59% |
| 14 | express | 5.3.0 | 19,971 | 19,208 | 13,420 | 17,267 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 189,744 | 4.94 | 7.00 | 28.41 | 5.1 | 57 | 0 | 252% |
| 2 | hyper-express | 172,675 | 5.19 | 8.00 | 23.05 | 5.9 | 79 | 0 | 229% |
| 3 | **kidlat** | 150,579 | 6.12 | 9.00 | 28.29 | 6.2 | 63 | 0 | 200% |
| 4 | polka | 76,458 | 12.60 | 24.00 | 13.63 | 13.2 | 99 | 0 | 102% |
| 5 | node-http | 75,282 | 12.79 | 25.00 | 14.79 | 13.3 | 106 | 0 | 100% |
| 6 | fastify | 75,259 | 12.78 | 24.00 | 13.49 | 13.4 | 106 | 0 | 100% |
| 7 | hono | 71,874 | 13.43 | 26.00 | 11.79 | 14.0 | 107 | 0 | 95% |
| 8 | h3 | 70,320 | 13.74 | 27.00 | 12.34 | 14.3 | 106 | 0 | 93% |
| 9 | restify | 60,821 | 15.95 | 30.00 | 10.96 | 16.6 | 113 | 0 | 81% |
| 10 | koa | 59,329 | 16.36 | 33.00 | 10.58 | 17.0 | 121 | 0 | 79% |
| 11 | 0http | 57,545 | 16.88 | 35.00 | 10.26 | 22.8 | 152 | 0 | 76% |
| 12 | hapi | 56,135 | 17.31 | 34.00 | 12.53 | 18.1 | 127 | 0 | 75% |
| 13 | tinyhttp | 43,013 | 22.76 | 46.00 | 7.26 | 35.8 | 190 | 0 | 57% |
| 14 | express | 19,971 | 49.55 | 64.00 | 3.56 | 60.2 | 176 | 0 | 27% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 190,704 | 4.85 | 7.00 | 27.46 | 5.1 | 59 | 0 | 255% |
| 2 | hyper-express | 169,750 | 5.21 | 8.00 | 21.69 | 6.0 | 78 | 0 | 227% |
| 3 | **kidlat** | 165,923 | 5.56 | 9.00 | 30.22 | 5.7 | 63 | 0 | 222% |
| 4 | node-http | 74,760 | 12.89 | 26.00 | 14.19 | 13.4 | 111 | 0 | 100% |
| 5 | polka | 74,525 | 12.92 | 26.00 | 12.87 | 13.5 | 105 | 0 | 100% |
| 6 | fastify | 73,941 | 13.02 | 25.00 | 12.83 | 13.6 | 111 | 0 | 99% |
| 7 | hono | 70,948 | 13.61 | 26.00 | 11.23 | 14.2 | 111 | 0 | 95% |
| 8 | h3 | 68,768 | 14.03 | 28.00 | 11.67 | 14.6 | 111 | 0 | 92% |
| 9 | restify | 58,827 | 16.50 | 32.00 | 10.27 | 17.1 | 124 | 0 | 79% |
| 10 | 0http | 55,775 | 17.43 | 36.00 | 9.63 | 23.5 | 152 | 0 | 75% |
| 11 | hapi | 54,942 | 17.71 | 35.00 | 11.95 | 18.5 | 126 | 0 | 73% |
| 12 | koa | 53,730 | 18.12 | 37.00 | 9.27 | 18.7 | 130 | 0 | 72% |
| 13 | tinyhttp | 43,808 | 22.33 | 45.00 | 7.14 | 35.8 | 192 | 0 | 59% |
| 14 | express | 19,208 | 51.53 | 66.00 | 3.32 | 62.6 | 178 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 171,475 | 5.31 | 8.00 | 85.38 | 5.7 | 67 | 0 | 383% |
| 2 | uws | 160,038 | 5.77 | 8.00 | 73.56 | 6.4 | 67 | 0 | 357% |
| 3 | hyper-express | 97,171 | 9.85 | 13.00 | 43.09 | 10.8 | 98 | 0 | 217% |
| 4 | node-http | 44,797 | 21.82 | 48.00 | 22.68 | 22.9 | 109 | 0 | 100% |
| 5 | fastify | 44,574 | 21.93 | 47.00 | 21.81 | 23.1 | 111 | 0 | 100% |
| 6 | polka | 43,541 | 22.47 | 51.00 | 21.26 | 23.6 | 109 | 0 | 97% |
| 7 | h3 | 42,914 | 22.80 | 51.00 | 20.83 | 23.9 | 113 | 0 | 96% |
| 8 | hono | 41,660 | 23.50 | 52.00 | 19.75 | 24.7 | 115 | 0 | 93% |
| 9 | 0http | 35,675 | 27.53 | 57.00 | 17.42 | 38.2 | 168 | 0 | 80% |
| 10 | restify | 34,983 | 28.08 | 61.00 | 17.15 | 29.2 | 116 | 0 | 78% |
| 11 | koa | 31,033 | 31.71 | 69.00 | 15.15 | 33.3 | 117 | 0 | 69% |
| 12 | tinyhttp | 27,761 | 35.51 | 73.00 | 15.49 | 53.6 | 197 | 0 | 62% |
| 13 | hapi | 27,436 | 35.93 | 73.00 | 14.05 | 37.3 | 133 | 0 | 61% |
| 14 | express | 13,420 | 73.96 | 100.00 | 6.55 | 89.7 | 185 | 0 | 30% |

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
