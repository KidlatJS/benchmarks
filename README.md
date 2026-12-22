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
Run on 12/23/2026, 03:02:28 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 121,648 | 124,946 | 98,709 | 114,479 | 281% |
| 2 | **kidlat** | 2.6.0 | 110,698 | 109,318 | 116,960 | 112,277 | 275% |
| 3 | hyper-express | 7.0.2 | 115,795 | 110,643 | 56,676 | 89,882 | 220% |
| 4 | 0http | 5.2.0 | 56,237 | 55,218 | 29,108 | 44,878 | 110% |
| 5 | node-http | 22.24.0 | 51,844 | 51,906 | 25,219 | 40,789 | 100% |
| 6 | fastify | 5.12.7 | 51,938 | 52,017 | 25,012 | 40,731 | 100% |
| 7 | polka | 0.5.2 | 55,438 | 52,114 | 22,104 | 39,971 | 98% |
| 8 | h3 | 2.0.2 | 51,828 | 50,280 | 24,063 | 39,729 | 97% |
| 9 | hono | 4.13.13 | 51,318 | 51,446 | 22,736 | 39,154 | 96% |
| 10 | restify | 12.0.0 | 38,270 | 37,772 | 17,834 | 29,541 | 72% |
| 11 | koa | 3.2.1 | 39,012 | 38,571 | 15,000 | 28,261 | 69% |
| 12 | hapi | 21.4.10 | 36,162 | 34,732 | 12,295 | 24,902 | 61% |
| 13 | tinyhttp | 3.0.11 | 28,915 | 28,949 | 16,809 | 24,142 | 59% |
| 14 | express | 5.3.0 | 12,706 | 12,555 | 6,932 | 10,341 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 121,648 | 7.75 | 12.00 | 18.21 | 7.9 | 57 | 0 | 235% |
| 2 | hyper-express | 115,795 | 8.23 | 14.00 | 15.46 | 8.8 | 70 | 0 | 223% |
| 3 | **kidlat** | 110,698 | 8.48 | 12.00 | 20.79 | 8.7 | 63 | 0 | 214% |
| 4 | 0http | 56,237 | 17.29 | 30.00 | 10.03 | 18.2 | 105 | 0 | 108% |
| 5 | polka | 55,438 | 17.52 | 32.00 | 9.89 | 18.1 | 103 | 0 | 107% |
| 6 | fastify | 51,938 | 18.75 | 37.00 | 9.31 | 19.4 | 102 | 0 | 100% |
| 7 | node-http | 51,844 | 18.79 | 38.00 | 10.19 | 19.4 | 103 | 0 | 100% |
| 8 | h3 | 51,828 | 18.80 | 36.00 | 9.09 | 19.4 | 108 | 0 | 100% |
| 9 | hono | 51,318 | 18.99 | 38.00 | 8.42 | 19.6 | 106 | 0 | 99% |
| 10 | koa | 39,012 | 25.12 | 51.00 | 6.96 | 25.8 | 111 | 0 | 75% |
| 11 | restify | 38,270 | 25.62 | 54.00 | 6.90 | 26.4 | 113 | 0 | 74% |
| 12 | hapi | 36,162 | 27.14 | 55.00 | 8.07 | 28.1 | 124 | 0 | 70% |
| 13 | tinyhttp | 28,915 | 34.07 | 74.00 | 4.88 | 50.8 | 170 | 0 | 56% |
| 14 | express | 12,706 | 78.14 | 106.00 | 2.27 | 89.8 | 140 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 124,946 | 7.49 | 11.00 | 17.99 | 7.8 | 59 | 0 | 241% |
| 2 | hyper-express | 110,643 | 8.49 | 14.00 | 14.14 | 9.2 | 78 | 0 | 213% |
| 3 | **kidlat** | 109,318 | 8.60 | 13.00 | 19.91 | 8.8 | 64 | 0 | 211% |
| 4 | 0http | 55,218 | 17.61 | 31.00 | 9.53 | 18.5 | 110 | 0 | 106% |
| 5 | polka | 52,114 | 18.69 | 35.00 | 9.00 | 19.3 | 108 | 0 | 100% |
| 6 | fastify | 52,017 | 18.73 | 36.00 | 9.03 | 19.3 | 107 | 0 | 100% |
| 7 | node-http | 51,906 | 18.77 | 38.00 | 9.85 | 19.3 | 108 | 0 | 100% |
| 8 | hono | 51,446 | 18.94 | 34.00 | 8.15 | 19.5 | 111 | 0 | 99% |
| 9 | h3 | 50,280 | 19.39 | 38.00 | 8.54 | 20.0 | 113 | 0 | 97% |
| 10 | koa | 38,571 | 25.42 | 52.00 | 6.66 | 26.1 | 121 | 0 | 74% |
| 11 | restify | 37,772 | 25.98 | 54.00 | 6.59 | 26.7 | 124 | 0 | 73% |
| 12 | hapi | 34,732 | 28.29 | 56.00 | 7.55 | 29.2 | 142 | 0 | 67% |
| 13 | tinyhttp | 28,949 | 34.04 | 68.00 | 4.72 | 50.9 | 175 | 0 | 56% |
| 14 | express | 12,555 | 79.08 | 108.00 | 2.17 | 91.1 | 170 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 116,960 | 8.20 | 13.00 | 58.22 | 8.4 | 68 | 0 | 464% |
| 2 | uws | 98,709 | 9.58 | 16.00 | 45.37 | 10.4 | 67 | 0 | 391% |
| 3 | hyper-express | 56,676 | 17.12 | 28.00 | 25.13 | 18.2 | 98 | 0 | 225% |
| 4 | 0http | 29,108 | 33.85 | 72.00 | 14.21 | 35.7 | 113 | 0 | 115% |
| 5 | node-http | 25,219 | 39.14 | 77.00 | 12.77 | 40.4 | 110 | 0 | 100% |
| 6 | fastify | 25,012 | 39.47 | 79.00 | 12.24 | 40.6 | 115 | 0 | 99% |
| 7 | h3 | 24,063 | 41.03 | 80.00 | 11.68 | 42.1 | 114 | 0 | 95% |
| 8 | hono | 22,736 | 43.46 | 84.00 | 10.78 | 44.7 | 112 | 0 | 90% |
| 9 | polka | 22,104 | 44.72 | 86.00 | 10.79 | 46.2 | 98 | 0 | 88% |
| 10 | restify | 17,834 | 55.54 | 94.00 | 8.74 | 57.1 | 112 | 0 | 71% |
| 11 | tinyhttp | 16,809 | 58.97 | 97.00 | 9.38 | 78.3 | 179 | 0 | 67% |
| 12 | koa | 15,000 | 66.11 | 108.00 | 7.32 | 67.7 | 110 | 0 | 59% |
| 13 | hapi | 12,295 | 80.78 | 128.00 | 6.30 | 82.4 | 143 | 0 | 49% |
| 14 | express | 6,932 | 143.58 | 189.00 | 3.38 | 160.5 | 171 | 0 | 27% |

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
