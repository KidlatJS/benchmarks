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
Run on 12/06/2026, 00:58:33 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 152,957 | 158,797 | 130,904 | 147,046 | 239% |
| 2 | **kidlat** | 2.6.0 | 131,538 | 130,140 | 154,915 | 138,416 | 225% |
| 3 | hyper-express | 7.0.2 | 172,147 | 159,114 | 76,632 | 128,038 | 208% |
| 4 | 0http | 5.2.0 | 89,296 | 87,870 | 45,249 | 70,810 | 115% |
| 5 | fastify | 5.12.7 | 79,520 | 78,326 | 38,437 | 62,093 | 101% |
| 6 | node-http | 22.23.5 | 76,096 | 77,115 | 39,646 | 61,503 | 100% |
| 7 | polka | 0.5.2 | 81,314 | 75,566 | 33,974 | 59,321 | 96% |
| 8 | hono | 4.13.13 | 76,624 | 74,442 | 35,971 | 58,981 | 96% |
| 9 | h3 | 2.0.2 | 75,792 | 72,861 | 36,161 | 58,450 | 95% |
| 10 | restify | 12.0.0 | 54,742 | 53,553 | 26,733 | 42,794 | 70% |
| 11 | koa | 3.2.1 | 55,406 | 55,060 | 25,435 | 42,652 | 69% |
| 12 | hapi | 21.4.10 | 50,914 | 49,909 | 21,931 | 38,197 | 62% |
| 13 | tinyhttp | 3.0.11 | 40,338 | 39,390 | 23,785 | 33,558 | 55% |
| 14 | express | 5.3.0 | 15,899 | 16,355 | 10,556 | 14,001 | 23% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 172,147 | 5.30 | 9.00 | 22.98 | 6.1 | 71 | 0 | 226% |
| 2 | uws | 152,957 | 6.13 | 9.00 | 22.90 | 5.6 | 58 | 0 | 201% |
| 3 | **kidlat** | 131,538 | 7.15 | 11.00 | 24.71 | 6.1 | 63 | 0 | 173% |
| 4 | 0http | 89,296 | 10.70 | 17.00 | 15.93 | 11.6 | 102 | 0 | 117% |
| 5 | polka | 81,314 | 11.80 | 20.00 | 14.50 | 12.4 | 100 | 0 | 107% |
| 6 | fastify | 79,520 | 12.09 | 20.00 | 14.26 | 12.7 | 103 | 0 | 104% |
| 7 | hono | 76,624 | 12.55 | 22.00 | 12.57 | 13.2 | 105 | 0 | 101% |
| 8 | node-http | 76,096 | 12.64 | 24.00 | 14.95 | 13.3 | 106 | 0 | 100% |
| 9 | h3 | 75,792 | 12.69 | 22.00 | 13.30 | 13.3 | 107 | 0 | 100% |
| 10 | koa | 55,406 | 17.55 | 34.00 | 9.88 | 18.3 | 119 | 0 | 73% |
| 11 | restify | 54,742 | 17.77 | 33.00 | 9.87 | 18.4 | 114 | 0 | 72% |
| 12 | hapi | 50,914 | 19.14 | 37.00 | 11.36 | 20.0 | 119 | 0 | 67% |
| 13 | tinyhttp | 40,338 | 24.29 | 46.00 | 6.81 | 39.7 | 184 | 0 | 53% |
| 14 | express | 15,899 | 62.36 | 83.00 | 2.84 | 73.8 | 169 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 159,114 | 5.69 | 9.00 | 20.33 | 6.6 | 79 | 0 | 206% |
| 2 | uws | 158,797 | 5.86 | 9.00 | 22.87 | 5.6 | 59 | 0 | 206% |
| 3 | **kidlat** | 130,140 | 7.24 | 11.00 | 23.71 | 6.3 | 64 | 0 | 169% |
| 4 | 0http | 87,870 | 10.88 | 17.00 | 15.17 | 11.8 | 105 | 0 | 114% |
| 5 | fastify | 78,326 | 12.28 | 21.00 | 13.60 | 12.8 | 109 | 0 | 102% |
| 6 | node-http | 77,115 | 12.47 | 21.00 | 14.63 | 13.0 | 110 | 0 | 100% |
| 7 | polka | 75,566 | 12.74 | 24.00 | 13.04 | 13.3 | 106 | 0 | 98% |
| 8 | hono | 74,442 | 12.93 | 23.00 | 11.78 | 13.5 | 110 | 0 | 97% |
| 9 | h3 | 72,861 | 13.22 | 24.00 | 12.37 | 13.8 | 112 | 0 | 94% |
| 10 | koa | 55,060 | 17.66 | 36.00 | 9.50 | 18.3 | 128 | 0 | 71% |
| 11 | restify | 53,553 | 18.18 | 36.00 | 9.35 | 18.8 | 124 | 0 | 69% |
| 12 | hapi | 49,909 | 19.54 | 38.00 | 10.85 | 20.3 | 166 | 0 | 65% |
| 13 | tinyhttp | 39,390 | 24.89 | 48.00 | 6.42 | 40.9 | 184 | 0 | 51% |
| 14 | express | 16,355 | 60.61 | 81.00 | 2.82 | 71.6 | 168 | 0 | 21% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 154,915 | 6.07 | 9.00 | 77.12 | 6.2 | 69 | 0 | 391% |
| 2 | uws | 130,904 | 7.18 | 11.00 | 60.17 | 8.0 | 67 | 0 | 330% |
| 3 | hyper-express | 76,632 | 12.51 | 19.00 | 33.98 | 13.8 | 100 | 0 | 193% |
| 4 | 0http | 45,249 | 21.59 | 45.00 | 22.09 | 23.3 | 108 | 0 | 114% |
| 5 | node-http | 39,646 | 24.72 | 54.00 | 20.08 | 25.9 | 109 | 0 | 100% |
| 6 | fastify | 38,437 | 25.51 | 56.00 | 18.80 | 26.7 | 113 | 0 | 97% |
| 7 | h3 | 36,161 | 27.15 | 61.00 | 17.55 | 28.3 | 114 | 0 | 91% |
| 8 | hono | 35,971 | 27.30 | 58.00 | 17.05 | 28.5 | 109 | 0 | 91% |
| 9 | polka | 33,974 | 28.93 | 63.00 | 16.59 | 30.5 | 106 | 0 | 86% |
| 10 | restify | 26,733 | 36.90 | 72.00 | 13.10 | 38.3 | 114 | 0 | 67% |
| 11 | koa | 25,435 | 38.80 | 76.00 | 12.42 | 40.5 | 120 | 0 | 64% |
| 12 | tinyhttp | 23,785 | 41.54 | 84.00 | 13.27 | 61.7 | 192 | 0 | 60% |
| 13 | hapi | 21,931 | 45.07 | 79.00 | 11.23 | 46.4 | 168 | 0 | 55% |
| 14 | express | 10,556 | 94.12 | 126.00 | 5.15 | 110.3 | 178 | 0 | 27% |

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
