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
Run on 12/21/2026, 22:48:22 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 142,035 | 139,942 | 148,233 | 143,360 | 276% |
| 2 | uws | 20.71.0 | 141,066 | 145,583 | 130,855 | 139,030 | 267% |
| 3 | hyper-express | 7.0.2 | 145,545 | 139,690 | 73,445 | 114,299 | 220% |
| 4 | 0http | 5.2.0 | 69,489 | 72,006 | 36,163 | 56,561 | 109% |
| 5 | node-http | 22.24.0 | 66,339 | 65,331 | 32,394 | 51,974 | 100% |
| 6 | fastify | 5.12.7 | 66,715 | 66,674 | 30,011 | 51,108 | 98% |
| 7 | polka | 0.5.2 | 67,260 | 64,748 | 27,145 | 49,079 | 94% |
| 8 | h3 | 2.0.2 | 64,459 | 61,444 | 29,368 | 48,814 | 94% |
| 9 | hono | 4.13.13 | 60,910 | 63,348 | 27,042 | 47,078 | 91% |
| 10 | restify | 12.0.0 | 50,269 | 49,658 | 21,912 | 37,960 | 73% |
| 11 | koa | 3.2.1 | 48,437 | 47,826 | 19,072 | 35,352 | 68% |
| 12 | tinyhttp | 3.0.11 | 35,704 | 35,035 | 19,064 | 28,783 | 55% |
| 13 | hapi | 21.4.10 | 38,414 | 37,550 | 13,427 | 26,855 | 52% |
| 14 | express | 5.3.0 | 15,695 | 15,751 | 8,976 | 13,043 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 145,545 | 6.31 | 11.00 | 19.43 | 7.0 | 70 | 0 | 219% |
| 2 | **kidlat** | 142,035 | 6.44 | 9.00 | 26.68 | 6.7 | 63 | 0 | 214% |
| 3 | uws | 141,066 | 6.62 | 9.00 | 21.12 | 6.7 | 57 | 0 | 213% |
| 4 | 0http | 69,489 | 13.89 | 26.00 | 12.39 | 14.7 | 103 | 0 | 105% |
| 5 | polka | 67,260 | 14.36 | 28.00 | 11.99 | 15.0 | 101 | 0 | 101% |
| 6 | fastify | 66,715 | 14.48 | 29.00 | 11.96 | 15.1 | 107 | 0 | 101% |
| 7 | node-http | 66,339 | 14.55 | 27.00 | 13.03 | 15.2 | 105 | 0 | 100% |
| 8 | h3 | 64,459 | 15.01 | 30.00 | 11.31 | 15.6 | 106 | 0 | 97% |
| 9 | hono | 60,910 | 15.91 | 33.00 | 9.99 | 16.5 | 102 | 0 | 92% |
| 10 | restify | 50,269 | 19.40 | 39.00 | 9.06 | 20.0 | 113 | 0 | 76% |
| 11 | koa | 48,437 | 20.15 | 43.00 | 8.64 | 20.8 | 116 | 0 | 73% |
| 12 | hapi | 38,414 | 25.52 | 54.00 | 8.57 | 26.4 | 117 | 0 | 58% |
| 13 | tinyhttp | 35,704 | 27.52 | 57.00 | 6.03 | 40.5 | 182 | 0 | 54% |
| 14 | express | 15,695 | 63.17 | 86.00 | 2.80 | 75.1 | 160 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 145,583 | 6.29 | 10.00 | 20.97 | 6.5 | 59 | 0 | 223% |
| 2 | **kidlat** | 139,942 | 6.64 | 10.00 | 25.49 | 6.7 | 63 | 0 | 214% |
| 3 | hyper-express | 139,690 | 6.53 | 12.00 | 17.85 | 7.3 | 78 | 0 | 214% |
| 4 | 0http | 72,006 | 13.41 | 25.00 | 12.43 | 14.1 | 108 | 0 | 110% |
| 5 | fastify | 66,674 | 14.48 | 28.00 | 11.57 | 15.1 | 113 | 0 | 102% |
| 6 | node-http | 65,331 | 14.79 | 30.00 | 12.40 | 15.4 | 110 | 0 | 100% |
| 7 | polka | 64,748 | 14.94 | 29.00 | 11.18 | 15.5 | 108 | 0 | 99% |
| 8 | hono | 63,348 | 15.29 | 30.00 | 10.03 | 15.9 | 108 | 0 | 97% |
| 9 | h3 | 61,444 | 15.77 | 30.00 | 10.43 | 16.3 | 112 | 0 | 94% |
| 10 | restify | 49,658 | 19.64 | 41.00 | 8.67 | 20.2 | 124 | 0 | 76% |
| 11 | koa | 47,826 | 20.41 | 44.00 | 8.26 | 21.0 | 125 | 0 | 73% |
| 12 | hapi | 37,550 | 26.13 | 52.00 | 8.16 | 27.0 | 137 | 0 | 57% |
| 13 | tinyhttp | 35,035 | 28.03 | 57.00 | 5.71 | 42.0 | 182 | 0 | 54% |
| 14 | express | 15,751 | 62.95 | 86.00 | 2.72 | 75.2 | 160 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 148,233 | 6.30 | 11.00 | 73.79 | 6.6 | 67 | 0 | 458% |
| 2 | uws | 130,855 | 7.26 | 13.00 | 60.16 | 7.8 | 67 | 0 | 404% |
| 3 | hyper-express | 73,445 | 13.13 | 22.00 | 32.57 | 14.0 | 101 | 0 | 227% |
| 4 | 0http | 36,163 | 27.15 | 60.00 | 17.66 | 28.7 | 105 | 0 | 112% |
| 5 | node-http | 32,394 | 30.37 | 63.00 | 16.40 | 31.4 | 109 | 0 | 100% |
| 6 | fastify | 30,011 | 32.82 | 67.00 | 14.68 | 33.8 | 114 | 0 | 93% |
| 7 | h3 | 29,368 | 33.54 | 68.00 | 14.26 | 34.7 | 118 | 0 | 91% |
| 8 | polka | 27,145 | 36.34 | 74.00 | 13.25 | 37.7 | 105 | 0 | 84% |
| 9 | hono | 27,042 | 36.47 | 74.00 | 12.82 | 37.5 | 114 | 0 | 83% |
| 10 | restify | 21,912 | 45.13 | 79.00 | 10.74 | 46.4 | 119 | 0 | 68% |
| 11 | koa | 19,072 | 51.90 | 87.00 | 9.31 | 53.4 | 114 | 0 | 59% |
| 12 | tinyhttp | 19,064 | 51.93 | 81.00 | 10.64 | 70.8 | 185 | 0 | 59% |
| 13 | hapi | 13,427 | 73.92 | 108.00 | 6.88 | 75.3 | 138 | 0 | 41% |
| 14 | express | 8,976 | 110.79 | 149.00 | 4.38 | 127.6 | 160 | 0 | 28% |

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
