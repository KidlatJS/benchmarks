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
Run on 12/08/2026, 05:39:13 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 148,314 | 144,845 | 133,479 | 142,069 | 267% |
| 2 | **kidlat** | 2.6.0 | 133,606 | 134,470 | 146,560 | 138,088 | 259% |
| 3 | hyper-express | 7.0.2 | 149,456 | 141,962 | 72,315 | 115,338 | 217% |
| 4 | node-http | 22.23.5 | 67,669 | 67,968 | 32,856 | 53,265 | 100% |
| 5 | fastify | 5.12.7 | 65,997 | 65,508 | 29,913 | 50,570 | 95% |
| 6 | polka | 0.5.2 | 68,633 | 65,134 | 27,344 | 49,629 | 93% |
| 7 | h3 | 2.0.2 | 65,400 | 61,514 | 29,214 | 48,983 | 92% |
| 8 | hono | 4.13.13 | 65,175 | 62,836 | 28,502 | 48,872 | 92% |
| 9 | 0http | 5.2.0 | 61,887 | 57,429 | 31,103 | 47,993 | 90% |
| 10 | restify | 12.0.0 | 50,304 | 50,399 | 22,339 | 38,403 | 72% |
| 11 | koa | 3.2.1 | 49,385 | 49,278 | 19,637 | 36,289 | 68% |
| 12 | hapi | 21.4.10 | 44,314 | 42,473 | 15,011 | 30,457 | 57% |
| 13 | tinyhttp | 3.0.11 | 35,403 | 35,932 | 19,482 | 29,155 | 55% |
| 14 | express | 5.3.0 | 15,870 | 15,848 | 8,832 | 13,048 | 24% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 149,456 | 6.17 | 11.00 | 19.95 | 6.8 | 70 | 0 | 221% |
| 2 | uws | 148,314 | 6.27 | 10.00 | 22.21 | 6.4 | 58 | 0 | 219% |
| 3 | **kidlat** | 133,606 | 7.14 | 11.00 | 25.10 | 7.3 | 63 | 0 | 197% |
| 4 | polka | 68,633 | 14.09 | 25.00 | 12.24 | 14.7 | 102 | 0 | 101% |
| 5 | node-http | 67,669 | 14.30 | 28.00 | 13.29 | 14.9 | 105 | 0 | 100% |
| 6 | fastify | 65,997 | 14.64 | 28.00 | 11.83 | 15.2 | 103 | 0 | 98% |
| 7 | h3 | 65,400 | 14.78 | 28.00 | 11.48 | 15.4 | 108 | 0 | 97% |
| 8 | hono | 65,175 | 14.84 | 30.00 | 10.69 | 15.5 | 106 | 0 | 96% |
| 9 | 0http | 61,887 | 15.66 | 34.00 | 11.04 | 21.1 | 146 | 0 | 91% |
| 10 | restify | 50,304 | 19.38 | 42.00 | 9.07 | 20.0 | 114 | 0 | 74% |
| 11 | koa | 49,385 | 19.74 | 43.00 | 8.81 | 20.4 | 114 | 0 | 73% |
| 12 | hapi | 44,314 | 22.07 | 47.00 | 9.89 | 23.0 | 135 | 0 | 65% |
| 13 | tinyhttp | 35,403 | 27.74 | 59.00 | 5.98 | 41.1 | 174 | 0 | 52% |
| 14 | express | 15,870 | 62.49 | 86.00 | 2.83 | 73.4 | 153 | 0 | 23% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 144,845 | 6.44 | 10.00 | 20.86 | 6.5 | 59 | 0 | 213% |
| 2 | hyper-express | 141,962 | 6.48 | 11.00 | 18.14 | 7.2 | 78 | 0 | 209% |
| 3 | **kidlat** | 134,470 | 7.11 | 10.00 | 24.49 | 7.2 | 64 | 0 | 198% |
| 4 | node-http | 67,968 | 14.23 | 27.00 | 12.90 | 14.8 | 110 | 0 | 100% |
| 5 | fastify | 65,508 | 14.75 | 29.00 | 11.37 | 15.3 | 109 | 0 | 96% |
| 6 | polka | 65,134 | 14.84 | 29.00 | 11.24 | 15.4 | 108 | 0 | 96% |
| 7 | hono | 62,836 | 15.41 | 32.00 | 9.95 | 16.0 | 111 | 0 | 92% |
| 8 | h3 | 61,514 | 15.77 | 32.00 | 10.44 | 16.3 | 112 | 0 | 91% |
| 9 | 0http | 57,429 | 16.91 | 38.00 | 9.91 | 22.7 | 148 | 0 | 84% |
| 10 | restify | 50,399 | 19.35 | 38.00 | 8.80 | 20.0 | 124 | 0 | 74% |
| 11 | koa | 49,278 | 19.78 | 42.00 | 8.51 | 20.4 | 124 | 0 | 73% |
| 12 | hapi | 42,473 | 23.04 | 49.00 | 9.24 | 23.9 | 141 | 0 | 62% |
| 13 | tinyhttp | 35,932 | 27.33 | 56.00 | 5.86 | 40.6 | 174 | 0 | 53% |
| 14 | express | 15,848 | 62.56 | 85.00 | 2.74 | 73.0 | 167 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 146,560 | 6.28 | 11.00 | 72.96 | 6.7 | 65 | 0 | 446% |
| 2 | uws | 133,479 | 7.14 | 12.00 | 61.35 | 7.7 | 67 | 0 | 406% |
| 3 | hyper-express | 72,315 | 13.33 | 22.00 | 32.07 | 14.4 | 100 | 0 | 220% |
| 4 | node-http | 32,856 | 29.92 | 63.00 | 16.64 | 31.0 | 108 | 0 | 100% |
| 5 | 0http | 31,103 | 31.65 | 73.00 | 15.19 | 42.8 | 168 | 0 | 95% |
| 6 | fastify | 29,913 | 32.92 | 68.00 | 14.63 | 34.0 | 112 | 0 | 91% |
| 7 | h3 | 29,214 | 33.71 | 71.00 | 14.18 | 34.8 | 110 | 0 | 89% |
| 8 | hono | 28,502 | 34.58 | 71.00 | 13.51 | 35.7 | 111 | 0 | 87% |
| 9 | polka | 27,344 | 36.06 | 73.00 | 13.35 | 37.3 | 104 | 0 | 83% |
| 10 | restify | 22,339 | 44.24 | 79.00 | 10.95 | 45.6 | 115 | 0 | 68% |
| 11 | koa | 19,637 | 50.40 | 84.00 | 9.59 | 51.6 | 136 | 0 | 60% |
| 12 | tinyhttp | 19,482 | 50.81 | 82.00 | 10.87 | 69.1 | 178 | 0 | 59% |
| 13 | hapi | 15,011 | 66.08 | 100.00 | 7.69 | 67.6 | 142 | 0 | 46% |
| 14 | express | 8,832 | 112.59 | 147.00 | 4.31 | 128.7 | 168 | 0 | 27% |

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
