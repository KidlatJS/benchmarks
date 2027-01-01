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
Run on 01/01/2027, 20:27:48 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 211,629 | 212,621 | 177,222 | 199,787 | 272% |
| 2 | **kidlat** | 2.6.0 | 196,893 | 195,610 | 200,803 | 197,756 | 270% |
| 3 | hyper-express | 7.0.2 | 192,221 | 183,536 | 106,294 | 155,362 | 212% |
| 4 | node-http | 22.24.0 | 87,563 | 85,914 | 52,393 | 73,319 | 100% |
| 5 | fastify | 5.12.7 | 86,038 | 84,115 | 51,472 | 71,953 | 98% |
| 6 | hono | 4.13.13 | 85,370 | 84,262 | 48,780 | 70,533 | 96% |
| 7 | h3 | 2.0.2 | 83,978 | 81,434 | 49,628 | 69,753 | 95% |
| 8 | polka | 0.5.2 | 86,438 | 84,576 | 45,860 | 69,470 | 95% |
| 9 | 0http | 5.2.0 | 76,573 | 74,683 | 45,878 | 64,018 | 87% |
| 10 | restify | 12.0.0 | 70,250 | 70,711 | 39,190 | 57,957 | 79% |
| 11 | koa | 3.2.1 | 65,390 | 66,618 | 36,962 | 54,403 | 74% |
| 12 | hapi | 21.4.10 | 64,581 | 63,491 | 30,987 | 50,273 | 69% |
| 13 | tinyhttp | 3.0.11 | 50,614 | 50,177 | 32,860 | 43,700 | 60% |
| 14 | express | 5.3.0 | 22,377 | 22,064 | 16,272 | 20,028 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 211,629 | 4.15 | 6.00 | 31.68 | 4.6 | 57 | 0 | 242% |
| 2 | **kidlat** | 196,893 | 4.48 | 7.00 | 37.00 | 4.9 | 63 | 0 | 225% |
| 3 | hyper-express | 192,221 | 4.97 | 6.00 | 25.67 | 5.3 | 78 | 0 | 220% |
| 4 | node-http | 87,563 | 10.92 | 21.00 | 17.20 | 11.5 | 103 | 0 | 100% |
| 5 | polka | 86,438 | 11.10 | 21.00 | 15.42 | 11.6 | 102 | 0 | 99% |
| 6 | fastify | 86,038 | 11.13 | 22.00 | 15.43 | 11.7 | 104 | 0 | 98% |
| 7 | hono | 85,370 | 11.20 | 23.00 | 14.00 | 11.8 | 106 | 0 | 97% |
| 8 | h3 | 83,978 | 11.42 | 22.00 | 14.74 | 12.0 | 105 | 0 | 96% |
| 9 | 0http | 76,573 | 12.61 | 26.00 | 13.66 | 16.7 | 158 | 0 | 87% |
| 10 | restify | 70,250 | 13.72 | 27.00 | 12.66 | 14.3 | 113 | 0 | 80% |
| 11 | koa | 65,390 | 14.82 | 30.00 | 11.66 | 15.4 | 114 | 0 | 75% |
| 12 | hapi | 64,581 | 15.00 | 30.00 | 14.41 | 15.7 | 142 | 0 | 74% |
| 13 | tinyhttp | 50,614 | 19.27 | 39.00 | 8.54 | 30.0 | 191 | 0 | 58% |
| 14 | express | 22,377 | 44.17 | 82.00 | 3.99 | 52.4 | 195 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 212,621 | 4.08 | 6.00 | 30.62 | 4.6 | 59 | 0 | 247% |
| 2 | **kidlat** | 195,610 | 4.66 | 7.00 | 35.63 | 4.9 | 64 | 0 | 228% |
| 3 | hyper-express | 183,536 | 5.11 | 7.00 | 23.46 | 5.6 | 78 | 0 | 214% |
| 4 | node-http | 85,914 | 11.14 | 23.00 | 16.31 | 11.7 | 108 | 0 | 100% |
| 5 | polka | 84,576 | 11.34 | 22.00 | 14.60 | 11.9 | 107 | 0 | 98% |
| 6 | hono | 84,262 | 11.37 | 22.00 | 13.34 | 11.9 | 111 | 0 | 98% |
| 7 | fastify | 84,115 | 11.40 | 23.00 | 14.60 | 11.9 | 109 | 0 | 98% |
| 8 | h3 | 81,434 | 11.75 | 23.00 | 13.82 | 12.3 | 110 | 0 | 95% |
| 9 | 0http | 74,683 | 12.89 | 26.00 | 12.89 | 17.1 | 157 | 0 | 87% |
| 10 | restify | 70,711 | 13.62 | 26.00 | 12.34 | 14.2 | 124 | 0 | 82% |
| 11 | koa | 66,618 | 14.53 | 28.00 | 11.50 | 15.1 | 123 | 0 | 78% |
| 12 | hapi | 63,491 | 15.25 | 30.00 | 13.81 | 16.0 | 142 | 0 | 74% |
| 13 | tinyhttp | 50,177 | 19.43 | 39.00 | 8.18 | 30.8 | 191 | 0 | 58% |
| 14 | express | 22,064 | 44.80 | 82.00 | 3.81 | 53.2 | 195 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 200,803 | 4.33 | 6.00 | 99.97 | 4.9 | 68 | 0 | 383% |
| 2 | uws | 177,222 | 5.15 | 7.00 | 81.46 | 5.8 | 67 | 0 | 338% |
| 3 | hyper-express | 106,294 | 8.82 | 12.00 | 47.14 | 9.7 | 100 | 0 | 203% |
| 4 | node-http | 52,393 | 18.58 | 41.00 | 26.53 | 19.3 | 107 | 0 | 100% |
| 5 | fastify | 51,472 | 18.94 | 43.00 | 25.18 | 19.7 | 112 | 0 | 98% |
| 6 | h3 | 49,628 | 19.62 | 45.00 | 24.09 | 20.4 | 116 | 0 | 95% |
| 7 | hono | 48,780 | 20.00 | 45.00 | 23.12 | 20.8 | 113 | 0 | 93% |
| 8 | 0http | 45,878 | 21.30 | 44.00 | 22.40 | 28.7 | 168 | 0 | 88% |
| 9 | polka | 45,860 | 21.31 | 49.00 | 22.39 | 22.4 | 106 | 0 | 88% |
| 10 | restify | 39,190 | 24.99 | 57.00 | 19.21 | 25.9 | 117 | 0 | 75% |
| 11 | koa | 36,962 | 26.50 | 61.00 | 18.05 | 27.5 | 115 | 0 | 71% |
| 12 | tinyhttp | 32,860 | 29.93 | 65.00 | 18.33 | 44.0 | 204 | 0 | 63% |
| 13 | hapi | 30,987 | 31.76 | 69.00 | 15.87 | 32.7 | 143 | 0 | 59% |
| 14 | express | 16,272 | 60.92 | 81.00 | 7.95 | 71.6 | 196 | 0 | 31% |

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
