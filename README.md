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
Run on 12/01/2026, 18:34:58 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 199,690 | 201,616 | 166,362 | 188,500 | 285% |
| 2 | **kidlat** | 2.6.0 | 181,642 | 187,872 | 191,693 | 187,023 | 283% |
| 3 | hyper-express | 7.0.2 | 180,701 | 174,739 | 101,330 | 147,354 | 223% |
| 4 | fastify | 5.12.7 | 82,122 | 81,432 | 48,521 | 68,716 | 104% |
| 5 | node-http | 22.23.5 | 79,246 | 78,035 | 46,843 | 66,167 | 100% |
| 6 | h3 | 2.0.2 | 77,622 | 78,120 | 47,528 | 66,054 | 100% |
| 7 | hono | 4.13.13 | 81,155 | 78,853 | 44,555 | 65,818 | 99% |
| 8 | polka | 0.5.2 | 79,853 | 78,774 | 43,402 | 64,872 | 98% |
| 9 | 0http | 5.2.0 | 79,429 | 77,944 | 42,883 | 64,271 | 97% |
| 10 | koa | 3.2.1 | 64,826 | 62,416 | 34,461 | 51,855 | 78% |
| 11 | restify | 12.0.0 | 60,911 | 62,860 | 35,479 | 51,406 | 78% |
| 12 | hapi | 21.4.10 | 59,486 | 60,858 | 29,310 | 47,342 | 72% |
| 13 | tinyhttp | 3.0.11 | 48,351 | 46,582 | 30,046 | 40,751 | 62% |
| 14 | express | 5.3.0 | 21,744 | 21,309 | 15,476 | 19,283 | 29% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 199,690 | 4.39 | 6.00 | 29.90 | 4.9 | 58 | 0 | 252% |
| 2 | **kidlat** | 181,642 | 5.14 | 8.00 | 34.13 | 5.2 | 64 | 0 | 229% |
| 3 | hyper-express | 180,701 | 5.08 | 7.00 | 24.13 | 5.7 | 79 | 0 | 228% |
| 4 | fastify | 82,122 | 11.67 | 22.00 | 14.72 | 12.2 | 106 | 0 | 104% |
| 5 | hono | 81,155 | 11.81 | 24.00 | 13.31 | 12.4 | 103 | 0 | 102% |
| 6 | polka | 79,853 | 12.02 | 24.00 | 14.24 | 12.6 | 98 | 0 | 101% |
| 7 | 0http | 79,429 | 12.08 | 24.00 | 14.17 | 12.9 | 130 | 0 | 100% |
| 8 | node-http | 79,246 | 12.14 | 24.00 | 15.57 | 12.7 | 106 | 0 | 100% |
| 9 | h3 | 77,622 | 12.38 | 26.00 | 13.62 | 13.0 | 109 | 0 | 98% |
| 10 | koa | 64,826 | 14.93 | 29.00 | 11.56 | 15.5 | 118 | 0 | 82% |
| 11 | restify | 60,911 | 15.92 | 32.00 | 10.98 | 16.5 | 114 | 0 | 77% |
| 12 | hapi | 59,486 | 16.30 | 32.00 | 13.27 | 17.1 | 129 | 0 | 75% |
| 13 | tinyhttp | 48,351 | 20.19 | 41.00 | 8.16 | 31.5 | 196 | 0 | 61% |
| 14 | express | 21,744 | 45.48 | 82.00 | 3.88 | 54.3 | 189 | 0 | 27% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 201,616 | 4.32 | 6.00 | 29.03 | 4.8 | 60 | 0 | 258% |
| 2 | **kidlat** | 187,872 | 4.90 | 8.00 | 34.22 | 5.1 | 64 | 0 | 241% |
| 3 | hyper-express | 174,739 | 5.13 | 8.00 | 22.33 | 5.9 | 79 | 0 | 224% |
| 4 | fastify | 81,432 | 11.78 | 23.00 | 14.13 | 12.3 | 110 | 0 | 104% |
| 5 | hono | 78,853 | 12.18 | 24.00 | 12.48 | 12.7 | 108 | 0 | 101% |
| 6 | polka | 78,774 | 12.20 | 24.00 | 13.60 | 12.7 | 104 | 0 | 101% |
| 7 | h3 | 78,120 | 12.31 | 24.00 | 13.26 | 12.8 | 113 | 0 | 100% |
| 8 | node-http | 78,035 | 12.30 | 23.00 | 14.81 | 12.9 | 111 | 0 | 100% |
| 9 | 0http | 77,944 | 12.33 | 24.00 | 13.45 | 13.2 | 131 | 0 | 100% |
| 10 | restify | 62,860 | 15.41 | 30.00 | 10.97 | 16.0 | 125 | 0 | 81% |
| 11 | koa | 62,416 | 15.52 | 30.00 | 10.77 | 16.1 | 127 | 0 | 80% |
| 12 | hapi | 60,858 | 15.93 | 32.00 | 13.23 | 16.7 | 137 | 0 | 78% |
| 13 | tinyhttp | 46,582 | 20.97 | 42.00 | 7.60 | 33.5 | 196 | 0 | 60% |
| 14 | express | 21,309 | 46.41 | 81.00 | 3.68 | 55.1 | 189 | 0 | 27% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 191,693 | 4.92 | 7.00 | 95.43 | 5.1 | 69 | 0 | 409% |
| 2 | uws | 166,362 | 5.36 | 8.00 | 76.46 | 6.2 | 68 | 0 | 355% |
| 3 | hyper-express | 101,330 | 9.42 | 13.00 | 44.93 | 10.2 | 102 | 0 | 216% |
| 4 | fastify | 48,521 | 20.11 | 47.00 | 23.74 | 20.9 | 107 | 0 | 104% |
| 5 | h3 | 47,528 | 20.55 | 48.00 | 23.07 | 21.3 | 117 | 0 | 101% |
| 6 | node-http | 46,843 | 20.85 | 46.00 | 23.72 | 21.9 | 110 | 0 | 100% |
| 7 | hono | 44,555 | 21.96 | 50.00 | 21.12 | 22.8 | 116 | 0 | 95% |
| 8 | polka | 43,402 | 22.54 | 52.00 | 21.19 | 23.6 | 106 | 0 | 93% |
| 9 | 0http | 42,883 | 22.82 | 50.00 | 20.94 | 24.4 | 133 | 0 | 92% |
| 10 | restify | 35,479 | 27.68 | 63.00 | 17.39 | 28.8 | 116 | 0 | 76% |
| 11 | koa | 34,461 | 28.51 | 65.00 | 16.83 | 29.6 | 116 | 0 | 74% |
| 12 | tinyhttp | 30,046 | 32.78 | 71.00 | 16.76 | 48.8 | 201 | 0 | 64% |
| 13 | hapi | 29,310 | 33.62 | 70.00 | 15.01 | 34.6 | 138 | 0 | 63% |
| 14 | express | 15,476 | 64.07 | 90.00 | 7.56 | 75.9 | 191 | 0 | 33% |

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
