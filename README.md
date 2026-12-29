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
Run on 12/30/2026, 00:27:53 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6973P-C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 173,149 | 174,090 | 200,966 | 182,294 | 244% |
| 2 | uws | 20.71.0 | 170,771 | 178,838 | 165,661 | 171,672 | 230% |
| 3 | hyper-express | 7.0.2 | 220,006 | 208,326 | 93,891 | 162,655 | 218% |
| 4 | fastify | 5.12.7 | 99,736 | 96,619 | 46,474 | 76,509 | 103% |
| 5 | node-http | 22.24.0 | 93,442 | 93,411 | 47,626 | 74,632 | 100% |
| 6 | 0http | 5.2.0 | 86,414 | 90,547 | 51,838 | 74,024 | 99% |
| 7 | h3 | 2.0.2 | 92,520 | 90,083 | 43,975 | 71,564 | 96% |
| 8 | polka | 0.5.2 | 94,861 | 93,118 | 40,139 | 70,778 | 95% |
| 9 | hono | 4.13.13 | 87,546 | 82,373 | 40,582 | 66,392 | 89% |
| 10 | restify | 12.0.0 | 70,234 | 74,504 | 33,628 | 56,037 | 75% |
| 11 | koa | 3.2.1 | 68,062 | 68,075 | 30,261 | 51,951 | 70% |
| 12 | hapi | 21.4.10 | 65,258 | 61,872 | 24,688 | 46,366 | 62% |
| 13 | tinyhttp | 3.0.11 | 48,022 | 48,913 | 28,649 | 40,674 | 54% |
| 14 | express | 5.3.0 | 20,453 | 20,257 | 13,048 | 17,551 | 24% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 220,006 | 4.07 | 6.00 | 29.37 | 4.7 | 79 | 0 | 235% |
| 2 | **kidlat** | 173,149 | 5.29 | 8.00 | 32.53 | 4.5 | 63 | 0 | 185% |
| 3 | uws | 170,771 | 5.32 | 8.00 | 25.57 | 4.7 | 57 | 0 | 183% |
| 4 | fastify | 99,736 | 9.55 | 16.00 | 17.88 | 10.1 | 107 | 0 | 107% |
| 5 | polka | 94,861 | 10.05 | 17.00 | 16.92 | 10.6 | 101 | 0 | 102% |
| 6 | node-http | 93,442 | 10.17 | 17.00 | 18.36 | 10.8 | 102 | 0 | 100% |
| 7 | h3 | 92,520 | 10.29 | 18.00 | 16.23 | 10.9 | 108 | 0 | 99% |
| 8 | hono | 87,546 | 10.93 | 20.00 | 14.36 | 11.5 | 103 | 0 | 94% |
| 9 | 0http | 86,414 | 11.08 | 23.00 | 15.41 | 16.4 | 141 | 0 | 92% |
| 10 | restify | 70,234 | 13.74 | 28.00 | 12.66 | 14.4 | 115 | 0 | 75% |
| 11 | koa | 68,062 | 14.19 | 28.00 | 12.14 | 14.9 | 112 | 0 | 73% |
| 12 | hapi | 65,258 | 14.83 | 28.00 | 14.56 | 15.6 | 131 | 0 | 70% |
| 13 | tinyhttp | 48,022 | 20.33 | 39.00 | 8.11 | 34.0 | 190 | 0 | 51% |
| 14 | express | 20,453 | 48.37 | 84.00 | 3.65 | 57.6 | 184 | 0 | 22% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 208,326 | 4.33 | 7.00 | 26.62 | 5.0 | 79 | 0 | 223% |
| 2 | uws | 178,838 | 5.12 | 7.00 | 25.75 | 4.6 | 59 | 0 | 191% |
| 3 | **kidlat** | 174,090 | 5.27 | 8.00 | 31.71 | 4.6 | 64 | 0 | 186% |
| 4 | fastify | 96,619 | 9.85 | 16.00 | 16.77 | 10.4 | 112 | 0 | 103% |
| 5 | node-http | 93,411 | 10.19 | 18.00 | 17.73 | 10.8 | 106 | 0 | 100% |
| 6 | polka | 93,118 | 10.21 | 17.00 | 16.07 | 10.8 | 107 | 0 | 100% |
| 7 | 0http | 90,547 | 10.54 | 22.00 | 15.63 | 15.3 | 141 | 0 | 97% |
| 8 | h3 | 90,083 | 10.60 | 18.00 | 15.29 | 11.2 | 112 | 0 | 96% |
| 9 | hono | 82,373 | 11.64 | 21.00 | 13.04 | 12.2 | 107 | 0 | 88% |
| 10 | restify | 74,504 | 12.92 | 26.00 | 13.00 | 13.5 | 125 | 0 | 80% |
| 11 | koa | 68,075 | 14.19 | 28.00 | 11.75 | 14.8 | 121 | 0 | 73% |
| 12 | hapi | 61,872 | 15.66 | 30.00 | 13.45 | 16.5 | 137 | 0 | 66% |
| 13 | tinyhttp | 48,913 | 19.95 | 37.00 | 7.98 | 32.7 | 190 | 0 | 52% |
| 14 | express | 20,257 | 48.84 | 81.00 | 3.50 | 57.6 | 183 | 0 | 22% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 200,966 | 4.43 | 7.00 | 100.05 | 4.8 | 67 | 0 | 422% |
| 2 | uws | 165,661 | 5.53 | 9.00 | 76.15 | 6.3 | 67 | 0 | 348% |
| 3 | hyper-express | 93,891 | 10.20 | 15.00 | 41.64 | 11.2 | 99 | 0 | 197% |
| 4 | 0http | 51,838 | 18.79 | 43.00 | 25.31 | 27.2 | 167 | 0 | 109% |
| 5 | node-http | 47,626 | 20.50 | 48.00 | 24.12 | 21.5 | 109 | 0 | 100% |
| 6 | fastify | 46,474 | 21.01 | 47.00 | 22.74 | 22.0 | 115 | 0 | 98% |
| 7 | h3 | 43,975 | 22.24 | 53.00 | 21.34 | 23.2 | 113 | 0 | 92% |
| 8 | hono | 40,582 | 24.13 | 52.00 | 19.23 | 25.2 | 115 | 0 | 85% |
| 9 | polka | 40,139 | 24.40 | 57.00 | 19.60 | 25.8 | 106 | 0 | 84% |
| 10 | restify | 33,628 | 29.23 | 65.00 | 16.49 | 30.4 | 112 | 0 | 71% |
| 11 | koa | 30,261 | 32.53 | 68.00 | 14.78 | 33.9 | 117 | 0 | 64% |
| 12 | tinyhttp | 28,649 | 34.40 | 73.00 | 15.98 | 51.1 | 194 | 0 | 60% |
| 13 | hapi | 24,688 | 39.99 | 76.00 | 12.64 | 41.3 | 138 | 0 | 52% |
| 14 | express | 13,048 | 76.07 | 107.00 | 6.37 | 87.4 | 186 | 0 | 27% |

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
