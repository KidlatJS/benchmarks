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
Run on 12/27/2026, 22:25:25 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 100,592 | 98,915 | 105,720 | 101,702 | 320% |
| 2 | uws | 20.71.0 | 107,594 | 111,272 | 86,184 | 101,049 | 318% |
| 3 | hyper-express | 7.0.2 | 103,482 | 97,322 | 43,793 | 76,119 | 239% |
| 4 | 0http | 5.2.0 | 42,753 | 43,054 | 19,107 | 32,763 | 103% |
| 5 | node-http | 22.24.0 | 42,898 | 43,105 | 17,424 | 31,820 | 100% |
| 6 | fastify | 5.12.7 | 41,911 | 41,546 | 16,639 | 30,713 | 97% |
| 7 | h3 | 2.0.2 | 40,695 | 38,883 | 16,808 | 29,850 | 94% |
| 8 | polka | 0.5.2 | 42,144 | 40,850 | 15,243 | 29,717 | 93% |
| 9 | hono | 4.13.13 | 40,850 | 39,523 | 15,916 | 29,509 | 93% |
| 10 | restify | 12.0.0 | 31,074 | 30,612 | 11,637 | 22,286 | 70% |
| 11 | koa | 3.2.1 | 29,476 | 28,996 | 10,477 | 20,766 | 65% |
| 12 | hapi | 21.4.10 | 30,031 | 28,769 | 9,023 | 19,828 | 62% |
| 13 | tinyhttp | 3.0.11 | 22,950 | 22,457 | 11,690 | 18,196 | 57% |
| 14 | express | 5.3.0 | 10,606 | 10,490 | 5,967 | 8,724 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 107,594 | 8.82 | 13.00 | 16.11 | 8.7 | 57 | 0 | 251% |
| 2 | hyper-express | 103,482 | 9.27 | 17.00 | 13.82 | 9.8 | 70 | 0 | 241% |
| 3 | **kidlat** | 100,592 | 9.46 | 15.00 | 18.90 | 9.5 | 63 | 0 | 234% |
| 4 | node-http | 42,898 | 22.80 | 40.00 | 8.43 | 23.4 | 105 | 0 | 100% |
| 5 | 0http | 42,753 | 22.89 | 54.00 | 7.62 | 29.6 | 145 | 0 | 100% |
| 6 | polka | 42,144 | 23.22 | 51.00 | 7.52 | 23.8 | 102 | 0 | 98% |
| 7 | fastify | 41,911 | 23.35 | 49.00 | 7.51 | 24.0 | 107 | 0 | 98% |
| 8 | hono | 40,850 | 23.98 | 45.00 | 6.70 | 24.6 | 105 | 0 | 95% |
| 9 | h3 | 40,695 | 24.08 | 53.00 | 7.14 | 24.7 | 105 | 0 | 95% |
| 10 | restify | 31,074 | 31.68 | 63.00 | 5.60 | 32.4 | 113 | 0 | 72% |
| 11 | hapi | 30,031 | 32.79 | 61.00 | 6.70 | 33.8 | 120 | 0 | 70% |
| 12 | koa | 29,476 | 33.42 | 62.00 | 5.26 | 34.2 | 120 | 0 | 69% |
| 13 | tinyhttp | 22,950 | 43.05 | 86.00 | 3.87 | 58.8 | 174 | 0 | 53% |
| 14 | express | 10,606 | 93.68 | 132.00 | 1.89 | 106.4 | 156 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 111,272 | 8.51 | 15.00 | 16.02 | 8.6 | 59 | 0 | 258% |
| 2 | **kidlat** | 98,915 | 9.60 | 16.00 | 18.02 | 9.7 | 64 | 0 | 229% |
| 3 | hyper-express | 97,322 | 9.70 | 20.00 | 12.44 | 10.4 | 78 | 0 | 226% |
| 4 | node-http | 43,105 | 22.69 | 37.00 | 8.18 | 23.3 | 110 | 0 | 100% |
| 5 | 0http | 43,054 | 22.74 | 50.00 | 7.43 | 29.4 | 145 | 0 | 100% |
| 6 | fastify | 41,546 | 23.57 | 48.00 | 7.21 | 24.2 | 112 | 0 | 96% |
| 7 | polka | 40,850 | 23.98 | 44.00 | 7.05 | 24.6 | 108 | 0 | 95% |
| 8 | hono | 39,523 | 24.79 | 52.00 | 6.26 | 25.4 | 110 | 0 | 92% |
| 9 | h3 | 38,883 | 25.22 | 47.00 | 6.60 | 25.8 | 110 | 0 | 90% |
| 10 | restify | 30,612 | 32.15 | 62.00 | 5.34 | 32.8 | 124 | 0 | 71% |
| 11 | koa | 28,996 | 33.98 | 63.00 | 5.00 | 34.7 | 129 | 0 | 67% |
| 12 | hapi | 28,769 | 34.23 | 65.00 | 6.26 | 35.1 | 138 | 0 | 67% |
| 13 | tinyhttp | 22,457 | 44.02 | 85.00 | 3.66 | 60.0 | 174 | 0 | 52% |
| 14 | express | 10,490 | 94.71 | 125.00 | 1.81 | 106.9 | 156 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 105,720 | 9.01 | 16.00 | 52.63 | 9.3 | 68 | 0 | 607% |
| 2 | uws | 86,184 | 11.10 | 20.00 | 39.62 | 11.9 | 67 | 0 | 495% |
| 3 | hyper-express | 43,793 | 22.36 | 36.00 | 19.42 | 23.3 | 101 | 0 | 251% |
| 4 | 0http | 19,107 | 51.81 | 106.00 | 9.33 | 63.9 | 161 | 0 | 110% |
| 5 | node-http | 17,424 | 56.86 | 82.00 | 8.82 | 58.1 | 109 | 0 | 100% |
| 6 | h3 | 16,808 | 58.96 | 88.00 | 8.16 | 60.3 | 111 | 0 | 96% |
| 7 | fastify | 16,639 | 59.56 | 87.00 | 8.14 | 60.9 | 114 | 0 | 95% |
| 8 | hono | 15,916 | 62.29 | 87.00 | 7.54 | 63.7 | 104 | 0 | 91% |
| 9 | polka | 15,243 | 65.06 | 90.00 | 7.44 | 66.7 | 100 | 0 | 87% |
| 10 | tinyhttp | 11,690 | 84.96 | 116.00 | 6.52 | 105.1 | 178 | 0 | 67% |
| 11 | restify | 11,637 | 85.35 | 125.00 | 5.70 | 87.2 | 112 | 0 | 67% |
| 12 | koa | 10,477 | 94.86 | 130.00 | 5.12 | 96.9 | 113 | 0 | 60% |
| 13 | hapi | 9,023 | 110.19 | 148.00 | 4.62 | 112.0 | 138 | 0 | 52% |
| 14 | express | 5,967 | 166.77 | 209.00 | 2.91 | 184.6 | 157 | 0 | 34% |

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
