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
Run on 12/15/2026, 12:50:52 (Manila Time, UTC+8) · Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 120,592 | 119,691 | 130,632 | 123,541 | 248% |
| 2 | uws | 20.71.0 | 130,710 | 132,181 | 106,925 | 122,702 | 247% |
| 3 | hyper-express | 7.0.2 | 132,588 | 122,534 | 59,499 | 98,876 | 199% |
| 4 | node-http | 22.23.5 | 65,411 | 65,639 | 28,716 | 49,771 | 100% |
| 5 | fastify | 5.12.7 | 65,404 | 62,854 | 27,132 | 48,136 | 97% |
| 6 | 0http | 5.2.0 | 60,321 | 59,356 | 29,002 | 47,002 | 94% |
| 7 | polka | 0.5.2 | 67,312 | 62,401 | 24,261 | 46,709 | 94% |
| 8 | h3 | 2.0.2 | 64,510 | 59,317 | 26,538 | 46,654 | 94% |
| 9 | hono | 4.13.13 | 62,604 | 60,522 | 25,366 | 45,806 | 92% |
| 10 | restify | 12.0.0 | 45,691 | 44,657 | 19,846 | 34,340 | 69% |
| 11 | koa | 3.2.1 | 43,204 | 42,655 | 16,850 | 31,432 | 63% |
| 12 | hapi | 21.4.10 | 40,910 | 39,237 | 13,342 | 27,771 | 56% |
| 13 | tinyhttp | 3.0.11 | 31,792 | 31,456 | 17,910 | 26,164 | 53% |
| 14 | express | 5.3.0 | 13,279 | 12,782 | 7,848 | 11,003 | 22% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 132,588 | 7.11 | 12.00 | 17.70 | 7.8 | 71 | 0 | 203% |
| 2 | uws | 130,710 | 7.23 | 12.00 | 19.57 | 6.8 | 58 | 0 | 200% |
| 3 | **kidlat** | 120,592 | 7.87 | 13.00 | 22.65 | 7.3 | 64 | 0 | 184% |
| 4 | polka | 67,312 | 14.35 | 26.00 | 12.00 | 15.0 | 101 | 0 | 103% |
| 5 | node-http | 65,411 | 14.79 | 24.00 | 12.85 | 15.4 | 105 | 0 | 100% |
| 6 | fastify | 65,404 | 14.79 | 25.00 | 11.73 | 15.4 | 106 | 0 | 100% |
| 7 | h3 | 64,510 | 15.00 | 25.00 | 11.32 | 15.6 | 108 | 0 | 99% |
| 8 | hono | 62,604 | 15.48 | 27.00 | 10.27 | 16.1 | 103 | 0 | 96% |
| 9 | 0http | 60,321 | 16.08 | 35.00 | 10.76 | 22.8 | 145 | 0 | 92% |
| 10 | restify | 45,691 | 21.39 | 43.00 | 8.24 | 22.1 | 114 | 0 | 70% |
| 11 | koa | 43,204 | 22.64 | 46.00 | 7.70 | 23.4 | 120 | 0 | 66% |
| 12 | hapi | 40,910 | 23.93 | 46.00 | 9.13 | 24.9 | 119 | 0 | 63% |
| 13 | tinyhttp | 31,792 | 30.96 | 62.00 | 5.37 | 48.7 | 171 | 0 | 49% |
| 14 | express | 13,279 | 74.75 | 101.00 | 2.37 | 86.2 | 162 | 0 | 20% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 132,181 | 7.17 | 12.00 | 19.03 | 6.8 | 59 | 0 | 201% |
| 2 | hyper-express | 122,534 | 7.64 | 13.00 | 15.66 | 8.4 | 79 | 0 | 187% |
| 3 | **kidlat** | 119,691 | 7.95 | 13.00 | 21.80 | 7.4 | 64 | 0 | 182% |
| 4 | node-http | 65,639 | 14.73 | 24.00 | 12.46 | 15.3 | 110 | 0 | 100% |
| 5 | fastify | 62,854 | 15.42 | 28.00 | 10.91 | 16.0 | 111 | 0 | 96% |
| 6 | polka | 62,401 | 15.54 | 28.00 | 10.77 | 16.1 | 107 | 0 | 95% |
| 7 | hono | 60,522 | 16.02 | 30.00 | 9.58 | 16.6 | 108 | 0 | 92% |
| 8 | 0http | 59,356 | 16.36 | 36.00 | 10.25 | 23.2 | 144 | 0 | 90% |
| 9 | h3 | 59,317 | 16.36 | 32.00 | 10.07 | 16.9 | 113 | 0 | 90% |
| 10 | restify | 44,657 | 21.89 | 42.00 | 7.79 | 22.5 | 125 | 0 | 68% |
| 11 | koa | 42,655 | 22.95 | 45.00 | 7.36 | 23.6 | 129 | 0 | 65% |
| 12 | hapi | 39,237 | 24.99 | 48.00 | 8.53 | 25.8 | 147 | 0 | 60% |
| 13 | tinyhttp | 31,456 | 31.28 | 58.00 | 5.13 | 48.9 | 171 | 0 | 48% |
| 14 | express | 12,782 | 77.67 | 101.00 | 2.21 | 88.9 | 162 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 130,632 | 7.23 | 13.00 | 65.03 | 7.5 | 65 | 0 | 455% |
| 2 | uws | 106,925 | 8.88 | 15.00 | 49.15 | 9.7 | 67 | 0 | 372% |
| 3 | hyper-express | 59,499 | 16.32 | 25.00 | 26.38 | 17.6 | 101 | 0 | 207% |
| 4 | 0http | 29,002 | 33.99 | 71.00 | 14.16 | 46.0 | 169 | 0 | 101% |
| 5 | node-http | 28,716 | 34.31 | 68.00 | 14.54 | 35.5 | 110 | 0 | 100% |
| 6 | fastify | 27,132 | 36.34 | 71.00 | 13.27 | 37.6 | 112 | 0 | 94% |
| 7 | h3 | 26,538 | 37.18 | 73.00 | 12.88 | 38.4 | 118 | 0 | 92% |
| 8 | hono | 25,366 | 38.91 | 76.00 | 12.02 | 40.2 | 106 | 0 | 88% |
| 9 | polka | 24,261 | 40.71 | 79.00 | 11.85 | 42.4 | 105 | 0 | 84% |
| 10 | restify | 19,846 | 49.86 | 84.00 | 9.73 | 51.5 | 121 | 0 | 69% |
| 11 | tinyhttp | 17,910 | 55.32 | 86.00 | 9.99 | 77.2 | 175 | 0 | 62% |
| 12 | koa | 16,850 | 58.83 | 91.00 | 8.23 | 60.8 | 117 | 0 | 59% |
| 13 | hapi | 13,342 | 74.39 | 108.00 | 6.83 | 76.2 | 165 | 0 | 46% |
| 14 | express | 7,848 | 126.71 | 165.00 | 3.83 | 143.3 | 163 | 0 | 27% |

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
