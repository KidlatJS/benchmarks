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
Run on 12/05/2026, 00:48:42 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 176,224 | 180,931 | 186,358 | 181,124 | 252% |
| 2 | uws | 20.71.0 | 188,442 | 187,766 | 165,706 | 180,320 | 251% |
| 3 | hyper-express | 7.0.2 | 186,080 | 176,161 | 105,902 | 151,416 | 211% |
| 4 | node-http | 22.23.5 | 88,555 | 85,920 | 48,855 | 71,902 | 100% |
| 5 | fastify | 5.12.7 | 81,136 | 85,275 | 51,458 | 70,875 | 99% |
| 6 | hono | 4.13.13 | 74,699 | 80,456 | 46,542 | 65,399 | 91% |
| 7 | h3 | 2.0.2 | 78,072 | 75,477 | 46,301 | 64,858 | 90% |
| 8 | polka | 0.5.2 | 79,130 | 77,176 | 44,000 | 64,529 | 90% |
| 9 | 0http | 5.2.0 | 74,938 | 74,810 | 44,319 | 62,866 | 87% |
| 10 | restify | 12.0.0 | 69,976 | 68,454 | 38,851 | 57,093 | 79% |
| 11 | koa | 3.2.1 | 66,240 | 66,207 | 33,531 | 52,782 | 73% |
| 12 | hapi | 21.4.10 | 58,158 | 57,494 | 29,436 | 46,171 | 64% |
| 13 | tinyhttp | 3.0.11 | 45,981 | 46,143 | 30,620 | 40,200 | 56% |
| 14 | express | 5.3.0 | 22,293 | 21,871 | 16,514 | 20,043 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 188,442 | 4.84 | 7.00 | 28.21 | 5.1 | 57 | 0 | 213% |
| 2 | hyper-express | 186,080 | 5.06 | 7.00 | 24.84 | 5.5 | 79 | 0 | 210% |
| 3 | **kidlat** | 176,224 | 5.22 | 7.00 | 33.11 | 5.3 | 63 | 0 | 199% |
| 4 | node-http | 88,555 | 10.81 | 21.00 | 17.40 | 11.3 | 106 | 0 | 100% |
| 5 | fastify | 81,136 | 11.83 | 23.00 | 14.55 | 12.4 | 108 | 0 | 92% |
| 6 | polka | 79,130 | 12.14 | 23.00 | 14.11 | 12.7 | 98 | 0 | 89% |
| 7 | h3 | 78,072 | 12.32 | 24.00 | 13.70 | 12.9 | 103 | 0 | 88% |
| 8 | 0http | 74,938 | 12.85 | 27.00 | 13.36 | 17.3 | 158 | 0 | 85% |
| 9 | hono | 74,699 | 12.88 | 25.00 | 12.25 | 13.5 | 106 | 0 | 84% |
| 10 | restify | 69,976 | 13.77 | 27.00 | 12.61 | 14.4 | 114 | 0 | 79% |
| 11 | koa | 66,240 | 14.60 | 29.00 | 11.81 | 15.2 | 118 | 0 | 75% |
| 12 | hapi | 58,158 | 16.70 | 33.00 | 12.98 | 17.6 | 127 | 0 | 66% |
| 13 | tinyhttp | 45,981 | 21.25 | 43.00 | 7.76 | 33.1 | 190 | 0 | 52% |
| 14 | express | 22,293 | 44.33 | 83.00 | 3.98 | 53.1 | 194 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 187,766 | 4.87 | 7.00 | 27.04 | 5.2 | 59 | 0 | 219% |
| 2 | **kidlat** | 180,931 | 5.07 | 7.00 | 32.96 | 5.3 | 64 | 0 | 211% |
| 3 | hyper-express | 176,161 | 5.16 | 7.00 | 22.51 | 5.8 | 79 | 0 | 205% |
| 4 | node-http | 85,920 | 11.13 | 21.00 | 16.31 | 11.7 | 111 | 0 | 100% |
| 5 | fastify | 85,275 | 11.23 | 21.00 | 14.80 | 11.8 | 113 | 0 | 99% |
| 6 | hono | 80,456 | 11.93 | 24.00 | 12.74 | 12.5 | 111 | 0 | 94% |
| 7 | polka | 77,176 | 12.47 | 24.00 | 13.32 | 13.0 | 104 | 0 | 90% |
| 8 | h3 | 75,477 | 12.75 | 26.00 | 12.81 | 13.3 | 108 | 0 | 88% |
| 9 | 0http | 74,810 | 12.89 | 27.00 | 12.91 | 17.2 | 158 | 0 | 87% |
| 10 | restify | 68,454 | 14.09 | 28.00 | 11.95 | 14.7 | 125 | 0 | 80% |
| 11 | koa | 66,207 | 14.59 | 29.00 | 11.43 | 15.2 | 127 | 0 | 77% |
| 12 | hapi | 57,494 | 16.90 | 32.00 | 12.50 | 17.7 | 151 | 0 | 67% |
| 13 | tinyhttp | 46,143 | 21.18 | 42.00 | 7.52 | 33.8 | 191 | 0 | 54% |
| 14 | express | 21,871 | 45.20 | 81.00 | 3.78 | 53.7 | 194 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 186,358 | 4.91 | 7.00 | 92.77 | 5.2 | 68 | 0 | 381% |
| 2 | uws | 165,706 | 5.50 | 8.00 | 76.16 | 6.3 | 67 | 0 | 339% |
| 3 | hyper-express | 105,902 | 8.92 | 12.00 | 46.97 | 9.8 | 101 | 0 | 217% |
| 4 | fastify | 51,458 | 18.96 | 46.00 | 25.17 | 19.7 | 115 | 0 | 105% |
| 5 | node-http | 48,855 | 19.98 | 45.00 | 24.74 | 21.0 | 114 | 0 | 100% |
| 6 | hono | 46,542 | 20.99 | 48.00 | 22.06 | 21.8 | 109 | 0 | 95% |
| 7 | h3 | 46,301 | 21.09 | 47.00 | 22.47 | 22.1 | 105 | 0 | 95% |
| 8 | 0http | 44,319 | 22.06 | 46.00 | 21.64 | 30.3 | 168 | 0 | 91% |
| 9 | polka | 44,000 | 22.22 | 48.00 | 21.48 | 23.7 | 108 | 0 | 90% |
| 10 | restify | 38,851 | 25.25 | 58.00 | 19.04 | 26.2 | 117 | 0 | 80% |
| 11 | koa | 33,531 | 29.32 | 68.00 | 16.37 | 30.7 | 118 | 0 | 69% |
| 12 | tinyhttp | 30,620 | 32.16 | 69.00 | 17.08 | 48.7 | 197 | 0 | 63% |
| 13 | hapi | 29,436 | 33.46 | 72.00 | 15.07 | 34.8 | 152 | 0 | 60% |
| 14 | express | 16,514 | 60.02 | 87.00 | 8.06 | 71.6 | 194 | 0 | 34% |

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
