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
Run on 12/29/2026, 16:00:02 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6973P-C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 204,426 | 197,869 | 169,552 | 189,993 | 254% |
| 2 | **kidlat** | 2.6.0 | 174,448 | 173,549 | 206,586 | 184,245 | 247% |
| 3 | hyper-express | 7.0.2 | 220,634 | 200,502 | 91,904 | 159,603 | 214% |
| 4 | 0http | 5.2.0 | 104,264 | 103,837 | 52,487 | 82,828 | 111% |
| 5 | node-http | 22.24.0 | 94,450 | 94,075 | 46,927 | 74,708 | 100% |
| 6 | fastify | 5.12.7 | 95,736 | 95,093 | 45,756 | 74,683 | 100% |
| 7 | hono | 4.13.13 | 97,293 | 92,035 | 43,934 | 73,273 | 98% |
| 8 | polka | 0.5.2 | 93,602 | 90,957 | 42,441 | 71,225 | 95% |
| 9 | h3 | 2.0.2 | 90,006 | 89,922 | 43,707 | 70,723 | 95% |
| 10 | restify | 12.0.0 | 72,798 | 71,334 | 33,015 | 55,554 | 74% |
| 11 | koa | 3.2.1 | 67,116 | 68,107 | 29,685 | 51,387 | 69% |
| 12 | hapi | 21.4.10 | 67,482 | 62,879 | 25,741 | 47,801 | 64% |
| 13 | tinyhttp | 3.0.11 | 49,094 | 48,285 | 27,360 | 40,178 | 54% |
| 14 | express | 5.3.0 | 20,149 | 19,357 | 12,049 | 16,750 | 22% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 220,634 | 4.08 | 6.00 | 29.46 | 4.7 | 78 | 0 | 234% |
| 2 | uws | 204,426 | 4.33 | 7.00 | 30.61 | 4.1 | 57 | 0 | 216% |
| 3 | **kidlat** | 174,448 | 5.20 | 8.00 | 32.78 | 4.5 | 63 | 0 | 185% |
| 4 | 0http | 104,264 | 9.09 | 15.00 | 18.59 | 9.9 | 101 | 0 | 110% |
| 5 | hono | 97,293 | 9.78 | 17.00 | 15.96 | 10.4 | 107 | 0 | 103% |
| 6 | fastify | 95,736 | 9.95 | 16.00 | 17.16 | 10.5 | 103 | 0 | 101% |
| 7 | node-http | 94,450 | 10.09 | 16.00 | 18.56 | 10.7 | 101 | 0 | 100% |
| 8 | polka | 93,602 | 10.19 | 17.00 | 16.69 | 10.8 | 101 | 0 | 99% |
| 9 | h3 | 90,006 | 10.61 | 18.00 | 15.79 | 11.2 | 107 | 0 | 95% |
| 10 | restify | 72,798 | 13.24 | 26.00 | 13.12 | 13.9 | 114 | 0 | 77% |
| 11 | hapi | 67,482 | 14.32 | 27.00 | 15.06 | 15.1 | 134 | 0 | 71% |
| 12 | koa | 67,116 | 14.40 | 29.00 | 11.97 | 15.0 | 117 | 0 | 71% |
| 13 | tinyhttp | 49,094 | 19.87 | 37.00 | 8.29 | 32.5 | 181 | 0 | 52% |
| 14 | express | 20,149 | 49.10 | 70.00 | 3.59 | 58.3 | 180 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 200,502 | 4.45 | 7.00 | 25.62 | 5.2 | 78 | 0 | 213% |
| 2 | uws | 197,869 | 4.53 | 7.00 | 28.49 | 4.3 | 59 | 0 | 210% |
| 3 | **kidlat** | 173,549 | 5.27 | 9.00 | 31.61 | 4.7 | 64 | 0 | 184% |
| 4 | 0http | 103,837 | 9.13 | 15.00 | 17.93 | 10.0 | 105 | 0 | 110% |
| 5 | fastify | 95,093 | 10.01 | 18.00 | 16.50 | 10.6 | 109 | 0 | 101% |
| 6 | node-http | 94,075 | 10.12 | 16.00 | 17.85 | 10.7 | 106 | 0 | 100% |
| 7 | hono | 92,035 | 10.36 | 18.00 | 14.57 | 10.9 | 112 | 0 | 98% |
| 8 | polka | 90,957 | 10.49 | 17.00 | 15.70 | 11.0 | 106 | 0 | 97% |
| 9 | h3 | 89,922 | 10.62 | 19.00 | 15.26 | 11.2 | 111 | 0 | 96% |
| 10 | restify | 71,334 | 13.52 | 26.00 | 12.45 | 14.1 | 123 | 0 | 76% |
| 11 | koa | 68,107 | 14.18 | 28.00 | 11.76 | 14.8 | 125 | 0 | 72% |
| 12 | hapi | 62,879 | 15.40 | 30.00 | 13.67 | 16.3 | 150 | 0 | 67% |
| 13 | tinyhttp | 48,285 | 20.22 | 38.00 | 7.87 | 33.3 | 182 | 0 | 51% |
| 14 | express | 19,357 | 51.14 | 69.00 | 3.34 | 61.5 | 180 | 0 | 21% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 206,586 | 4.28 | 7.00 | 102.85 | 4.6 | 67 | 0 | 440% |
| 2 | uws | 169,552 | 5.43 | 9.00 | 77.94 | 6.2 | 67 | 0 | 361% |
| 3 | hyper-express | 91,904 | 10.39 | 15.00 | 40.76 | 11.5 | 101 | 0 | 196% |
| 4 | 0http | 52,487 | 18.56 | 44.00 | 25.63 | 21.2 | 163 | 0 | 112% |
| 5 | node-http | 46,927 | 20.81 | 46.00 | 23.76 | 21.8 | 109 | 0 | 100% |
| 6 | fastify | 45,756 | 21.36 | 47.00 | 22.38 | 22.3 | 111 | 0 | 98% |
| 7 | hono | 43,934 | 22.26 | 50.00 | 20.82 | 23.2 | 115 | 0 | 94% |
| 8 | h3 | 43,707 | 22.38 | 47.00 | 21.22 | 23.4 | 114 | 0 | 93% |
| 9 | polka | 42,441 | 23.06 | 50.00 | 20.72 | 24.2 | 105 | 0 | 90% |
| 10 | restify | 33,015 | 29.78 | 67.00 | 16.18 | 30.9 | 113 | 0 | 70% |
| 11 | koa | 29,685 | 33.18 | 68.00 | 14.49 | 34.7 | 122 | 0 | 63% |
| 12 | tinyhttp | 27,360 | 36.05 | 76.00 | 15.26 | 53.6 | 190 | 0 | 58% |
| 13 | hapi | 25,741 | 38.34 | 74.00 | 13.18 | 39.5 | 150 | 0 | 55% |
| 14 | express | 12,049 | 82.43 | 106.00 | 5.88 | 97.8 | 185 | 0 | 26% |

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
