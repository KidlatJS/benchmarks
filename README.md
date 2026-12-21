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
Run on 12/21/2026, 13:01:36 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 101,870 | 98,044 | 106,538 | 102,091 | 317% |
| 2 | uws | 20.71.0 | 99,309 | 103,925 | 85,900 | 96,065 | 298% |
| 3 | hyper-express | 7.0.2 | 108,074 | 98,814 | 44,082 | 77,792 | 241% |
| 4 | node-http | 22.24.0 | 43,376 | 43,067 | 17,897 | 32,215 | 100% |
| 5 | 0http | 5.2.0 | 43,056 | 41,252 | 18,567 | 32,068 | 100% |
| 6 | fastify | 5.12.7 | 43,014 | 41,553 | 17,043 | 31,231 | 97% |
| 7 | polka | 0.5.2 | 44,351 | 41,518 | 15,647 | 30,657 | 95% |
| 8 | h3 | 2.0.2 | 41,704 | 38,984 | 16,669 | 30,037 | 93% |
| 9 | hono | 4.13.13 | 40,800 | 39,614 | 15,684 | 29,376 | 91% |
| 10 | restify | 12.0.0 | 31,303 | 30,868 | 12,193 | 22,755 | 71% |
| 11 | koa | 3.2.1 | 29,685 | 28,838 | 10,368 | 20,705 | 64% |
| 12 | hapi | 21.4.10 | 28,644 | 28,572 | 9,012 | 19,465 | 60% |
| 13 | tinyhttp | 3.0.11 | 22,338 | 22,033 | 11,632 | 17,889 | 56% |
| 14 | express | 5.3.0 | 10,676 | 10,651 | 5,878 | 8,743 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 108,074 | 8.75 | 15.00 | 14.43 | 9.4 | 70 | 0 | 249% |
| 2 | **kidlat** | 101,870 | 9.44 | 18.00 | 19.14 | 9.5 | 63 | 0 | 235% |
| 3 | uws | 99,309 | 9.52 | 15.00 | 14.87 | 9.1 | 57 | 0 | 229% |
| 4 | polka | 44,351 | 22.05 | 37.00 | 7.91 | 22.7 | 101 | 0 | 102% |
| 5 | node-http | 43,376 | 22.56 | 49.00 | 8.52 | 23.2 | 101 | 0 | 100% |
| 6 | 0http | 43,056 | 22.73 | 51.00 | 7.68 | 29.8 | 144 | 0 | 99% |
| 7 | fastify | 43,014 | 22.74 | 43.00 | 7.71 | 23.4 | 107 | 0 | 99% |
| 8 | h3 | 41,704 | 23.49 | 42.00 | 7.32 | 24.1 | 107 | 0 | 96% |
| 9 | hono | 40,800 | 24.00 | 47.00 | 6.69 | 24.6 | 103 | 0 | 94% |
| 10 | restify | 31,303 | 31.44 | 62.00 | 5.64 | 32.2 | 113 | 0 | 72% |
| 11 | koa | 29,685 | 33.18 | 60.00 | 5.29 | 34.0 | 115 | 0 | 68% |
| 12 | hapi | 28,644 | 34.40 | 68.00 | 6.39 | 35.4 | 119 | 0 | 66% |
| 13 | tinyhttp | 22,338 | 44.24 | 89.00 | 3.77 | 61.1 | 181 | 0 | 51% |
| 14 | express | 10,676 | 93.09 | 137.00 | 1.90 | 106.5 | 140 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 103,925 | 9.17 | 13.00 | 14.96 | 8.8 | 58 | 0 | 241% |
| 2 | hyper-express | 98,814 | 9.57 | 19.00 | 12.63 | 10.3 | 78 | 0 | 229% |
| 3 | **kidlat** | 98,044 | 9.70 | 17.00 | 17.86 | 9.7 | 64 | 0 | 228% |
| 4 | node-http | 43,067 | 22.71 | 39.00 | 8.17 | 23.3 | 106 | 0 | 100% |
| 5 | fastify | 41,553 | 23.56 | 44.00 | 7.21 | 24.2 | 112 | 0 | 96% |
| 6 | polka | 41,518 | 23.60 | 41.00 | 7.17 | 24.2 | 107 | 0 | 96% |
| 7 | 0http | 41,252 | 23.74 | 55.00 | 7.12 | 30.9 | 146 | 0 | 96% |
| 8 | hono | 39,614 | 24.74 | 55.00 | 6.27 | 25.3 | 108 | 0 | 92% |
| 9 | h3 | 38,984 | 25.14 | 52.00 | 6.62 | 25.7 | 111 | 0 | 91% |
| 10 | restify | 30,868 | 31.89 | 62.00 | 5.39 | 32.6 | 124 | 0 | 72% |
| 11 | koa | 28,838 | 34.17 | 61.00 | 4.98 | 34.8 | 124 | 0 | 67% |
| 12 | hapi | 28,572 | 34.49 | 63.00 | 6.21 | 35.4 | 139 | 0 | 66% |
| 13 | tinyhttp | 22,033 | 44.87 | 86.00 | 3.59 | 61.5 | 181 | 0 | 51% |
| 14 | express | 10,651 | 93.30 | 138.00 | 1.84 | 106.4 | 139 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 106,538 | 8.87 | 17.00 | 53.03 | 9.2 | 64 | 0 | 595% |
| 2 | uws | 85,900 | 11.08 | 23.00 | 39.48 | 11.9 | 67 | 0 | 480% |
| 3 | hyper-express | 44,082 | 22.24 | 36.00 | 19.55 | 23.2 | 99 | 0 | 246% |
| 4 | 0http | 18,567 | 53.34 | 113.00 | 9.07 | 66.0 | 161 | 0 | 104% |
| 5 | node-http | 17,897 | 55.34 | 82.00 | 9.06 | 56.6 | 106 | 0 | 100% |
| 6 | fastify | 17,043 | 58.14 | 95.00 | 8.34 | 59.4 | 107 | 0 | 95% |
| 7 | h3 | 16,669 | 59.47 | 94.00 | 8.09 | 60.8 | 104 | 0 | 93% |
| 8 | hono | 15,684 | 63.22 | 96.00 | 7.43 | 64.7 | 109 | 0 | 88% |
| 9 | polka | 15,647 | 63.38 | 91.00 | 7.64 | 65.0 | 102 | 0 | 87% |
| 10 | restify | 12,193 | 81.45 | 126.00 | 5.98 | 83.2 | 112 | 0 | 68% |
| 11 | tinyhttp | 11,632 | 85.40 | 116.00 | 6.49 | 106.0 | 184 | 0 | 65% |
| 12 | koa | 10,368 | 95.85 | 132.00 | 5.06 | 98.0 | 114 | 0 | 58% |
| 13 | hapi | 9,012 | 110.31 | 151.00 | 4.61 | 112.2 | 141 | 0 | 50% |
| 14 | express | 5,878 | 169.21 | 211.00 | 2.87 | 188.6 | 152 | 0 | 33% |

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
