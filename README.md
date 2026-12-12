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
Run on 12/12/2026, 18:56:36 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 196,592 | 206,029 | 199,590 | 200,699 | 273% |
| 2 | uws | 20.71.0 | 208,058 | 199,043 | 167,862 | 190,851 | 260% |
| 3 | hyper-express | 7.0.2 | 186,813 | 178,938 | 106,920 | 152,894 | 208% |
| 4 | node-http | 22.23.5 | 88,640 | 88,944 | 50,345 | 73,491 | 100% |
| 5 | fastify | 5.12.7 | 82,696 | 83,973 | 51,110 | 70,802 | 96% |
| 6 | polka | 0.5.2 | 88,485 | 85,742 | 46,274 | 70,545 | 96% |
| 7 | h3 | 2.0.2 | 84,306 | 83,310 | 49,774 | 70,446 | 96% |
| 8 | hono | 4.13.13 | 85,490 | 82,242 | 48,130 | 69,685 | 95% |
| 9 | 0http | 5.2.0 | 74,024 | 74,414 | 44,825 | 62,736 | 85% |
| 10 | restify | 12.0.0 | 70,885 | 68,028 | 38,453 | 57,024 | 78% |
| 11 | koa | 3.2.1 | 65,386 | 63,556 | 35,884 | 53,029 | 72% |
| 12 | hapi | 21.4.10 | 51,673 | 51,082 | 30,368 | 43,117 | 59% |
| 13 | tinyhttp | 3.0.11 | 47,718 | 50,090 | 32,311 | 42,585 | 58% |
| 14 | express | 5.3.0 | 22,097 | 21,750 | 15,365 | 19,473 | 26% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 208,058 | 4.18 | 6.00 | 31.15 | 4.7 | 58 | 0 | 235% |
| 2 | **kidlat** | 196,592 | 4.56 | 7.00 | 36.94 | 4.9 | 64 | 0 | 222% |
| 3 | hyper-express | 186,813 | 5.04 | 7.00 | 24.94 | 5.5 | 71 | 0 | 211% |
| 4 | node-http | 88,640 | 10.79 | 21.00 | 17.41 | 11.3 | 104 | 0 | 100% |
| 5 | polka | 88,485 | 10.78 | 21.00 | 15.78 | 11.4 | 102 | 0 | 100% |
| 6 | hono | 85,490 | 11.19 | 22.00 | 14.02 | 11.8 | 106 | 0 | 96% |
| 7 | h3 | 84,306 | 11.36 | 22.00 | 14.79 | 11.9 | 109 | 0 | 95% |
| 8 | fastify | 82,696 | 11.57 | 21.00 | 14.83 | 12.2 | 108 | 0 | 93% |
| 9 | 0http | 74,024 | 13.02 | 27.00 | 13.20 | 17.6 | 157 | 0 | 84% |
| 10 | restify | 70,885 | 13.61 | 27.00 | 12.78 | 14.2 | 114 | 0 | 80% |
| 11 | koa | 65,386 | 14.79 | 29.00 | 11.66 | 15.4 | 116 | 0 | 74% |
| 12 | hapi | 51,673 | 18.86 | 42.00 | 11.53 | 19.7 | 118 | 0 | 58% |
| 13 | tinyhttp | 47,718 | 20.45 | 42.00 | 8.06 | 32.3 | 191 | 0 | 54% |
| 14 | express | 22,097 | 44.74 | 82.00 | 3.94 | 53.3 | 195 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 206,029 | 4.17 | 7.00 | 37.53 | 4.7 | 64 | 0 | 232% |
| 2 | uws | 199,043 | 4.47 | 6.00 | 28.66 | 4.9 | 59 | 0 | 224% |
| 3 | hyper-express | 178,938 | 5.14 | 7.00 | 22.87 | 5.7 | 79 | 0 | 201% |
| 4 | node-http | 88,944 | 10.76 | 20.00 | 16.88 | 11.3 | 109 | 0 | 100% |
| 5 | polka | 85,742 | 11.18 | 22.00 | 14.80 | 11.7 | 108 | 0 | 96% |
| 6 | fastify | 83,973 | 11.40 | 21.00 | 14.57 | 12.0 | 114 | 0 | 94% |
| 7 | h3 | 83,310 | 11.52 | 22.00 | 14.14 | 12.0 | 113 | 0 | 94% |
| 8 | hono | 82,242 | 11.67 | 24.00 | 13.02 | 12.2 | 110 | 0 | 92% |
| 9 | 0http | 74,414 | 12.93 | 27.00 | 12.85 | 17.3 | 158 | 0 | 84% |
| 10 | restify | 68,028 | 14.20 | 28.00 | 11.87 | 14.8 | 124 | 0 | 76% |
| 11 | koa | 63,556 | 15.24 | 30.00 | 10.97 | 15.8 | 125 | 0 | 71% |
| 12 | hapi | 51,082 | 19.08 | 40.00 | 11.11 | 19.9 | 118 | 0 | 57% |
| 13 | tinyhttp | 50,090 | 19.46 | 40.00 | 8.17 | 30.6 | 191 | 0 | 56% |
| 14 | express | 21,750 | 45.46 | 81.00 | 3.75 | 54.3 | 195 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 199,590 | 4.44 | 6.00 | 99.35 | 4.9 | 69 | 0 | 396% |
| 2 | uws | 167,862 | 5.38 | 8.00 | 77.16 | 6.2 | 68 | 0 | 333% |
| 3 | hyper-express | 106,920 | 8.77 | 12.00 | 47.41 | 9.7 | 100 | 0 | 212% |
| 4 | fastify | 51,110 | 19.07 | 43.00 | 25.00 | 19.9 | 113 | 0 | 102% |
| 5 | node-http | 50,345 | 19.37 | 42.00 | 25.49 | 20.3 | 110 | 0 | 100% |
| 6 | h3 | 49,774 | 19.59 | 45.00 | 24.16 | 20.3 | 113 | 0 | 99% |
| 7 | hono | 48,130 | 20.27 | 48.00 | 22.81 | 21.1 | 117 | 0 | 96% |
| 8 | polka | 46,274 | 21.12 | 49.00 | 22.59 | 22.3 | 103 | 0 | 92% |
| 9 | 0http | 44,825 | 21.81 | 47.00 | 21.89 | 29.7 | 175 | 0 | 89% |
| 10 | restify | 38,453 | 25.50 | 59.00 | 18.85 | 26.5 | 115 | 0 | 76% |
| 11 | koa | 35,884 | 27.34 | 65.00 | 17.52 | 28.4 | 119 | 0 | 71% |
| 12 | tinyhttp | 32,311 | 30.45 | 67.00 | 18.03 | 44.9 | 196 | 0 | 64% |
| 13 | hapi | 30,368 | 32.43 | 61.00 | 15.55 | 33.4 | 142 | 0 | 60% |
| 14 | express | 15,365 | 64.54 | 90.00 | 7.50 | 77.2 | 196 | 0 | 31% |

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
