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
Run on 12/20/2026, 09:45:51 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 195,834 | 201,258 | 182,816 | 193,145 | 210% |
| 2 | **kidlat** | 2.6.0 | 171,517 | 171,530 | 200,710 | 180,747 | 196% |
| 3 | hyper-express | 7.0.2 | 234,342 | 225,872 | 106,350 | 177,890 | 193% |
| 4 | node-http | 22.24.0 | 112,043 | 111,237 | 62,637 | 92,078 | 100% |
| 5 | fastify | 5.12.7 | 116,477 | 115,003 | 57,488 | 91,659 | 100% |
| 6 | polka | 0.5.2 | 117,374 | 111,694 | 55,648 | 90,023 | 98% |
| 7 | h3 | 2.0.2 | 112,651 | 106,680 | 60,268 | 89,805 | 98% |
| 8 | hono | 4.13.13 | 111,701 | 110,403 | 56,096 | 88,442 | 96% |
| 9 | 0http | 5.2.0 | 97,227 | 95,922 | 53,166 | 79,149 | 86% |
| 10 | restify | 12.0.0 | 78,704 | 79,408 | 41,515 | 63,781 | 69% |
| 11 | koa | 3.2.1 | 80,490 | 79,334 | 40,414 | 63,666 | 69% |
| 12 | hapi | 21.4.10 | 75,886 | 74,254 | 32,592 | 56,841 | 62% |
| 13 | tinyhttp | 3.0.11 | 58,544 | 56,888 | 36,302 | 49,447 | 54% |
| 14 | express | 5.3.0 | 21,686 | 21,444 | 14,574 | 18,924 | 21% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 234,342 | 3.85 | 6.00 | 31.29 | 4.5 | 78 | 0 | 209% |
| 2 | uws | 195,834 | 4.59 | 7.00 | 29.32 | 4.6 | 57 | 0 | 175% |
| 3 | **kidlat** | 171,517 | 5.20 | 8.00 | 32.22 | 5.3 | 63 | 0 | 153% |
| 4 | polka | 117,374 | 8.00 | 12.00 | 20.93 | 8.6 | 100 | 0 | 105% |
| 5 | fastify | 116,477 | 8.06 | 12.00 | 20.88 | 8.6 | 106 | 0 | 104% |
| 6 | h3 | 112,651 | 8.40 | 13.00 | 19.77 | 8.9 | 106 | 0 | 101% |
| 7 | node-http | 112,043 | 8.37 | 12.00 | 22.01 | 9.0 | 105 | 0 | 100% |
| 8 | hono | 111,701 | 8.48 | 14.00 | 18.32 | 9.0 | 102 | 0 | 100% |
| 9 | 0http | 97,227 | 9.80 | 20.00 | 17.34 | 14.4 | 141 | 0 | 87% |
| 10 | koa | 80,490 | 12.01 | 23.00 | 14.35 | 12.5 | 118 | 0 | 72% |
| 11 | restify | 78,704 | 12.25 | 23.00 | 14.19 | 12.8 | 116 | 0 | 70% |
| 12 | hapi | 75,886 | 12.78 | 24.00 | 16.94 | 13.4 | 122 | 0 | 68% |
| 13 | tinyhttp | 58,544 | 16.58 | 32.00 | 9.88 | 27.1 | 193 | 0 | 52% |
| 14 | express | 21,686 | 45.59 | 84.00 | 3.87 | 54.3 | 189 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 225,872 | 4.04 | 6.00 | 28.86 | 4.6 | 79 | 0 | 203% |
| 2 | uws | 201,258 | 4.34 | 7.00 | 28.98 | 4.5 | 59 | 0 | 181% |
| 3 | **kidlat** | 171,530 | 5.29 | 8.00 | 31.24 | 5.1 | 64 | 0 | 154% |
| 4 | fastify | 115,003 | 8.18 | 13.00 | 19.96 | 8.7 | 111 | 0 | 103% |
| 5 | polka | 111,694 | 8.48 | 12.00 | 19.28 | 9.0 | 106 | 0 | 100% |
| 6 | node-http | 111,237 | 8.43 | 13.00 | 21.11 | 9.0 | 110 | 0 | 100% |
| 7 | hono | 110,403 | 8.58 | 13.00 | 17.48 | 9.1 | 107 | 0 | 99% |
| 8 | h3 | 106,680 | 8.80 | 15.00 | 18.11 | 9.4 | 111 | 0 | 96% |
| 9 | 0http | 95,922 | 9.92 | 21.00 | 16.56 | 14.5 | 142 | 0 | 86% |
| 10 | restify | 79,408 | 12.12 | 23.00 | 13.86 | 12.7 | 127 | 0 | 71% |
| 11 | koa | 79,334 | 12.21 | 23.00 | 13.69 | 12.7 | 127 | 0 | 71% |
| 12 | hapi | 74,254 | 12.98 | 24.00 | 16.14 | 13.7 | 128 | 0 | 67% |
| 13 | tinyhttp | 56,888 | 17.08 | 32.00 | 9.28 | 28.2 | 193 | 0 | 51% |
| 14 | express | 21,444 | 46.11 | 86.00 | 3.70 | 54.7 | 193 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 200,710 | 4.37 | 7.00 | 99.92 | 4.9 | 69 | 0 | 320% |
| 2 | uws | 182,816 | 5.04 | 8.00 | 84.03 | 5.8 | 67 | 0 | 292% |
| 3 | hyper-express | 106,350 | 9.02 | 12.00 | 47.16 | 9.9 | 99 | 0 | 170% |
| 4 | node-http | 62,637 | 15.48 | 35.00 | 31.72 | 16.4 | 109 | 0 | 100% |
| 5 | h3 | 60,268 | 16.04 | 37.00 | 29.25 | 17.0 | 112 | 0 | 96% |
| 6 | fastify | 57,488 | 16.88 | 39.00 | 28.13 | 17.8 | 111 | 0 | 92% |
| 7 | hono | 56,096 | 17.35 | 41.00 | 26.59 | 18.3 | 115 | 0 | 90% |
| 8 | polka | 55,648 | 17.45 | 41.00 | 27.17 | 18.6 | 100 | 0 | 89% |
| 9 | 0http | 53,166 | 18.31 | 38.00 | 25.96 | 26.4 | 168 | 0 | 85% |
| 10 | restify | 41,515 | 23.58 | 52.00 | 20.35 | 24.8 | 113 | 0 | 66% |
| 11 | koa | 40,414 | 24.22 | 53.00 | 19.73 | 25.5 | 114 | 0 | 65% |
| 12 | tinyhttp | 36,302 | 27.05 | 59.00 | 20.25 | 42.0 | 198 | 0 | 58% |
| 13 | hapi | 32,592 | 30.18 | 64.00 | 16.69 | 31.3 | 129 | 0 | 52% |
| 14 | express | 14,574 | 68.06 | 88.00 | 7.12 | 80.7 | 194 | 0 | 23% |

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
