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
Run on 12/10/2026, 17:20:03 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 105,349 | 101,381 | 111,336 | 105,943 | 331% |
| 2 | uws | 20.71.0 | 101,899 | 108,563 | 87,802 | 99,034 | 310% |
| 3 | hyper-express | 7.0.2 | 104,467 | 100,808 | 42,923 | 76,746 | 240% |
| 4 | 0http | 5.2.0 | 53,172 | 50,898 | 20,836 | 38,347 | 120% |
| 5 | node-http | 22.23.5 | 42,165 | 42,997 | 18,068 | 31,997 | 100% |
| 6 | fastify | 5.12.7 | 43,464 | 43,324 | 17,019 | 31,763 | 99% |
| 7 | polka | 0.5.2 | 44,574 | 41,940 | 15,118 | 30,460 | 95% |
| 8 | h3 | 2.0.2 | 42,530 | 40,674 | 16,271 | 30,419 | 95% |
| 9 | hono | 4.13.13 | 42,498 | 40,367 | 16,214 | 30,299 | 95% |
| 10 | restify | 12.0.0 | 32,930 | 32,123 | 12,041 | 23,354 | 73% |
| 11 | koa | 3.2.1 | 30,571 | 30,388 | 10,573 | 21,416 | 67% |
| 12 | hapi | 21.4.10 | 30,483 | 29,503 | 9,234 | 20,250 | 63% |
| 13 | tinyhttp | 3.0.11 | 23,188 | 22,505 | 11,681 | 18,267 | 57% |
| 14 | express | 5.3.0 | 11,363 | 11,049 | 5,916 | 9,056 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 105,349 | 9.14 | 14.00 | 19.79 | 9.2 | 63 | 0 | 250% |
| 2 | hyper-express | 104,467 | 9.04 | 18.00 | 13.95 | 9.7 | 71 | 0 | 248% |
| 3 | uws | 101,899 | 9.36 | 15.00 | 15.26 | 8.8 | 58 | 0 | 242% |
| 4 | 0http | 53,172 | 18.31 | 32.00 | 9.48 | 19.1 | 104 | 0 | 126% |
| 5 | polka | 44,574 | 21.94 | 43.00 | 7.95 | 22.6 | 102 | 0 | 106% |
| 6 | fastify | 43,464 | 22.51 | 46.00 | 7.79 | 23.1 | 104 | 0 | 103% |
| 7 | h3 | 42,530 | 23.00 | 47.00 | 7.46 | 23.6 | 107 | 0 | 101% |
| 8 | hono | 42,498 | 23.02 | 44.00 | 6.97 | 23.7 | 103 | 0 | 101% |
| 9 | node-http | 42,165 | 23.21 | 48.00 | 8.28 | 23.8 | 105 | 0 | 100% |
| 10 | restify | 32,930 | 29.86 | 58.00 | 5.93 | 30.6 | 115 | 0 | 78% |
| 11 | koa | 30,571 | 32.21 | 63.00 | 5.45 | 32.9 | 118 | 0 | 73% |
| 12 | hapi | 30,483 | 32.30 | 64.00 | 6.80 | 33.2 | 120 | 0 | 72% |
| 13 | tinyhttp | 23,188 | 42.62 | 87.00 | 3.91 | 58.3 | 173 | 0 | 55% |
| 14 | express | 11,363 | 87.40 | 121.00 | 2.03 | 99.3 | 139 | 0 | 27% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 108,563 | 8.74 | 13.00 | 15.63 | 8.5 | 58 | 0 | 252% |
| 2 | **kidlat** | 101,381 | 9.42 | 16.00 | 18.47 | 9.4 | 64 | 0 | 236% |
| 3 | hyper-express | 100,808 | 9.47 | 19.00 | 12.88 | 10.1 | 79 | 0 | 234% |
| 4 | 0http | 50,898 | 19.16 | 39.00 | 8.79 | 20.1 | 108 | 0 | 118% |
| 5 | fastify | 43,324 | 22.58 | 44.00 | 7.52 | 23.2 | 110 | 0 | 101% |
| 6 | node-http | 42,997 | 22.75 | 45.00 | 8.16 | 23.3 | 110 | 0 | 100% |
| 7 | polka | 41,940 | 23.33 | 50.00 | 7.24 | 23.9 | 108 | 0 | 98% |
| 8 | h3 | 40,674 | 24.09 | 45.00 | 6.90 | 24.7 | 112 | 0 | 95% |
| 9 | hono | 40,367 | 24.27 | 52.00 | 6.39 | 24.9 | 108 | 0 | 94% |
| 10 | restify | 32,123 | 30.63 | 62.00 | 5.61 | 31.3 | 125 | 0 | 75% |
| 11 | koa | 30,388 | 32.40 | 60.00 | 5.25 | 33.1 | 127 | 0 | 71% |
| 12 | hapi | 29,503 | 33.38 | 63.00 | 6.42 | 34.3 | 142 | 0 | 69% |
| 13 | tinyhttp | 22,505 | 43.92 | 86.00 | 3.67 | 60.0 | 173 | 0 | 52% |
| 14 | express | 11,049 | 89.91 | 122.00 | 1.91 | 101.1 | 162 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 111,336 | 8.44 | 13.00 | 55.43 | 8.8 | 65 | 0 | 616% |
| 2 | uws | 87,802 | 10.81 | 22.00 | 40.36 | 11.7 | 68 | 0 | 486% |
| 3 | hyper-express | 42,923 | 22.82 | 36.00 | 19.04 | 23.7 | 98 | 0 | 238% |
| 4 | 0http | 20,836 | 47.47 | 97.00 | 10.17 | 49.3 | 112 | 0 | 115% |
| 5 | node-http | 18,068 | 54.80 | 91.00 | 9.15 | 55.9 | 107 | 0 | 100% |
| 6 | fastify | 17,019 | 58.22 | 85.00 | 8.33 | 59.6 | 110 | 0 | 94% |
| 7 | h3 | 16,271 | 60.91 | 96.00 | 7.90 | 62.2 | 116 | 0 | 90% |
| 8 | hono | 16,214 | 61.12 | 92.00 | 7.68 | 62.4 | 111 | 0 | 90% |
| 9 | polka | 15,118 | 65.61 | 92.00 | 7.38 | 67.4 | 104 | 0 | 84% |
| 10 | restify | 12,041 | 82.47 | 119.00 | 5.90 | 84.3 | 112 | 0 | 67% |
| 11 | tinyhttp | 11,681 | 85.05 | 121.00 | 6.52 | 104.7 | 176 | 0 | 65% |
| 12 | koa | 10,573 | 93.99 | 131.00 | 5.16 | 96.2 | 116 | 0 | 59% |
| 13 | hapi | 9,234 | 107.69 | 141.00 | 4.73 | 109.5 | 141 | 0 | 51% |
| 14 | express | 5,916 | 168.23 | 210.00 | 2.89 | 184.7 | 163 | 0 | 33% |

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
