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
Run on 12/07/2026, 07:10:06 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 151,142 | 155,974 | 132,710 | 146,256 | 268% |
| 2 | **kidlat** | 2.6.0 | 141,165 | 139,104 | 153,178 | 144,351 | 265% |
| 3 | hyper-express | 7.0.2 | 148,424 | 142,754 | 75,664 | 117,038 | 214% |
| 4 | 0http | 5.2.0 | 71,072 | 69,542 | 38,445 | 57,490 | 105% |
| 5 | node-http | 22.23.5 | 69,005 | 68,832 | 34,205 | 54,566 | 100% |
| 6 | fastify | 5.12.7 | 69,348 | 69,049 | 33,498 | 54,334 | 100% |
| 7 | polka | 0.5.2 | 71,808 | 67,172 | 28,329 | 51,507 | 94% |
| 8 | h3 | 2.0.2 | 67,474 | 64,349 | 30,407 | 50,919 | 93% |
| 9 | hono | 4.13.13 | 67,408 | 65,948 | 29,109 | 50,580 | 93% |
| 10 | restify | 12.0.0 | 51,702 | 51,139 | 23,500 | 39,607 | 73% |
| 11 | koa | 3.2.1 | 49,635 | 49,369 | 19,629 | 36,367 | 67% |
| 12 | hapi | 21.4.10 | 46,359 | 44,441 | 14,815 | 31,252 | 57% |
| 13 | tinyhttp | 3.0.11 | 36,978 | 37,118 | 20,401 | 30,367 | 56% |
| 14 | express | 5.3.0 | 16,331 | 16,155 | 8,766 | 13,224 | 24% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 151,142 | 6.14 | 10.00 | 22.63 | 6.3 | 58 | 0 | 219% |
| 2 | hyper-express | 148,424 | 6.23 | 11.00 | 19.82 | 6.9 | 70 | 0 | 215% |
| 3 | **kidlat** | 141,165 | 6.48 | 10.00 | 26.52 | 6.9 | 63 | 0 | 205% |
| 4 | polka | 71,808 | 13.46 | 26.00 | 12.81 | 14.0 | 99 | 0 | 104% |
| 5 | 0http | 71,072 | 13.57 | 24.00 | 12.68 | 14.4 | 103 | 0 | 103% |
| 6 | fastify | 69,348 | 13.95 | 28.00 | 12.43 | 14.5 | 109 | 0 | 100% |
| 7 | node-http | 69,005 | 14.01 | 26.00 | 13.56 | 14.6 | 102 | 0 | 100% |
| 8 | h3 | 67,474 | 14.32 | 28.00 | 11.84 | 14.9 | 105 | 0 | 98% |
| 9 | hono | 67,408 | 14.32 | 28.00 | 11.06 | 14.9 | 105 | 0 | 98% |
| 10 | restify | 51,702 | 18.83 | 41.00 | 9.32 | 19.5 | 114 | 0 | 75% |
| 11 | koa | 49,635 | 19.64 | 42.00 | 8.85 | 20.3 | 119 | 0 | 72% |
| 12 | hapi | 46,359 | 21.10 | 46.00 | 10.35 | 21.9 | 123 | 0 | 67% |
| 13 | tinyhttp | 36,978 | 26.53 | 56.00 | 6.24 | 39.5 | 175 | 0 | 54% |
| 14 | express | 16,331 | 60.71 | 84.00 | 2.91 | 72.4 | 160 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 155,974 | 6.03 | 9.00 | 22.46 | 6.1 | 59 | 0 | 227% |
| 2 | hyper-express | 142,754 | 6.37 | 11.00 | 18.24 | 7.1 | 79 | 0 | 207% |
| 3 | **kidlat** | 139,104 | 6.60 | 10.00 | 25.34 | 6.9 | 64 | 0 | 202% |
| 4 | 0http | 69,542 | 13.90 | 26.00 | 12.01 | 14.7 | 108 | 0 | 101% |
| 5 | fastify | 69,049 | 14.04 | 26.00 | 11.99 | 14.5 | 114 | 0 | 100% |
| 6 | node-http | 68,832 | 14.05 | 27.00 | 13.06 | 14.6 | 107 | 0 | 100% |
| 7 | polka | 67,172 | 14.39 | 29.00 | 11.59 | 14.9 | 105 | 0 | 98% |
| 8 | hono | 65,948 | 14.64 | 29.00 | 10.44 | 15.2 | 111 | 0 | 96% |
| 9 | h3 | 64,349 | 15.02 | 30.00 | 10.92 | 15.6 | 110 | 0 | 93% |
| 10 | restify | 51,139 | 19.07 | 41.00 | 8.92 | 19.7 | 125 | 0 | 74% |
| 11 | koa | 49,369 | 19.74 | 42.00 | 8.52 | 20.4 | 127 | 0 | 72% |
| 12 | hapi | 44,441 | 21.98 | 47.00 | 9.66 | 22.8 | 162 | 0 | 65% |
| 13 | tinyhttp | 37,118 | 26.45 | 54.00 | 6.05 | 39.5 | 175 | 0 | 54% |
| 14 | express | 16,155 | 61.37 | 84.00 | 2.79 | 72.5 | 160 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 153,178 | 6.07 | 8.00 | 76.26 | 6.4 | 69 | 0 | 448% |
| 2 | uws | 132,710 | 7.22 | 12.00 | 61.01 | 7.7 | 67 | 0 | 388% |
| 3 | hyper-express | 75,664 | 12.69 | 21.00 | 33.55 | 13.6 | 99 | 0 | 221% |
| 4 | 0http | 38,445 | 25.51 | 58.00 | 18.77 | 26.9 | 106 | 0 | 112% |
| 5 | node-http | 34,205 | 28.72 | 62.00 | 17.32 | 29.7 | 110 | 0 | 100% |
| 6 | fastify | 33,498 | 29.35 | 61.00 | 16.39 | 30.3 | 114 | 0 | 98% |
| 7 | h3 | 30,407 | 32.38 | 66.00 | 14.76 | 33.3 | 110 | 0 | 89% |
| 8 | hono | 29,109 | 33.84 | 69.00 | 13.80 | 34.9 | 105 | 0 | 85% |
| 9 | polka | 28,329 | 34.78 | 72.00 | 13.83 | 36.0 | 110 | 0 | 83% |
| 10 | restify | 23,500 | 42.03 | 77.00 | 11.52 | 43.2 | 124 | 0 | 69% |
| 11 | tinyhttp | 20,401 | 48.51 | 85.00 | 11.38 | 65.7 | 179 | 0 | 60% |
| 12 | koa | 19,629 | 50.39 | 84.00 | 9.58 | 51.8 | 121 | 0 | 57% |
| 13 | hapi | 14,815 | 66.95 | 99.00 | 7.59 | 68.2 | 163 | 0 | 43% |
| 14 | express | 8,766 | 113.44 | 148.00 | 4.28 | 129.6 | 161 | 0 | 26% |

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
