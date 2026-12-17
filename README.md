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
Run on 12/17/2026, 10:08:33 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1018-aws (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 202,755 | 204,022 | 191,898 | 199,483 | 208% |
| 2 | hyper-express | 7.0.2 | 249,296 | 235,645 | 108,635 | 185,487 | 194% |
| 3 | **kidlat** | 2.6.0 | 175,386 | 171,312 | 205,440 | 183,438 | 191% |
| 4 | 0http | 5.2.0 | 125,125 | 123,598 | 65,704 | 100,535 | 105% |
| 5 | node-http | 22.23.5 | 117,426 | 117,286 | 63,912 | 95,837 | 100% |
| 6 | polka | 0.5.2 | 122,802 | 116,814 | 58,302 | 94,216 | 98% |
| 7 | h3 | 2.0.2 | 117,629 | 110,541 | 62,842 | 93,490 | 98% |
| 8 | hono | 4.13.13 | 116,091 | 114,614 | 57,287 | 91,348 | 95% |
| 9 | fastify | 5.12.7 | 112,475 | 111,235 | 58,827 | 90,287 | 94% |
| 10 | restify | 12.0.0 | 86,882 | 85,808 | 42,843 | 68,356 | 71% |
| 11 | koa | 3.2.1 | 78,806 | 80,235 | 40,531 | 63,519 | 66% |
| 12 | hapi | 21.4.10 | 77,410 | 75,565 | 34,632 | 58,730 | 61% |
| 13 | tinyhttp | 3.0.11 | 56,740 | 56,900 | 36,655 | 49,096 | 51% |
| 14 | express | 5.3.0 | 23,001 | 22,791 | 15,589 | 20,142 | 21% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 249,296 | 3.50 | 5.00 | 33.28 | 4.2 | 78 | 0 | 212% |
| 2 | uws | 202,755 | 4.29 | 7.00 | 30.36 | 4.5 | 58 | 0 | 173% |
| 3 | **kidlat** | 175,386 | 5.17 | 8.00 | 32.96 | 5.3 | 63 | 0 | 149% |
| 4 | 0http | 125,125 | 7.48 | 11.00 | 22.32 | 8.2 | 103 | 0 | 107% |
| 5 | polka | 122,802 | 7.77 | 11.00 | 21.90 | 8.2 | 100 | 0 | 105% |
| 6 | h3 | 117,629 | 7.99 | 12.00 | 20.64 | 8.6 | 107 | 0 | 100% |
| 7 | node-http | 117,426 | 8.03 | 12.00 | 23.07 | 8.6 | 105 | 0 | 100% |
| 8 | hono | 116,091 | 8.06 | 13.00 | 19.04 | 8.7 | 107 | 0 | 99% |
| 9 | fastify | 112,475 | 8.40 | 12.00 | 20.17 | 9.0 | 109 | 0 | 96% |
| 10 | restify | 86,882 | 11.04 | 21.00 | 15.66 | 11.6 | 118 | 0 | 74% |
| 11 | koa | 78,806 | 12.18 | 23.00 | 14.05 | 12.8 | 118 | 0 | 67% |
| 12 | hapi | 77,410 | 12.30 | 23.00 | 17.28 | 13.2 | 124 | 0 | 66% |
| 13 | tinyhttp | 56,740 | 17.12 | 33.00 | 9.58 | 29.0 | 185 | 0 | 48% |
| 14 | express | 23,001 | 42.95 | 84.00 | 4.10 | 50.1 | 188 | 0 | 20% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 235,645 | 3.96 | 6.00 | 30.11 | 4.5 | 78 | 0 | 201% |
| 2 | uws | 204,022 | 4.26 | 7.00 | 29.38 | 4.5 | 60 | 0 | 174% |
| 3 | **kidlat** | 171,312 | 5.29 | 8.00 | 31.21 | 5.4 | 64 | 0 | 146% |
| 4 | 0http | 123,598 | 7.60 | 12.00 | 21.33 | 8.4 | 108 | 0 | 105% |
| 5 | node-http | 117,286 | 8.05 | 11.00 | 22.26 | 8.6 | 110 | 0 | 100% |
| 6 | polka | 116,814 | 8.03 | 13.00 | 20.16 | 8.6 | 106 | 0 | 100% |
| 7 | hono | 114,614 | 8.15 | 12.00 | 18.14 | 8.8 | 112 | 0 | 98% |
| 8 | fastify | 111,235 | 8.50 | 13.00 | 19.31 | 9.1 | 114 | 0 | 95% |
| 9 | h3 | 110,541 | 8.60 | 12.00 | 18.76 | 9.1 | 112 | 0 | 94% |
| 10 | restify | 85,808 | 11.13 | 20.00 | 14.97 | 11.7 | 128 | 0 | 73% |
| 11 | koa | 80,235 | 11.97 | 21.00 | 13.85 | 12.6 | 127 | 0 | 68% |
| 12 | hapi | 75,565 | 12.83 | 24.00 | 16.43 | 13.5 | 124 | 0 | 64% |
| 13 | tinyhttp | 56,900 | 17.08 | 33.00 | 9.28 | 28.7 | 185 | 0 | 49% |
| 14 | express | 22,791 | 43.36 | 84.00 | 3.93 | 50.2 | 190 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 205,440 | 4.28 | 7.00 | 102.28 | 4.8 | 68 | 0 | 321% |
| 2 | uws | 191,898 | 4.72 | 7.00 | 88.20 | 5.5 | 68 | 0 | 300% |
| 3 | hyper-express | 108,635 | 8.80 | 11.00 | 48.17 | 9.7 | 101 | 0 | 170% |
| 4 | 0http | 65,704 | 14.71 | 32.00 | 32.08 | 16.0 | 107 | 0 | 103% |
| 5 | node-http | 63,912 | 15.11 | 36.00 | 32.37 | 16.0 | 109 | 0 | 100% |
| 6 | h3 | 62,842 | 15.47 | 35.00 | 30.50 | 16.3 | 114 | 0 | 98% |
| 7 | fastify | 58,827 | 16.52 | 37.00 | 28.78 | 17.6 | 112 | 0 | 92% |
| 8 | polka | 58,302 | 16.66 | 39.00 | 28.47 | 17.7 | 108 | 0 | 91% |
| 9 | hono | 57,287 | 16.91 | 39.00 | 27.15 | 17.8 | 114 | 0 | 90% |
| 10 | restify | 42,843 | 22.83 | 50.00 | 21.00 | 24.0 | 119 | 0 | 67% |
| 11 | koa | 40,531 | 24.15 | 53.00 | 19.79 | 25.5 | 118 | 0 | 63% |
| 12 | tinyhttp | 36,655 | 26.79 | 59.00 | 20.45 | 41.1 | 191 | 0 | 57% |
| 13 | hapi | 34,632 | 28.37 | 62.00 | 17.74 | 29.4 | 171 | 0 | 54% |
| 14 | express | 15,589 | 63.61 | 84.00 | 7.61 | 73.2 | 191 | 0 | 24% |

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
