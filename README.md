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
Run on 12/28/2026, 03:32:53 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 140,355 | 144,099 | 131,894 | 138,688 | 261% |
| 2 | **kidlat** | 2.6.0 | 134,050 | 136,054 | 143,712 | 137,877 | 260% |
| 3 | hyper-express | 7.0.2 | 147,584 | 142,078 | 74,128 | 115,837 | 218% |
| 4 | node-http | 22.24.0 | 66,810 | 66,752 | 33,496 | 53,060 | 100% |
| 5 | fastify | 5.12.7 | 67,277 | 66,529 | 32,019 | 52,331 | 99% |
| 6 | polka | 0.5.2 | 67,960 | 64,750 | 28,434 | 50,016 | 94% |
| 7 | 0http | 5.2.0 | 61,083 | 59,475 | 32,484 | 49,050 | 92% |
| 8 | hono | 4.13.13 | 64,673 | 62,992 | 28,355 | 48,702 | 92% |
| 9 | h3 | 2.0.2 | 64,831 | 61,997 | 28,629 | 48,639 | 92% |
| 10 | restify | 12.0.0 | 50,682 | 50,070 | 22,621 | 38,576 | 73% |
| 11 | koa | 3.2.1 | 48,910 | 48,378 | 19,401 | 35,806 | 67% |
| 12 | hapi | 21.4.10 | 45,658 | 44,470 | 15,164 | 31,343 | 59% |
| 13 | tinyhttp | 3.0.11 | 35,193 | 35,412 | 19,956 | 29,190 | 55% |
| 14 | express | 5.3.0 | 16,003 | 15,857 | 8,800 | 13,071 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 147,584 | 6.21 | 11.00 | 19.70 | 6.9 | 70 | 0 | 221% |
| 2 | uws | 140,355 | 6.61 | 10.00 | 21.01 | 6.7 | 57 | 0 | 210% |
| 3 | **kidlat** | 134,050 | 7.15 | 11.00 | 25.19 | 7.3 | 62 | 0 | 201% |
| 4 | polka | 67,960 | 14.23 | 29.00 | 12.12 | 14.8 | 99 | 0 | 102% |
| 5 | fastify | 67,277 | 14.38 | 27.00 | 12.06 | 15.0 | 107 | 0 | 101% |
| 6 | node-http | 66,810 | 14.46 | 26.00 | 13.13 | 15.1 | 105 | 0 | 100% |
| 7 | h3 | 64,831 | 14.91 | 28.00 | 11.38 | 15.5 | 107 | 0 | 97% |
| 8 | hono | 64,673 | 14.95 | 29.00 | 10.61 | 15.6 | 105 | 0 | 97% |
| 9 | 0http | 61,083 | 15.88 | 33.00 | 10.89 | 21.3 | 151 | 0 | 91% |
| 10 | restify | 50,682 | 19.24 | 39.00 | 9.13 | 19.9 | 114 | 0 | 76% |
| 11 | koa | 48,910 | 19.95 | 41.00 | 8.72 | 20.6 | 116 | 0 | 73% |
| 12 | hapi | 45,658 | 21.41 | 44.00 | 10.19 | 22.2 | 125 | 0 | 68% |
| 13 | tinyhttp | 35,193 | 27.91 | 58.00 | 5.94 | 41.0 | 175 | 0 | 53% |
| 14 | express | 16,003 | 61.95 | 84.00 | 2.85 | 73.7 | 159 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 144,099 | 6.37 | 9.00 | 20.75 | 6.5 | 59 | 0 | 216% |
| 2 | hyper-express | 142,078 | 6.43 | 11.00 | 18.16 | 7.2 | 78 | 0 | 213% |
| 3 | **kidlat** | 136,054 | 6.97 | 10.00 | 24.78 | 7.1 | 64 | 0 | 204% |
| 4 | node-http | 66,752 | 14.46 | 28.00 | 12.67 | 15.0 | 110 | 0 | 100% |
| 5 | fastify | 66,529 | 14.52 | 25.00 | 11.55 | 15.1 | 112 | 0 | 100% |
| 6 | polka | 64,750 | 14.93 | 30.00 | 11.18 | 15.5 | 105 | 0 | 97% |
| 7 | hono | 62,992 | 15.38 | 29.00 | 9.97 | 16.0 | 110 | 0 | 94% |
| 8 | h3 | 61,997 | 15.64 | 32.00 | 10.52 | 16.2 | 112 | 0 | 93% |
| 9 | 0http | 59,475 | 16.31 | 35.00 | 10.27 | 21.9 | 151 | 0 | 89% |
| 10 | restify | 50,070 | 19.46 | 39.00 | 8.74 | 20.1 | 125 | 0 | 75% |
| 11 | koa | 48,378 | 20.17 | 41.00 | 8.35 | 20.8 | 125 | 0 | 72% |
| 12 | hapi | 44,470 | 21.97 | 46.00 | 9.67 | 23.0 | 136 | 0 | 67% |
| 13 | tinyhttp | 35,412 | 27.74 | 56.00 | 5.77 | 40.8 | 175 | 0 | 53% |
| 14 | express | 15,857 | 62.53 | 84.00 | 2.74 | 73.9 | 169 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 143,712 | 6.38 | 10.00 | 71.54 | 6.8 | 67 | 0 | 429% |
| 2 | uws | 131,894 | 7.14 | 12.00 | 60.63 | 7.8 | 67 | 0 | 394% |
| 3 | hyper-express | 74,128 | 13.00 | 22.00 | 32.87 | 14.0 | 99 | 0 | 221% |
| 4 | node-http | 33,496 | 29.35 | 62.00 | 16.96 | 30.4 | 109 | 0 | 100% |
| 5 | 0http | 32,484 | 30.29 | 68.00 | 15.86 | 41.0 | 167 | 0 | 97% |
| 6 | fastify | 32,019 | 30.72 | 62.00 | 15.66 | 31.7 | 106 | 0 | 96% |
| 7 | h3 | 28,629 | 34.42 | 71.00 | 13.90 | 35.5 | 113 | 0 | 85% |
| 8 | polka | 28,434 | 34.66 | 70.00 | 13.88 | 35.9 | 106 | 0 | 85% |
| 9 | hono | 28,355 | 34.76 | 71.00 | 13.44 | 35.9 | 110 | 0 | 85% |
| 10 | restify | 22,621 | 43.69 | 79.00 | 11.09 | 45.0 | 113 | 0 | 68% |
| 11 | tinyhttp | 19,956 | 49.60 | 82.00 | 11.13 | 67.7 | 179 | 0 | 60% |
| 12 | koa | 19,401 | 51.00 | 84.00 | 9.47 | 52.5 | 116 | 0 | 58% |
| 13 | hapi | 15,164 | 65.39 | 99.00 | 7.77 | 66.6 | 137 | 0 | 45% |
| 14 | express | 8,800 | 112.97 | 149.00 | 4.30 | 130.2 | 169 | 0 | 26% |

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
