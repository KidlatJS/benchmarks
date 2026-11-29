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
Run on 11/29/2026, 16:32:14 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 185,341 | 184,874 | 193,193 | 187,764 | 261% |
| 2 | uws | 20.71.0 | 197,254 | 196,618 | 169,856 | 187,461 | 261% |
| 3 | hyper-express | 7.0.2 | 189,283 | 181,728 | 101,587 | 151,748 | 211% |
| 4 | node-http | 22.23.5 | 84,058 | 86,963 | 50,674 | 71,818 | 100% |
| 5 | polka | 0.5.2 | 86,578 | 82,966 | 46,843 | 69,553 | 97% |
| 6 | h3 | 2.0.2 | 83,768 | 81,486 | 47,431 | 68,666 | 96% |
| 7 | fastify | 5.12.7 | 82,517 | 81,341 | 47,205 | 68,173 | 95% |
| 8 | hono | 4.13.13 | 79,013 | 77,590 | 46,680 | 65,899 | 92% |
| 9 | 0http | 5.2.0 | 70,819 | 69,077 | 40,051 | 58,081 | 81% |
| 10 | restify | 12.0.0 | 69,387 | 68,572 | 37,670 | 56,382 | 79% |
| 11 | koa | 3.2.1 | 66,821 | 63,371 | 34,837 | 52,838 | 74% |
| 12 | hapi | 21.4.10 | 62,346 | 61,133 | 29,637 | 48,340 | 67% |
| 13 | tinyhttp | 3.0.11 | 50,361 | 50,737 | 31,488 | 43,170 | 60% |
| 14 | express | 5.3.0 | 22,027 | 21,649 | 15,899 | 19,645 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 197,254 | 4.48 | 7.00 | 29.53 | 4.9 | 58 | 0 | 235% |
| 2 | hyper-express | 189,283 | 4.97 | 7.00 | 25.27 | 5.4 | 79 | 0 | 225% |
| 3 | **kidlat** | 185,341 | 5.00 | 7.00 | 34.82 | 5.1 | 63 | 0 | 220% |
| 4 | polka | 86,578 | 11.05 | 22.00 | 15.44 | 11.6 | 102 | 0 | 103% |
| 5 | node-http | 84,058 | 11.40 | 22.00 | 16.51 | 12.0 | 105 | 0 | 100% |
| 6 | h3 | 83,768 | 11.45 | 22.00 | 14.70 | 12.0 | 103 | 0 | 100% |
| 7 | fastify | 82,517 | 11.63 | 23.00 | 14.79 | 12.2 | 104 | 0 | 98% |
| 8 | hono | 79,013 | 12.18 | 23.00 | 12.96 | 12.7 | 105 | 0 | 94% |
| 9 | 0http | 70,819 | 13.62 | 28.00 | 12.63 | 18.3 | 153 | 0 | 84% |
| 10 | restify | 69,387 | 13.91 | 28.00 | 12.51 | 14.5 | 116 | 0 | 83% |
| 11 | koa | 66,821 | 14.47 | 29.00 | 11.92 | 15.1 | 120 | 0 | 79% |
| 12 | hapi | 62,346 | 15.56 | 31.00 | 13.91 | 16.3 | 133 | 0 | 74% |
| 13 | tinyhttp | 50,361 | 19.36 | 39.00 | 8.50 | 30.2 | 196 | 0 | 60% |
| 14 | express | 22,027 | 44.88 | 82.00 | 3.93 | 53.7 | 194 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 196,618 | 4.56 | 6.00 | 28.31 | 5.0 | 60 | 0 | 226% |
| 2 | **kidlat** | 184,874 | 5.04 | 7.00 | 33.67 | 5.2 | 64 | 0 | 213% |
| 3 | hyper-express | 181,728 | 5.09 | 7.00 | 23.22 | 5.6 | 79 | 0 | 209% |
| 4 | node-http | 86,963 | 11.00 | 21.00 | 16.50 | 11.5 | 110 | 0 | 100% |
| 5 | polka | 82,966 | 11.57 | 23.00 | 14.32 | 12.1 | 108 | 0 | 95% |
| 6 | h3 | 81,486 | 11.76 | 24.00 | 13.83 | 12.3 | 109 | 0 | 94% |
| 7 | fastify | 81,341 | 11.79 | 24.00 | 14.12 | 12.3 | 109 | 0 | 94% |
| 8 | hono | 77,590 | 12.38 | 26.00 | 12.28 | 12.9 | 110 | 0 | 89% |
| 9 | 0http | 69,077 | 13.98 | 29.00 | 11.92 | 18.6 | 153 | 0 | 79% |
| 10 | restify | 68,572 | 14.07 | 28.00 | 11.97 | 14.7 | 127 | 0 | 79% |
| 11 | koa | 63,371 | 15.27 | 30.00 | 10.94 | 15.9 | 130 | 0 | 73% |
| 12 | hapi | 61,133 | 15.87 | 32.00 | 13.29 | 16.6 | 132 | 0 | 70% |
| 13 | tinyhttp | 50,737 | 19.21 | 39.00 | 8.27 | 30.4 | 196 | 0 | 58% |
| 14 | express | 21,649 | 45.67 | 82.00 | 3.74 | 54.5 | 194 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 193,193 | 4.61 | 11.00 | 96.18 | 5.1 | 69 | 0 | 381% |
| 2 | uws | 169,856 | 5.28 | 8.00 | 78.08 | 6.1 | 68 | 0 | 335% |
| 3 | hyper-express | 101,587 | 9.35 | 13.00 | 45.04 | 10.4 | 102 | 0 | 200% |
| 4 | node-http | 50,674 | 19.24 | 42.00 | 25.66 | 20.1 | 106 | 0 | 100% |
| 5 | h3 | 47,431 | 20.57 | 47.00 | 23.02 | 21.4 | 114 | 0 | 94% |
| 6 | fastify | 47,205 | 20.68 | 48.00 | 23.09 | 21.7 | 109 | 0 | 93% |
| 7 | polka | 46,843 | 20.85 | 48.00 | 22.87 | 21.9 | 106 | 0 | 92% |
| 8 | hono | 46,680 | 20.93 | 48.00 | 22.12 | 21.8 | 116 | 0 | 92% |
| 9 | 0http | 40,051 | 24.47 | 52.00 | 19.56 | 33.8 | 175 | 0 | 79% |
| 10 | restify | 37,670 | 26.06 | 59.00 | 18.46 | 27.0 | 118 | 0 | 74% |
| 11 | koa | 34,837 | 28.20 | 65.00 | 17.01 | 29.5 | 117 | 0 | 69% |
| 12 | tinyhttp | 31,488 | 31.25 | 67.00 | 17.57 | 46.6 | 206 | 0 | 62% |
| 13 | hapi | 29,637 | 33.23 | 75.00 | 15.18 | 34.4 | 134 | 0 | 58% |
| 14 | express | 15,899 | 62.34 | 88.00 | 7.76 | 74.7 | 196 | 0 | 31% |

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
