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
Run on 12/24/2026, 16:36:38 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 194,765 | 196,134 | 185,184 | 191,965 | 206% |
| 2 | **kidlat** | 2.6.0 | 171,741 | 171,200 | 207,037 | 182,589 | 196% |
| 3 | hyper-express | 7.0.2 | 233,766 | 225,709 | 102,278 | 175,403 | 188% |
| 4 | node-http | 22.24.0 | 113,000 | 112,731 | 63,358 | 93,105 | 100% |
| 5 | hono | 4.13.13 | 113,912 | 110,210 | 57,876 | 89,901 | 97% |
| 6 | polka | 0.5.2 | 116,850 | 109,776 | 56,621 | 89,888 | 97% |
| 7 | fastify | 5.12.7 | 111,832 | 109,490 | 58,616 | 89,533 | 96% |
| 8 | h3 | 2.0.2 | 109,797 | 103,792 | 60,434 | 88,311 | 95% |
| 9 | 0http | 5.2.0 | 99,229 | 97,594 | 52,614 | 79,871 | 86% |
| 10 | restify | 12.0.0 | 82,277 | 81,654 | 43,140 | 66,178 | 71% |
| 11 | koa | 3.2.1 | 80,386 | 81,165 | 41,417 | 64,651 | 69% |
| 12 | hapi | 21.4.10 | 76,243 | 72,023 | 32,332 | 56,204 | 60% |
| 13 | tinyhttp | 3.0.11 | 57,965 | 57,570 | 35,583 | 49,151 | 53% |
| 14 | express | 5.3.0 | 21,822 | 21,405 | 14,686 | 19,001 | 20% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 233,766 | 3.88 | 6.00 | 31.21 | 4.5 | 71 | 0 | 207% |
| 2 | uws | 194,765 | 4.67 | 7.00 | 29.16 | 4.6 | 57 | 0 | 172% |
| 3 | **kidlat** | 171,741 | 5.22 | 8.00 | 32.27 | 5.4 | 63 | 0 | 152% |
| 4 | polka | 116,850 | 8.03 | 12.00 | 20.84 | 8.6 | 101 | 0 | 103% |
| 5 | hono | 113,912 | 8.26 | 13.00 | 18.69 | 8.9 | 107 | 0 | 101% |
| 6 | node-http | 113,000 | 8.36 | 13.00 | 22.20 | 8.9 | 102 | 0 | 100% |
| 7 | fastify | 111,832 | 8.46 | 12.00 | 20.05 | 9.0 | 109 | 0 | 99% |
| 8 | h3 | 109,797 | 8.62 | 15.00 | 19.27 | 9.2 | 107 | 0 | 97% |
| 9 | 0http | 99,229 | 9.60 | 20.00 | 17.70 | 14.1 | 140 | 0 | 88% |
| 10 | restify | 82,277 | 11.61 | 21.00 | 14.83 | 12.3 | 113 | 0 | 73% |
| 11 | koa | 80,386 | 12.00 | 23.00 | 14.34 | 12.5 | 118 | 0 | 71% |
| 12 | hapi | 76,243 | 12.69 | 23.00 | 17.01 | 13.4 | 120 | 0 | 67% |
| 13 | tinyhttp | 57,965 | 16.75 | 32.00 | 9.78 | 27.6 | 188 | 0 | 51% |
| 14 | express | 21,822 | 45.31 | 86.00 | 3.89 | 54.7 | 188 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 225,709 | 4.02 | 6.00 | 28.84 | 4.7 | 79 | 0 | 200% |
| 2 | uws | 196,134 | 4.59 | 7.00 | 28.24 | 4.6 | 59 | 0 | 174% |
| 3 | **kidlat** | 171,200 | 5.23 | 8.00 | 31.18 | 5.4 | 64 | 0 | 152% |
| 4 | node-http | 112,731 | 8.37 | 13.00 | 21.39 | 8.9 | 107 | 0 | 100% |
| 5 | hono | 110,210 | 8.60 | 14.00 | 17.45 | 9.1 | 112 | 0 | 98% |
| 6 | polka | 109,776 | 8.63 | 14.00 | 18.95 | 9.2 | 107 | 0 | 97% |
| 7 | fastify | 109,490 | 8.64 | 13.00 | 19.00 | 9.2 | 113 | 0 | 97% |
| 8 | h3 | 103,792 | 9.07 | 14.00 | 17.62 | 9.7 | 111 | 0 | 92% |
| 9 | 0http | 97,594 | 9.76 | 21.00 | 16.84 | 14.2 | 142 | 0 | 87% |
| 10 | restify | 81,654 | 11.71 | 21.00 | 14.25 | 12.3 | 124 | 0 | 72% |
| 11 | koa | 81,165 | 11.94 | 20.00 | 14.01 | 12.4 | 127 | 0 | 72% |
| 12 | hapi | 72,023 | 13.36 | 25.00 | 15.66 | 14.2 | 137 | 0 | 64% |
| 13 | tinyhttp | 57,570 | 16.88 | 31.00 | 9.39 | 27.8 | 188 | 0 | 51% |
| 14 | express | 21,405 | 46.21 | 86.00 | 3.69 | 55.4 | 188 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 207,037 | 4.19 | 7.00 | 103.07 | 4.7 | 68 | 0 | 327% |
| 2 | uws | 185,184 | 4.93 | 8.00 | 85.13 | 5.7 | 67 | 0 | 292% |
| 3 | hyper-express | 102,278 | 9.26 | 12.00 | 45.36 | 10.4 | 99 | 0 | 161% |
| 4 | node-http | 63,358 | 15.29 | 35.00 | 32.08 | 16.2 | 111 | 0 | 100% |
| 5 | h3 | 60,434 | 16.01 | 36.00 | 29.34 | 17.0 | 114 | 0 | 95% |
| 6 | fastify | 58,616 | 16.55 | 38.00 | 28.68 | 17.5 | 111 | 0 | 93% |
| 7 | hono | 57,876 | 16.81 | 38.00 | 27.43 | 17.7 | 115 | 0 | 91% |
| 8 | polka | 56,621 | 17.15 | 39.00 | 27.65 | 18.3 | 106 | 0 | 89% |
| 9 | 0http | 52,614 | 18.51 | 39.00 | 25.69 | 26.7 | 168 | 0 | 83% |
| 10 | restify | 43,140 | 22.67 | 50.00 | 21.15 | 23.8 | 119 | 0 | 68% |
| 11 | koa | 41,417 | 23.63 | 51.00 | 20.22 | 24.9 | 113 | 0 | 65% |
| 12 | tinyhttp | 35,583 | 27.60 | 60.00 | 19.85 | 42.9 | 200 | 0 | 56% |
| 13 | hapi | 32,332 | 30.41 | 65.00 | 16.56 | 31.6 | 137 | 0 | 51% |
| 14 | express | 14,686 | 67.55 | 88.00 | 7.17 | 81.0 | 189 | 0 | 23% |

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
