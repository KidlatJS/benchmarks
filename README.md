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
Run on 01/02/2027, 04:45:31 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 212,970 | 213,869 | 177,238 | 200,605 | 271% |
| 2 | **kidlat** | 2.6.0 | 194,870 | 201,370 | 200,467 | 198,881 | 269% |
| 3 | hyper-express | 7.0.2 | 188,877 | 179,760 | 105,930 | 153,213 | 207% |
| 4 | node-http | 22.24.0 | 88,043 | 87,587 | 52,428 | 73,943 | 100% |
| 5 | fastify | 5.12.7 | 86,438 | 85,206 | 49,988 | 71,672 | 97% |
| 6 | hono | 4.13.13 | 83,008 | 83,645 | 49,201 | 69,905 | 95% |
| 7 | h3 | 2.0.2 | 84,882 | 81,203 | 49,122 | 69,698 | 94% |
| 8 | polka | 0.5.2 | 84,624 | 81,142 | 46,377 | 68,288 | 92% |
| 9 | 0http | 5.2.0 | 74,446 | 73,275 | 45,363 | 62,782 | 85% |
| 10 | restify | 12.0.0 | 69,923 | 69,328 | 38,333 | 57,064 | 77% |
| 11 | koa | 3.2.1 | 68,191 | 66,552 | 37,792 | 55,560 | 75% |
| 12 | hapi | 21.4.10 | 62,615 | 60,634 | 29,333 | 48,112 | 65% |
| 13 | tinyhttp | 3.0.11 | 49,425 | 48,365 | 31,047 | 42,024 | 57% |
| 14 | express | 5.3.0 | 22,238 | 21,981 | 15,985 | 19,844 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 212,970 | 4.12 | 6.00 | 31.89 | 4.6 | 57 | 0 | 242% |
| 2 | **kidlat** | 194,870 | 4.54 | 7.00 | 36.62 | 5.0 | 63 | 0 | 221% |
| 3 | hyper-express | 188,877 | 5.03 | 7.00 | 25.22 | 5.4 | 78 | 0 | 215% |
| 4 | node-http | 88,043 | 10.85 | 21.00 | 17.30 | 11.4 | 106 | 0 | 100% |
| 5 | fastify | 86,438 | 11.09 | 21.00 | 15.50 | 11.6 | 105 | 0 | 98% |
| 6 | h3 | 84,882 | 11.30 | 21.00 | 14.89 | 11.8 | 104 | 0 | 96% |
| 7 | polka | 84,624 | 11.32 | 22.00 | 15.09 | 11.9 | 98 | 0 | 96% |
| 8 | hono | 83,008 | 11.57 | 24.00 | 13.62 | 12.1 | 106 | 0 | 94% |
| 9 | 0http | 74,446 | 12.94 | 26.00 | 13.28 | 17.3 | 152 | 0 | 85% |
| 10 | restify | 69,923 | 13.78 | 27.00 | 12.60 | 14.4 | 118 | 0 | 79% |
| 11 | koa | 68,191 | 14.14 | 28.00 | 12.16 | 14.8 | 116 | 0 | 77% |
| 12 | hapi | 62,615 | 15.48 | 31.00 | 13.97 | 16.2 | 126 | 0 | 71% |
| 13 | tinyhttp | 49,425 | 19.74 | 40.00 | 8.34 | 30.8 | 190 | 0 | 56% |
| 14 | express | 22,238 | 44.45 | 82.00 | 3.97 | 52.6 | 190 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 213,869 | 4.08 | 6.00 | 30.80 | 4.6 | 59 | 0 | 244% |
| 2 | **kidlat** | 201,370 | 4.29 | 7.00 | 36.68 | 4.9 | 63 | 0 | 230% |
| 3 | hyper-express | 179,760 | 5.12 | 7.00 | 22.97 | 5.7 | 78 | 0 | 205% |
| 4 | node-http | 87,587 | 10.91 | 22.00 | 16.62 | 11.4 | 111 | 0 | 100% |
| 5 | fastify | 85,206 | 11.26 | 22.00 | 14.79 | 11.8 | 110 | 0 | 97% |
| 6 | hono | 83,645 | 11.47 | 22.00 | 13.24 | 12.0 | 111 | 0 | 95% |
| 7 | h3 | 81,203 | 11.80 | 23.00 | 13.78 | 12.3 | 109 | 0 | 93% |
| 8 | polka | 81,142 | 11.81 | 23.00 | 14.01 | 12.4 | 104 | 0 | 93% |
| 9 | 0http | 73,275 | 13.14 | 27.00 | 12.65 | 17.4 | 152 | 0 | 84% |
| 10 | restify | 69,328 | 13.90 | 28.00 | 12.10 | 14.5 | 129 | 0 | 79% |
| 11 | koa | 66,552 | 14.53 | 29.00 | 11.49 | 15.1 | 125 | 0 | 76% |
| 12 | hapi | 60,634 | 15.99 | 32.00 | 13.18 | 16.7 | 138 | 0 | 69% |
| 13 | tinyhttp | 48,365 | 20.18 | 40.00 | 7.89 | 31.9 | 191 | 0 | 55% |
| 14 | express | 21,981 | 44.97 | 82.00 | 3.79 | 53.1 | 193 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 200,467 | 4.35 | 6.00 | 99.80 | 4.9 | 68 | 0 | 382% |
| 2 | uws | 177,238 | 5.18 | 8.00 | 81.48 | 5.8 | 67 | 0 | 338% |
| 3 | hyper-express | 105,930 | 8.89 | 12.00 | 46.98 | 9.7 | 98 | 0 | 202% |
| 4 | node-http | 52,428 | 18.57 | 41.00 | 26.55 | 19.3 | 109 | 0 | 100% |
| 5 | fastify | 49,988 | 19.52 | 43.00 | 24.46 | 20.3 | 111 | 0 | 95% |
| 6 | hono | 49,201 | 19.81 | 44.00 | 23.32 | 20.6 | 112 | 0 | 94% |
| 7 | h3 | 49,122 | 19.84 | 45.00 | 23.84 | 20.6 | 117 | 0 | 94% |
| 8 | polka | 46,377 | 21.05 | 48.00 | 22.64 | 22.0 | 106 | 0 | 88% |
| 9 | 0http | 45,363 | 21.54 | 46.00 | 22.15 | 29.2 | 175 | 0 | 87% |
| 10 | restify | 38,333 | 25.59 | 60.00 | 18.79 | 26.5 | 115 | 0 | 73% |
| 11 | koa | 37,792 | 25.99 | 59.00 | 18.45 | 26.9 | 114 | 0 | 72% |
| 12 | tinyhttp | 31,047 | 31.70 | 70.00 | 17.32 | 46.5 | 196 | 0 | 59% |
| 13 | hapi | 29,333 | 33.58 | 70.00 | 15.02 | 34.7 | 139 | 0 | 56% |
| 14 | express | 15,985 | 62.01 | 88.00 | 7.81 | 73.0 | 195 | 0 | 30% |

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
