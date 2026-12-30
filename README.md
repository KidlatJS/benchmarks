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
Run on 12/30/2026, 11:23:15 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 138,661 | 143,174 | 154,285 | 145,227 | 271% |
| 2 | uws | 20.71.0 | 145,424 | 150,147 | 125,984 | 140,117 | 261% |
| 3 | hyper-express | 7.0.2 | 153,722 | 141,474 | 76,089 | 118,280 | 221% |
| 4 | node-http | 22.24.0 | 68,828 | 68,738 | 32,593 | 53,624 | 100% |
| 5 | fastify | 5.12.7 | 68,639 | 67,548 | 30,391 | 52,037 | 97% |
| 6 | hono | 4.13.13 | 67,735 | 66,680 | 29,294 | 50,956 | 95% |
| 7 | polka | 0.5.2 | 69,848 | 66,749 | 28,112 | 50,796 | 95% |
| 8 | 0http | 5.2.0 | 61,866 | 61,140 | 33,526 | 50,241 | 94% |
| 9 | h3 | 2.0.2 | 65,006 | 62,510 | 29,396 | 49,249 | 92% |
| 10 | restify | 12.0.0 | 50,892 | 50,622 | 23,006 | 38,989 | 73% |
| 11 | koa | 3.2.1 | 49,756 | 48,471 | 19,983 | 36,391 | 68% |
| 12 | hapi | 21.4.10 | 45,194 | 44,144 | 15,154 | 31,153 | 58% |
| 13 | tinyhttp | 3.0.11 | 34,638 | 35,247 | 20,119 | 29,069 | 54% |
| 14 | express | 5.3.0 | 16,032 | 16,045 | 8,928 | 13,193 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 153,722 | 6.08 | 10.00 | 20.52 | 6.6 | 78 | 0 | 223% |
| 2 | uws | 145,424 | 6.36 | 10.00 | 21.77 | 6.5 | 57 | 0 | 211% |
| 3 | **kidlat** | 138,661 | 6.57 | 10.00 | 26.05 | 7.0 | 63 | 0 | 201% |
| 4 | polka | 69,848 | 13.81 | 24.00 | 12.46 | 14.4 | 98 | 0 | 101% |
| 5 | node-http | 68,828 | 14.05 | 27.00 | 13.52 | 14.6 | 101 | 0 | 100% |
| 6 | fastify | 68,639 | 14.06 | 28.00 | 12.31 | 14.6 | 108 | 0 | 100% |
| 7 | hono | 67,735 | 14.26 | 27.00 | 11.11 | 14.9 | 108 | 0 | 98% |
| 8 | h3 | 65,006 | 14.90 | 28.00 | 11.41 | 15.5 | 108 | 0 | 94% |
| 9 | 0http | 61,866 | 15.66 | 34.00 | 11.03 | 21.1 | 145 | 0 | 90% |
| 10 | restify | 50,892 | 19.17 | 40.00 | 9.17 | 19.8 | 113 | 0 | 74% |
| 11 | koa | 49,756 | 19.59 | 42.00 | 8.87 | 20.3 | 116 | 0 | 72% |
| 12 | hapi | 45,194 | 21.65 | 44.00 | 10.09 | 22.5 | 124 | 0 | 66% |
| 13 | tinyhttp | 34,638 | 28.37 | 59.00 | 5.85 | 42.3 | 172 | 0 | 50% |
| 14 | express | 16,032 | 61.85 | 84.00 | 2.86 | 73.9 | 170 | 0 | 23% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 150,147 | 6.17 | 9.00 | 21.62 | 6.3 | 59 | 0 | 218% |
| 2 | **kidlat** | 143,174 | 6.35 | 10.00 | 26.08 | 6.8 | 63 | 0 | 208% |
| 3 | hyper-express | 141,474 | 6.48 | 12.00 | 18.08 | 7.2 | 79 | 0 | 206% |
| 4 | node-http | 68,738 | 14.06 | 27.00 | 13.05 | 14.6 | 106 | 0 | 100% |
| 5 | fastify | 67,548 | 14.30 | 28.00 | 11.72 | 14.9 | 113 | 0 | 98% |
| 6 | polka | 66,749 | 14.47 | 27.00 | 11.52 | 15.0 | 104 | 0 | 97% |
| 7 | hono | 66,680 | 14.51 | 27.00 | 10.56 | 15.1 | 112 | 0 | 97% |
| 8 | h3 | 62,510 | 15.49 | 29.00 | 10.61 | 16.1 | 113 | 0 | 91% |
| 9 | 0http | 61,140 | 15.85 | 34.00 | 10.55 | 21.2 | 147 | 0 | 89% |
| 10 | restify | 50,622 | 19.29 | 40.00 | 8.83 | 19.9 | 124 | 0 | 74% |
| 11 | koa | 48,471 | 20.15 | 42.00 | 8.37 | 20.8 | 125 | 0 | 71% |
| 12 | hapi | 44,144 | 22.14 | 48.00 | 9.60 | 23.2 | 125 | 0 | 64% |
| 13 | tinyhttp | 35,247 | 27.87 | 57.00 | 5.75 | 41.7 | 172 | 0 | 51% |
| 14 | express | 16,045 | 61.76 | 87.00 | 2.77 | 73.4 | 170 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 154,285 | 6.09 | 9.00 | 76.81 | 6.4 | 67 | 0 | 473% |
| 2 | uws | 125,984 | 7.37 | 13.00 | 57.91 | 8.2 | 67 | 0 | 387% |
| 3 | hyper-express | 76,089 | 12.62 | 21.00 | 33.74 | 13.5 | 99 | 0 | 233% |
| 4 | 0http | 33,526 | 29.31 | 67.00 | 16.37 | 38.7 | 168 | 0 | 103% |
| 5 | node-http | 32,593 | 30.17 | 62.00 | 16.50 | 31.1 | 110 | 0 | 100% |
| 6 | fastify | 30,391 | 32.39 | 66.00 | 14.87 | 33.5 | 112 | 0 | 93% |
| 7 | h3 | 29,396 | 33.51 | 67.00 | 14.27 | 34.5 | 115 | 0 | 90% |
| 8 | hono | 29,294 | 33.63 | 68.00 | 13.88 | 34.7 | 107 | 0 | 90% |
| 9 | polka | 28,112 | 35.06 | 71.00 | 13.73 | 36.2 | 103 | 0 | 86% |
| 10 | restify | 23,006 | 42.95 | 79.00 | 11.28 | 44.1 | 116 | 0 | 71% |
| 11 | tinyhttp | 20,119 | 49.19 | 81.00 | 11.22 | 66.1 | 177 | 0 | 62% |
| 12 | koa | 19,983 | 49.52 | 85.00 | 9.76 | 50.9 | 111 | 0 | 61% |
| 13 | hapi | 15,154 | 65.44 | 99.00 | 7.76 | 66.8 | 125 | 0 | 46% |
| 14 | express | 8,928 | 111.33 | 148.00 | 4.36 | 128.5 | 169 | 0 | 27% |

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
