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
Run on 12/16/2026, 20:16:12 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 152,333 | 157,488 | 131,505 | 146,665 | 276% |
| 2 | **kidlat** | 2.6.0 | 140,330 | 139,779 | 150,093 | 143,324 | 269% |
| 3 | hyper-express | 7.0.2 | 147,180 | 141,690 | 74,053 | 115,587 | 217% |
| 4 | node-http | 22.23.5 | 67,340 | 67,464 | 33,121 | 53,188 | 100% |
| 5 | fastify | 5.12.7 | 68,142 | 67,479 | 32,036 | 52,813 | 99% |
| 6 | h3 | 2.0.2 | 67,269 | 63,157 | 30,680 | 50,703 | 95% |
| 7 | hono | 4.13.13 | 66,176 | 64,592 | 29,147 | 49,945 | 94% |
| 8 | 0http | 5.2.0 | 60,590 | 59,019 | 34,063 | 49,571 | 93% |
| 9 | polka | 0.5.2 | 67,620 | 64,946 | 27,721 | 49,562 | 93% |
| 10 | restify | 12.0.0 | 51,994 | 51,174 | 22,834 | 39,313 | 74% |
| 11 | koa | 3.2.1 | 50,065 | 50,254 | 19,273 | 36,466 | 69% |
| 12 | hapi | 21.4.10 | 46,591 | 44,809 | 15,525 | 31,884 | 60% |
| 13 | tinyhttp | 3.0.11 | 36,443 | 36,718 | 20,049 | 29,936 | 56% |
| 14 | express | 5.3.0 | 15,819 | 16,101 | 9,041 | 13,205 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 152,333 | 6.15 | 10.00 | 22.81 | 6.3 | 58 | 0 | 226% |
| 2 | hyper-express | 147,180 | 6.22 | 11.00 | 19.65 | 6.9 | 70 | 0 | 219% |
| 3 | **kidlat** | 140,330 | 6.61 | 9.00 | 26.36 | 6.9 | 63 | 0 | 208% |
| 4 | fastify | 68,142 | 14.21 | 29.00 | 12.22 | 14.7 | 108 | 0 | 101% |
| 5 | polka | 67,620 | 14.30 | 31.00 | 12.06 | 14.9 | 101 | 0 | 100% |
| 6 | node-http | 67,340 | 14.34 | 29.00 | 13.23 | 14.9 | 104 | 0 | 100% |
| 7 | h3 | 67,269 | 14.38 | 27.00 | 11.80 | 15.0 | 105 | 0 | 100% |
| 8 | hono | 66,176 | 14.60 | 30.00 | 10.86 | 15.2 | 103 | 0 | 98% |
| 9 | 0http | 60,590 | 16.02 | 35.00 | 10.81 | 21.6 | 153 | 0 | 90% |
| 10 | restify | 51,994 | 18.73 | 39.00 | 9.37 | 19.4 | 114 | 0 | 77% |
| 11 | koa | 50,065 | 19.46 | 40.00 | 8.93 | 20.1 | 119 | 0 | 74% |
| 12 | hapi | 46,591 | 20.94 | 45.00 | 10.40 | 21.8 | 124 | 0 | 69% |
| 13 | tinyhttp | 36,443 | 26.94 | 56.00 | 6.15 | 39.9 | 187 | 0 | 54% |
| 14 | express | 15,819 | 62.66 | 87.00 | 2.82 | 73.7 | 174 | 0 | 23% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 157,488 | 6.00 | 10.00 | 22.68 | 6.1 | 60 | 0 | 233% |
| 2 | hyper-express | 141,690 | 6.48 | 11.00 | 18.11 | 7.2 | 79 | 0 | 210% |
| 3 | **kidlat** | 139,779 | 6.71 | 10.00 | 25.46 | 6.9 | 64 | 0 | 207% |
| 4 | fastify | 67,479 | 14.31 | 27.00 | 11.71 | 14.9 | 114 | 0 | 100% |
| 5 | node-http | 67,464 | 14.31 | 27.00 | 12.80 | 14.9 | 108 | 0 | 100% |
| 6 | polka | 64,946 | 14.89 | 30.00 | 11.21 | 15.5 | 106 | 0 | 96% |
| 7 | hono | 64,592 | 14.98 | 30.00 | 10.23 | 15.6 | 108 | 0 | 96% |
| 8 | h3 | 63,157 | 15.36 | 30.00 | 10.72 | 15.9 | 110 | 0 | 94% |
| 9 | 0http | 59,019 | 16.45 | 37.00 | 10.19 | 22.1 | 154 | 0 | 87% |
| 10 | restify | 51,174 | 19.06 | 38.00 | 8.93 | 19.7 | 125 | 0 | 76% |
| 11 | koa | 50,254 | 19.38 | 37.00 | 8.67 | 20.0 | 128 | 0 | 74% |
| 12 | hapi | 44,809 | 21.81 | 45.00 | 9.74 | 22.6 | 138 | 0 | 66% |
| 13 | tinyhttp | 36,718 | 26.74 | 55.00 | 5.99 | 39.4 | 187 | 0 | 54% |
| 14 | express | 16,101 | 61.57 | 83.00 | 2.78 | 72.4 | 172 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 150,093 | 6.16 | 10.00 | 74.72 | 6.5 | 67 | 0 | 453% |
| 2 | uws | 131,505 | 7.29 | 13.00 | 60.45 | 7.8 | 68 | 0 | 397% |
| 3 | hyper-express | 74,053 | 13.06 | 21.00 | 32.84 | 13.9 | 100 | 0 | 224% |
| 4 | 0http | 34,063 | 28.86 | 64.00 | 16.63 | 38.3 | 169 | 0 | 103% |
| 5 | node-http | 33,121 | 29.69 | 63.00 | 16.77 | 30.6 | 110 | 0 | 100% |
| 6 | fastify | 32,036 | 30.71 | 64.00 | 15.67 | 31.7 | 112 | 0 | 97% |
| 7 | h3 | 30,680 | 32.08 | 66.00 | 14.89 | 33.1 | 113 | 0 | 93% |
| 8 | hono | 29,147 | 33.80 | 69.00 | 13.82 | 34.8 | 113 | 0 | 88% |
| 9 | polka | 27,721 | 35.56 | 73.00 | 13.54 | 36.9 | 104 | 0 | 84% |
| 10 | restify | 22,834 | 43.29 | 77.00 | 11.19 | 44.5 | 113 | 0 | 69% |
| 11 | tinyhttp | 20,049 | 49.37 | 85.00 | 11.18 | 65.9 | 191 | 0 | 61% |
| 12 | koa | 19,273 | 51.36 | 84.00 | 9.41 | 52.8 | 117 | 0 | 58% |
| 13 | hapi | 15,525 | 63.87 | 99.00 | 7.95 | 65.2 | 140 | 0 | 47% |
| 14 | express | 9,041 | 109.96 | 146.00 | 4.41 | 125.5 | 174 | 0 | 27% |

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
