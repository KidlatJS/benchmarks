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
Run on 12/20/2026, 22:15:27 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 127,768 | 128,818 | 152,292 | 135,839 | 229% |
| 2 | uws | 20.71.0 | 141,828 | 143,133 | 121,899 | 135,259 | 228% |
| 3 | hyper-express | 7.0.2 | 163,254 | 151,831 | 72,005 | 121,301 | 204% |
| 4 | node-http | 22.24.0 | 74,016 | 73,090 | 38,630 | 59,343 | 100% |
| 5 | fastify | 5.12.7 | 76,021 | 74,286 | 36,235 | 58,928 | 99% |
| 6 | polka | 0.5.2 | 77,259 | 73,491 | 32,493 | 56,928 | 96% |
| 7 | h3 | 2.0.2 | 72,842 | 69,565 | 35,231 | 56,307 | 95% |
| 8 | hono | 4.13.13 | 71,267 | 70,777 | 33,529 | 55,301 | 93% |
| 9 | 0http | 5.2.0 | 68,038 | 66,472 | 36,076 | 54,643 | 92% |
| 10 | restify | 12.0.0 | 52,049 | 51,348 | 25,436 | 40,812 | 69% |
| 11 | koa | 3.2.1 | 52,567 | 51,360 | 24,306 | 40,335 | 68% |
| 12 | hapi | 21.4.10 | 48,104 | 45,286 | 20,968 | 35,747 | 60% |
| 13 | tinyhttp | 3.0.11 | 37,301 | 37,047 | 22,833 | 31,599 | 53% |
| 14 | express | 5.3.0 | 15,407 | 15,415 | 10,044 | 13,362 | 23% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 163,254 | 5.65 | 9.00 | 21.80 | 6.4 | 78 | 0 | 221% |
| 2 | uws | 141,828 | 6.46 | 10.00 | 21.23 | 6.0 | 57 | 0 | 192% |
| 3 | **kidlat** | 127,768 | 7.26 | 11.00 | 24.00 | 6.3 | 63 | 0 | 173% |
| 4 | polka | 77,259 | 12.45 | 21.00 | 13.78 | 13.0 | 101 | 0 | 104% |
| 5 | fastify | 76,021 | 12.65 | 22.00 | 13.63 | 13.3 | 106 | 0 | 103% |
| 6 | node-http | 74,016 | 13.01 | 23.00 | 14.54 | 13.6 | 102 | 0 | 100% |
| 7 | h3 | 72,842 | 13.22 | 24.00 | 12.78 | 13.8 | 107 | 0 | 98% |
| 8 | hono | 71,267 | 13.55 | 24.00 | 11.69 | 14.2 | 105 | 0 | 96% |
| 9 | 0http | 68,038 | 14.20 | 30.00 | 12.13 | 20.7 | 144 | 0 | 92% |
| 10 | koa | 52,567 | 18.52 | 35.00 | 9.37 | 19.2 | 118 | 0 | 71% |
| 11 | restify | 52,049 | 18.71 | 37.00 | 9.38 | 19.4 | 116 | 0 | 70% |
| 12 | hapi | 48,104 | 20.30 | 37.00 | 10.73 | 21.2 | 124 | 0 | 65% |
| 13 | tinyhttp | 37,301 | 26.31 | 49.00 | 6.30 | 43.1 | 181 | 0 | 50% |
| 14 | express | 15,407 | 64.38 | 82.00 | 2.75 | 76.3 | 171 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 151,831 | 6.19 | 10.00 | 19.40 | 6.9 | 78 | 0 | 208% |
| 2 | uws | 143,133 | 6.39 | 10.00 | 20.61 | 6.0 | 59 | 0 | 196% |
| 3 | **kidlat** | 128,818 | 7.28 | 11.00 | 23.46 | 6.4 | 64 | 0 | 176% |
| 4 | fastify | 74,286 | 12.95 | 23.00 | 12.89 | 13.5 | 111 | 0 | 102% |
| 5 | polka | 73,491 | 13.10 | 22.00 | 12.69 | 13.7 | 106 | 0 | 101% |
| 6 | node-http | 73,090 | 13.18 | 24.00 | 13.87 | 13.8 | 107 | 0 | 100% |
| 7 | hono | 70,777 | 13.65 | 25.00 | 11.20 | 14.2 | 110 | 0 | 97% |
| 8 | h3 | 69,565 | 13.89 | 26.00 | 11.81 | 14.5 | 112 | 0 | 95% |
| 9 | 0http | 66,472 | 14.55 | 30.00 | 11.47 | 21.1 | 144 | 0 | 91% |
| 10 | koa | 51,360 | 18.97 | 37.00 | 8.87 | 19.6 | 127 | 0 | 70% |
| 11 | restify | 51,348 | 18.98 | 37.00 | 8.96 | 19.6 | 127 | 0 | 70% |
| 12 | hapi | 45,286 | 21.57 | 40.00 | 9.85 | 22.5 | 141 | 0 | 62% |
| 13 | tinyhttp | 37,047 | 26.49 | 50.00 | 6.04 | 43.6 | 184 | 0 | 51% |
| 14 | express | 15,415 | 64.33 | 83.00 | 2.66 | 75.8 | 171 | 0 | 21% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 152,292 | 6.15 | 10.00 | 75.81 | 6.3 | 68 | 0 | 394% |
| 2 | uws | 121,899 | 7.67 | 12.00 | 56.03 | 8.6 | 67 | 0 | 316% |
| 3 | hyper-express | 72,005 | 13.35 | 19.00 | 31.93 | 14.7 | 100 | 0 | 186% |
| 4 | node-http | 38,630 | 25.38 | 51.00 | 19.56 | 26.6 | 105 | 0 | 100% |
| 5 | fastify | 36,235 | 27.09 | 60.00 | 17.73 | 28.3 | 111 | 0 | 94% |
| 6 | 0http | 36,076 | 27.22 | 58.00 | 17.62 | 39.2 | 168 | 0 | 93% |
| 7 | h3 | 35,231 | 27.88 | 60.00 | 17.10 | 29.0 | 108 | 0 | 91% |
| 8 | hono | 33,529 | 29.31 | 61.00 | 15.89 | 30.6 | 115 | 0 | 87% |
| 9 | polka | 32,493 | 30.27 | 63.00 | 15.87 | 31.8 | 106 | 0 | 84% |
| 10 | restify | 25,436 | 38.80 | 74.00 | 12.47 | 40.3 | 125 | 0 | 66% |
| 11 | koa | 24,306 | 40.63 | 79.00 | 11.87 | 42.4 | 117 | 0 | 63% |
| 12 | tinyhttp | 22,833 | 43.29 | 85.00 | 12.74 | 65.0 | 189 | 0 | 59% |
| 13 | hapi | 20,968 | 47.18 | 72.00 | 10.74 | 48.7 | 141 | 0 | 54% |
| 14 | express | 10,044 | 98.94 | 131.00 | 4.90 | 116.3 | 171 | 0 | 26% |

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
