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
Run on 12/31/2026, 15:53:02 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 200,624 | 202,019 | 185,264 | 195,819 | 209% |
| 2 | **kidlat** | 2.6.0 | 173,126 | 170,883 | 205,210 | 182,426 | 195% |
| 3 | hyper-express | 7.0.2 | 241,520 | 230,752 | 108,730 | 182,312 | 195% |
| 4 | 0http | 5.2.0 | 124,299 | 119,312 | 62,242 | 97,367 | 104% |
| 5 | node-http | 22.24.0 | 113,123 | 113,290 | 63,822 | 93,520 | 100% |
| 6 | fastify | 5.12.7 | 116,379 | 115,210 | 59,242 | 92,611 | 99% |
| 7 | polka | 0.5.2 | 117,696 | 110,837 | 56,481 | 90,320 | 97% |
| 8 | hono | 4.13.13 | 113,842 | 110,043 | 58,298 | 90,054 | 96% |
| 9 | h3 | 2.0.2 | 111,907 | 106,141 | 59,110 | 88,879 | 95% |
| 10 | restify | 12.0.0 | 83,227 | 82,600 | 43,300 | 66,769 | 71% |
| 11 | koa | 3.2.1 | 80,530 | 80,186 | 40,454 | 63,925 | 68% |
| 12 | hapi | 21.4.10 | 76,088 | 72,890 | 32,779 | 56,649 | 61% |
| 13 | tinyhttp | 3.0.11 | 57,273 | 57,004 | 36,830 | 49,357 | 53% |
| 14 | express | 5.3.0 | 22,377 | 22,033 | 15,171 | 19,557 | 21% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 241,520 | 3.62 | 5.00 | 32.25 | 4.4 | 78 | 0 | 214% |
| 2 | uws | 200,624 | 4.35 | 7.00 | 30.04 | 4.5 | 57 | 0 | 177% |
| 3 | **kidlat** | 173,126 | 5.19 | 8.00 | 32.53 | 5.4 | 63 | 0 | 153% |
| 4 | 0http | 124,299 | 7.56 | 11.00 | 22.17 | 8.3 | 99 | 0 | 110% |
| 5 | polka | 117,696 | 7.97 | 12.00 | 20.99 | 8.6 | 101 | 0 | 104% |
| 6 | fastify | 116,379 | 8.05 | 12.00 | 20.86 | 8.6 | 106 | 0 | 103% |
| 7 | hono | 113,842 | 8.28 | 13.00 | 18.67 | 8.9 | 104 | 0 | 101% |
| 8 | node-http | 113,123 | 8.31 | 13.00 | 22.22 | 8.9 | 105 | 0 | 100% |
| 9 | h3 | 111,907 | 8.46 | 13.00 | 19.64 | 9.0 | 107 | 0 | 99% |
| 10 | restify | 83,227 | 11.44 | 23.00 | 15.00 | 12.1 | 114 | 0 | 74% |
| 11 | koa | 80,530 | 12.00 | 23.00 | 14.36 | 12.5 | 115 | 0 | 71% |
| 12 | hapi | 76,088 | 12.77 | 23.00 | 16.98 | 13.4 | 125 | 0 | 67% |
| 13 | tinyhttp | 57,273 | 16.98 | 32.00 | 9.67 | 27.8 | 183 | 0 | 51% |
| 14 | express | 22,377 | 44.17 | 86.00 | 3.99 | 52.0 | 188 | 0 | 20% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 230,752 | 3.99 | 6.00 | 29.49 | 4.6 | 78 | 0 | 204% |
| 2 | uws | 202,019 | 4.30 | 6.00 | 29.09 | 4.5 | 59 | 0 | 178% |
| 3 | **kidlat** | 170,883 | 5.23 | 8.00 | 31.12 | 5.4 | 63 | 0 | 151% |
| 4 | 0http | 119,312 | 7.90 | 11.00 | 20.59 | 8.8 | 104 | 0 | 105% |
| 5 | fastify | 115,210 | 8.15 | 12.00 | 20.00 | 8.7 | 111 | 0 | 102% |
| 6 | node-http | 113,290 | 8.31 | 13.00 | 21.50 | 8.9 | 109 | 0 | 100% |
| 7 | polka | 110,837 | 8.56 | 14.00 | 19.13 | 9.1 | 106 | 0 | 98% |
| 8 | hono | 110,043 | 8.62 | 16.00 | 17.42 | 9.1 | 108 | 0 | 97% |
| 9 | h3 | 106,141 | 8.85 | 14.00 | 18.02 | 9.5 | 112 | 0 | 94% |
| 10 | restify | 82,600 | 11.61 | 22.00 | 14.42 | 12.2 | 124 | 0 | 73% |
| 11 | koa | 80,186 | 12.05 | 23.00 | 13.84 | 12.6 | 124 | 0 | 71% |
| 12 | hapi | 72,890 | 13.18 | 24.00 | 15.85 | 14.0 | 134 | 0 | 64% |
| 13 | tinyhttp | 57,004 | 17.04 | 31.00 | 9.30 | 27.6 | 182 | 0 | 50% |
| 14 | express | 22,033 | 44.86 | 84.00 | 3.80 | 52.6 | 187 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 205,210 | 4.25 | 7.00 | 102.17 | 4.8 | 67 | 0 | 322% |
| 2 | uws | 185,264 | 4.87 | 8.00 | 85.17 | 5.7 | 67 | 0 | 290% |
| 3 | hyper-express | 108,730 | 8.79 | 11.00 | 48.22 | 9.7 | 99 | 0 | 170% |
| 4 | node-http | 63,822 | 15.19 | 35.00 | 32.32 | 16.1 | 109 | 0 | 100% |
| 5 | 0http | 62,242 | 15.57 | 34.00 | 30.39 | 17.0 | 117 | 0 | 98% |
| 6 | fastify | 59,242 | 16.38 | 38.00 | 28.98 | 17.3 | 111 | 0 | 93% |
| 7 | h3 | 59,110 | 16.39 | 37.00 | 28.69 | 17.3 | 112 | 0 | 93% |
| 8 | hono | 58,298 | 16.71 | 38.00 | 27.63 | 17.6 | 109 | 0 | 91% |
| 9 | polka | 56,481 | 17.23 | 39.00 | 27.58 | 18.3 | 108 | 0 | 88% |
| 10 | restify | 43,300 | 22.62 | 50.00 | 21.23 | 23.7 | 115 | 0 | 68% |
| 11 | koa | 40,454 | 24.20 | 53.00 | 19.75 | 25.4 | 116 | 0 | 63% |
| 12 | tinyhttp | 36,830 | 26.65 | 58.00 | 20.55 | 40.1 | 190 | 0 | 58% |
| 13 | hapi | 32,779 | 30.01 | 64.00 | 16.79 | 31.1 | 162 | 0 | 51% |
| 14 | express | 15,171 | 65.37 | 85.00 | 7.41 | 76.1 | 188 | 0 | 24% |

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
