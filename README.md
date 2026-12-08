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
Run on 12/08/2026, 15:30:10 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 186,282 | 176,256 | 156,714 | 172,640 | 252% |
| 2 | **kidlat** | 2.6.0 | 154,614 | 166,310 | 178,640 | 166,233 | 243% |
| 3 | hyper-express | 7.0.2 | 174,250 | 171,398 | 96,248 | 142,186 | 208% |
| 4 | node-http | 22.23.5 | 79,139 | 81,122 | 49,890 | 68,420 | 100% |
| 5 | fastify | 5.12.7 | 79,506 | 75,262 | 47,400 | 65,703 | 96% |
| 6 | polka | 0.5.2 | 80,258 | 78,659 | 42,426 | 64,460 | 94% |
| 7 | hono | 4.13.13 | 74,077 | 70,988 | 41,738 | 60,321 | 88% |
| 8 | h3 | 2.0.2 | 70,517 | 69,944 | 43,948 | 60,071 | 88% |
| 9 | 0http | 5.2.0 | 61,583 | 63,720 | 38,877 | 53,433 | 78% |
| 10 | restify | 12.0.0 | 64,822 | 61,473 | 34,733 | 51,727 | 76% |
| 11 | koa | 3.2.1 | 60,302 | 59,490 | 32,621 | 48,913 | 71% |
| 12 | hapi | 21.4.10 | 57,530 | 54,946 | 27,804 | 44,461 | 65% |
| 13 | tinyhttp | 3.0.11 | 47,880 | 44,821 | 28,867 | 39,568 | 58% |
| 14 | express | 5.3.0 | 21,033 | 21,607 | 15,353 | 19,109 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 186,282 | 5.00 | 7.00 | 27.89 | 5.2 | 58 | 0 | 235% |
| 2 | hyper-express | 174,250 | 5.12 | 7.00 | 23.26 | 5.9 | 71 | 0 | 220% |
| 3 | **kidlat** | 154,614 | 6.02 | 8.00 | 29.05 | 6.0 | 63 | 0 | 195% |
| 4 | polka | 80,258 | 11.96 | 22.00 | 14.31 | 12.5 | 100 | 0 | 101% |
| 5 | fastify | 79,506 | 12.07 | 22.00 | 14.25 | 12.6 | 109 | 0 | 100% |
| 6 | node-http | 79,139 | 12.14 | 23.00 | 15.55 | 12.7 | 106 | 0 | 100% |
| 7 | hono | 74,077 | 13.00 | 25.00 | 12.15 | 13.6 | 103 | 0 | 94% |
| 8 | h3 | 70,517 | 13.69 | 26.00 | 12.37 | 14.3 | 109 | 0 | 89% |
| 9 | restify | 64,822 | 14.93 | 29.00 | 11.68 | 15.5 | 118 | 0 | 82% |
| 10 | 0http | 61,583 | 15.74 | 33.00 | 10.98 | 21.3 | 153 | 0 | 78% |
| 11 | koa | 60,302 | 16.09 | 32.00 | 10.75 | 16.7 | 118 | 0 | 76% |
| 12 | hapi | 57,530 | 16.89 | 33.00 | 12.84 | 17.7 | 133 | 0 | 73% |
| 13 | tinyhttp | 47,880 | 20.39 | 41.00 | 8.08 | 32.0 | 195 | 0 | 61% |
| 14 | express | 21,033 | 47.02 | 65.00 | 3.75 | 56.9 | 188 | 0 | 27% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 176,256 | 5.15 | 7.00 | 25.38 | 5.5 | 59 | 0 | 217% |
| 2 | hyper-express | 171,398 | 5.20 | 8.00 | 21.90 | 6.0 | 79 | 0 | 211% |
| 3 | **kidlat** | 166,310 | 5.51 | 8.00 | 30.29 | 5.7 | 63 | 0 | 205% |
| 4 | node-http | 81,122 | 11.84 | 21.00 | 15.40 | 12.4 | 111 | 0 | 100% |
| 5 | polka | 78,659 | 12.22 | 23.00 | 13.58 | 12.8 | 106 | 0 | 97% |
| 6 | fastify | 75,262 | 12.80 | 26.00 | 13.06 | 13.4 | 114 | 0 | 93% |
| 7 | hono | 70,988 | 13.58 | 27.00 | 11.24 | 14.2 | 108 | 0 | 88% |
| 8 | h3 | 69,944 | 13.80 | 28.00 | 11.87 | 14.4 | 113 | 0 | 86% |
| 9 | 0http | 63,720 | 15.19 | 32.00 | 11.00 | 20.4 | 154 | 0 | 79% |
| 10 | restify | 61,473 | 15.77 | 30.00 | 10.73 | 16.4 | 129 | 0 | 76% |
| 11 | koa | 59,490 | 16.31 | 32.00 | 10.27 | 16.9 | 127 | 0 | 73% |
| 12 | hapi | 54,946 | 17.70 | 35.00 | 11.95 | 18.5 | 135 | 0 | 68% |
| 13 | tinyhttp | 44,821 | 21.82 | 43.00 | 7.31 | 35.0 | 195 | 0 | 55% |
| 14 | express | 21,607 | 45.76 | 80.00 | 3.73 | 54.8 | 188 | 0 | 27% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 178,640 | 5.11 | 7.00 | 88.94 | 5.5 | 68 | 0 | 358% |
| 2 | uws | 156,714 | 5.91 | 9.00 | 72.04 | 6.7 | 68 | 0 | 314% |
| 3 | hyper-express | 96,248 | 9.88 | 14.00 | 42.68 | 10.9 | 98 | 0 | 193% |
| 4 | node-http | 49,890 | 19.54 | 40.00 | 25.27 | 20.5 | 113 | 0 | 100% |
| 5 | fastify | 47,400 | 20.60 | 45.00 | 23.19 | 21.6 | 112 | 0 | 95% |
| 6 | h3 | 43,948 | 22.26 | 49.00 | 21.33 | 23.3 | 116 | 0 | 88% |
| 7 | polka | 42,426 | 23.07 | 51.00 | 20.72 | 24.6 | 108 | 0 | 85% |
| 8 | hono | 41,738 | 23.46 | 52.00 | 19.78 | 24.5 | 120 | 0 | 84% |
| 9 | 0http | 38,877 | 25.23 | 53.00 | 18.98 | 34.7 | 169 | 0 | 78% |
| 10 | restify | 34,733 | 28.28 | 63.00 | 17.02 | 29.5 | 113 | 0 | 70% |
| 11 | koa | 32,621 | 30.15 | 67.00 | 15.93 | 31.5 | 116 | 0 | 65% |
| 12 | tinyhttp | 28,867 | 34.14 | 72.00 | 16.10 | 51.4 | 200 | 0 | 58% |
| 13 | hapi | 27,804 | 35.45 | 72.00 | 14.24 | 36.7 | 135 | 0 | 56% |
| 14 | express | 15,353 | 64.60 | 84.00 | 7.50 | 76.8 | 189 | 0 | 31% |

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
