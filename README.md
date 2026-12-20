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
Run on 12/20/2026, 15:50:38 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 99,260 | 97,613 | 104,195 | 100,318 | 312% |
| 2 | uws | 20.71.0 | 96,904 | 102,378 | 88,123 | 95,619 | 297% |
| 3 | hyper-express | 7.0.2 | 107,448 | 101,448 | 43,674 | 78,082 | 243% |
| 4 | 0http | 5.2.0 | 51,421 | 49,207 | 20,786 | 37,467 | 116% |
| 5 | node-http | 22.24.0 | 42,403 | 43,089 | 18,257 | 32,190 | 100% |
| 6 | fastify | 5.12.7 | 42,618 | 41,440 | 17,004 | 31,083 | 97% |
| 7 | h3 | 2.0.2 | 41,514 | 38,861 | 16,581 | 29,907 | 93% |
| 8 | hono | 4.13.13 | 41,155 | 40,326 | 16,107 | 29,900 | 93% |
| 9 | polka | 0.5.2 | 43,120 | 39,773 | 15,406 | 29,784 | 93% |
| 10 | restify | 12.0.0 | 31,260 | 31,482 | 12,094 | 22,832 | 71% |
| 11 | koa | 3.2.1 | 30,584 | 30,176 | 10,748 | 21,486 | 67% |
| 12 | tinyhttp | 3.0.11 | 23,046 | 22,715 | 11,857 | 18,377 | 57% |
| 13 | hapi | 21.4.10 | 26,588 | 25,831 | 8,382 | 17,922 | 56% |
| 14 | express | 5.3.0 | 11,051 | 11,024 | 5,882 | 8,948 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 107,448 | 8.86 | 15.00 | 14.35 | 9.5 | 71 | 0 | 253% |
| 2 | **kidlat** | 99,260 | 9.61 | 17.00 | 18.65 | 9.6 | 62 | 0 | 234% |
| 3 | uws | 96,904 | 9.87 | 17.00 | 14.51 | 9.3 | 57 | 0 | 229% |
| 4 | 0http | 51,421 | 18.94 | 32.00 | 9.17 | 19.7 | 101 | 0 | 121% |
| 5 | polka | 43,120 | 22.68 | 44.00 | 7.69 | 23.3 | 101 | 0 | 102% |
| 6 | fastify | 42,618 | 22.96 | 40.00 | 7.64 | 23.6 | 103 | 0 | 101% |
| 7 | node-http | 42,403 | 23.08 | 45.00 | 8.33 | 23.7 | 104 | 0 | 100% |
| 8 | h3 | 41,514 | 23.59 | 46.00 | 7.28 | 24.2 | 106 | 0 | 98% |
| 9 | hono | 41,155 | 23.80 | 53.00 | 6.75 | 24.4 | 103 | 0 | 97% |
| 10 | restify | 31,260 | 31.49 | 63.00 | 5.63 | 32.2 | 113 | 0 | 74% |
| 11 | koa | 30,584 | 32.19 | 59.00 | 5.45 | 32.9 | 116 | 0 | 72% |
| 12 | hapi | 26,588 | 37.10 | 65.00 | 5.93 | 38.1 | 117 | 0 | 63% |
| 13 | tinyhttp | 23,046 | 42.87 | 84.00 | 3.89 | 58.3 | 172 | 0 | 54% |
| 14 | express | 11,051 | 89.91 | 135.00 | 1.97 | 102.5 | 156 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 102,378 | 9.29 | 16.00 | 14.74 | 9.0 | 57 | 0 | 238% |
| 2 | hyper-express | 101,448 | 9.37 | 17.00 | 12.96 | 10.0 | 79 | 0 | 235% |
| 3 | **kidlat** | 97,613 | 9.71 | 17.00 | 17.78 | 9.7 | 62 | 0 | 227% |
| 4 | 0http | 49,207 | 19.82 | 40.00 | 8.50 | 20.7 | 107 | 0 | 114% |
| 5 | node-http | 43,089 | 22.70 | 38.00 | 8.18 | 23.3 | 110 | 0 | 100% |
| 6 | fastify | 41,440 | 23.64 | 46.00 | 7.19 | 24.2 | 108 | 0 | 96% |
| 7 | hono | 40,326 | 24.29 | 43.00 | 6.38 | 24.9 | 108 | 0 | 94% |
| 8 | polka | 39,773 | 24.64 | 52.00 | 6.87 | 25.2 | 107 | 0 | 92% |
| 9 | h3 | 38,861 | 25.23 | 51.00 | 6.60 | 25.8 | 110 | 0 | 90% |
| 10 | restify | 31,482 | 31.26 | 59.00 | 5.49 | 31.9 | 124 | 0 | 73% |
| 11 | koa | 30,176 | 32.63 | 60.00 | 5.21 | 33.3 | 125 | 0 | 70% |
| 12 | hapi | 25,831 | 38.20 | 66.00 | 5.62 | 39.1 | 137 | 0 | 60% |
| 13 | tinyhttp | 22,715 | 43.52 | 86.00 | 3.70 | 59.2 | 172 | 0 | 53% |
| 14 | express | 11,024 | 90.14 | 120.00 | 1.90 | 101.7 | 160 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 104,195 | 9.22 | 17.00 | 51.87 | 9.4 | 63 | 0 | 571% |
| 2 | uws | 88,123 | 10.78 | 20.00 | 40.51 | 11.6 | 66 | 0 | 483% |
| 3 | hyper-express | 43,674 | 22.38 | 36.00 | 19.37 | 23.4 | 100 | 0 | 239% |
| 4 | 0http | 20,786 | 47.59 | 100.00 | 10.15 | 49.4 | 111 | 0 | 114% |
| 5 | node-http | 18,257 | 54.25 | 79.00 | 9.25 | 55.6 | 107 | 0 | 100% |
| 6 | fastify | 17,004 | 58.27 | 95.00 | 8.32 | 59.4 | 114 | 0 | 93% |
| 7 | h3 | 16,581 | 59.77 | 85.00 | 8.05 | 61.1 | 109 | 0 | 91% |
| 8 | hono | 16,107 | 61.54 | 91.00 | 7.63 | 62.9 | 105 | 0 | 88% |
| 9 | polka | 15,406 | 64.37 | 95.00 | 7.52 | 66.0 | 99 | 0 | 84% |
| 10 | restify | 12,094 | 82.10 | 121.00 | 5.93 | 83.9 | 111 | 0 | 66% |
| 11 | tinyhttp | 11,857 | 83.79 | 111.00 | 6.62 | 104.1 | 176 | 0 | 65% |
| 12 | koa | 10,748 | 92.46 | 131.00 | 5.25 | 94.5 | 111 | 0 | 59% |
| 13 | hapi | 8,382 | 118.66 | 159.00 | 4.29 | 120.4 | 142 | 0 | 46% |
| 14 | express | 5,882 | 169.20 | 212.00 | 2.87 | 186.0 | 161 | 0 | 32% |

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
