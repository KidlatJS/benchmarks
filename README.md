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
Run on 12/05/2026, 07:44:16 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 149,264 | 147,693 | 154,432 | 150,436 | 271% |
| 2 | uws | 20.71.0 | 153,744 | 157,888 | 136,173 | 148,963 | 269% |
| 3 | hyper-express | 7.0.2 | 150,480 | 143,935 | 75,643 | 117,888 | 213% |
| 4 | node-http | 22.23.5 | 71,448 | 70,802 | 33,736 | 55,468 | 100% |
| 5 | fastify | 5.12.7 | 70,639 | 69,110 | 33,251 | 54,550 | 98% |
| 6 | 0http | 5.2.0 | 65,242 | 63,788 | 34,467 | 52,347 | 94% |
| 7 | h3 | 2.0.2 | 69,140 | 66,027 | 30,474 | 51,815 | 93% |
| 8 | hono | 4.13.13 | 70,341 | 66,726 | 28,842 | 51,347 | 93% |
| 9 | polka | 0.5.2 | 70,825 | 67,694 | 28,186 | 51,317 | 93% |
| 10 | restify | 12.0.0 | 52,248 | 51,137 | 22,424 | 39,130 | 71% |
| 11 | koa | 3.2.1 | 51,854 | 50,486 | 19,814 | 37,295 | 67% |
| 12 | hapi | 21.4.10 | 46,616 | 45,961 | 15,203 | 31,936 | 58% |
| 13 | tinyhttp | 3.0.11 | 37,894 | 37,475 | 20,433 | 30,729 | 55% |
| 14 | express | 5.3.0 | 16,191 | 16,279 | 8,935 | 13,305 | 24% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 153,744 | 6.09 | 9.00 | 23.02 | 6.1 | 58 | 0 | 215% |
| 2 | hyper-express | 150,480 | 6.12 | 10.00 | 20.09 | 6.8 | 71 | 0 | 211% |
| 3 | **kidlat** | 149,264 | 6.10 | 7.00 | 28.05 | 6.5 | 63 | 0 | 209% |
| 4 | node-http | 71,448 | 13.55 | 25.00 | 14.04 | 14.1 | 103 | 0 | 100% |
| 5 | polka | 70,825 | 13.62 | 27.00 | 12.63 | 14.2 | 100 | 0 | 99% |
| 6 | fastify | 70,639 | 13.66 | 28.00 | 12.66 | 14.2 | 108 | 0 | 99% |
| 7 | hono | 70,341 | 13.74 | 26.00 | 11.54 | 14.3 | 106 | 0 | 98% |
| 8 | h3 | 69,140 | 14.01 | 28.00 | 12.13 | 14.6 | 108 | 0 | 97% |
| 9 | 0http | 65,242 | 14.82 | 31.00 | 11.63 | 19.9 | 147 | 0 | 91% |
| 10 | restify | 52,248 | 18.62 | 41.00 | 9.42 | 19.3 | 113 | 0 | 73% |
| 11 | koa | 51,854 | 18.81 | 39.00 | 9.25 | 19.4 | 116 | 0 | 73% |
| 12 | hapi | 46,616 | 20.96 | 46.00 | 10.40 | 21.8 | 126 | 0 | 65% |
| 13 | tinyhttp | 37,894 | 25.89 | 56.00 | 6.40 | 38.1 | 182 | 0 | 53% |
| 14 | express | 16,191 | 61.22 | 86.00 | 2.89 | 73.1 | 168 | 0 | 23% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 157,888 | 5.98 | 9.00 | 22.74 | 6.0 | 59 | 0 | 223% |
| 2 | **kidlat** | 147,693 | 6.18 | 10.00 | 26.90 | 6.6 | 63 | 0 | 209% |
| 3 | hyper-express | 143,935 | 6.35 | 11.00 | 18.39 | 7.1 | 79 | 0 | 203% |
| 4 | node-http | 70,802 | 13.66 | 25.00 | 13.44 | 14.2 | 108 | 0 | 100% |
| 5 | fastify | 69,110 | 14.00 | 29.00 | 12.00 | 14.5 | 113 | 0 | 98% |
| 6 | polka | 67,694 | 14.26 | 29.00 | 11.68 | 14.8 | 106 | 0 | 96% |
| 7 | hono | 66,726 | 14.49 | 31.00 | 10.56 | 15.0 | 111 | 0 | 94% |
| 8 | h3 | 66,027 | 14.62 | 28.00 | 11.21 | 15.2 | 113 | 0 | 93% |
| 9 | 0http | 63,788 | 15.18 | 33.00 | 11.01 | 20.2 | 149 | 0 | 90% |
| 10 | restify | 51,137 | 19.04 | 43.00 | 8.92 | 19.7 | 124 | 0 | 72% |
| 11 | koa | 50,486 | 19.32 | 41.00 | 8.72 | 19.9 | 125 | 0 | 71% |
| 12 | hapi | 45,961 | 21.23 | 43.00 | 9.99 | 22.1 | 140 | 0 | 65% |
| 13 | tinyhttp | 37,475 | 26.18 | 53.00 | 6.11 | 38.4 | 182 | 0 | 53% |
| 14 | express | 16,279 | 60.88 | 85.00 | 2.81 | 72.3 | 168 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 154,432 | 6.17 | 10.00 | 76.88 | 6.4 | 67 | 0 | 458% |
| 2 | uws | 136,173 | 6.97 | 12.00 | 62.59 | 7.5 | 67 | 0 | 404% |
| 3 | hyper-express | 75,643 | 12.65 | 20.00 | 33.54 | 13.6 | 101 | 0 | 224% |
| 4 | 0http | 34,467 | 28.52 | 61.00 | 16.83 | 38.5 | 169 | 0 | 102% |
| 5 | node-http | 33,736 | 29.13 | 62.00 | 17.08 | 30.1 | 110 | 0 | 100% |
| 6 | fastify | 33,251 | 29.56 | 62.00 | 16.27 | 30.5 | 112 | 0 | 99% |
| 7 | h3 | 30,474 | 32.30 | 67.00 | 14.79 | 33.3 | 116 | 0 | 90% |
| 8 | hono | 28,842 | 34.16 | 71.00 | 13.67 | 35.1 | 108 | 0 | 85% |
| 9 | polka | 28,186 | 34.96 | 70.00 | 13.76 | 36.2 | 105 | 0 | 84% |
| 10 | restify | 22,424 | 44.08 | 78.00 | 10.99 | 45.3 | 124 | 0 | 66% |
| 11 | tinyhttp | 20,433 | 48.42 | 85.00 | 11.40 | 64.8 | 186 | 0 | 61% |
| 12 | koa | 19,814 | 49.95 | 84.00 | 9.67 | 51.2 | 112 | 0 | 59% |
| 13 | hapi | 15,203 | 65.21 | 99.00 | 7.79 | 66.5 | 141 | 0 | 45% |
| 14 | express | 8,935 | 111.26 | 147.00 | 4.36 | 128.2 | 169 | 0 | 26% |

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
