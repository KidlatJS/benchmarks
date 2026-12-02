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
Run on 12/02/2026, 16:40:18 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 106,670 | 105,144 | 110,952 | 107,561 | 320% |
| 2 | uws | 20.71.0 | 109,848 | 114,744 | 89,822 | 104,224 | 310% |
| 3 | hyper-express | 7.0.2 | 109,544 | 101,586 | 47,158 | 80,660 | 240% |
| 4 | 0http | 5.2.0 | 53,607 | 52,056 | 21,526 | 39,164 | 116% |
| 5 | node-http | 22.23.5 | 44,950 | 45,172 | 18,728 | 33,628 | 100% |
| 6 | fastify | 5.12.7 | 43,777 | 43,265 | 17,552 | 32,154 | 96% |
| 7 | h3 | 2.0.2 | 43,434 | 40,885 | 17,338 | 31,342 | 93% |
| 8 | hono | 4.13.13 | 43,311 | 41,679 | 16,598 | 31,060 | 92% |
| 9 | polka | 0.5.2 | 44,814 | 42,437 | 15,440 | 30,851 | 92% |
| 10 | restify | 12.0.0 | 33,353 | 32,391 | 12,353 | 23,720 | 71% |
| 11 | koa | 3.2.1 | 30,313 | 30,232 | 10,609 | 21,343 | 63% |
| 12 | hapi | 21.4.10 | 31,355 | 29,309 | 9,507 | 20,596 | 61% |
| 13 | tinyhttp | 3.0.11 | 23,939 | 23,451 | 12,102 | 18,939 | 56% |
| 14 | express | 5.3.0 | 11,590 | 11,266 | 6,052 | 9,245 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 109,848 | 8.63 | 14.00 | 16.45 | 8.5 | 58 | 0 | 244% |
| 2 | hyper-express | 109,544 | 8.59 | 15.00 | 14.63 | 9.3 | 70 | 0 | 244% |
| 3 | **kidlat** | 106,670 | 9.12 | 13.00 | 20.04 | 9.2 | 64 | 0 | 237% |
| 4 | 0http | 53,607 | 18.15 | 30.00 | 9.56 | 18.9 | 100 | 0 | 119% |
| 5 | node-http | 44,950 | 21.77 | 36.00 | 8.83 | 22.4 | 105 | 0 | 100% |
| 6 | polka | 44,814 | 21.85 | 39.00 | 7.99 | 22.4 | 101 | 0 | 100% |
| 7 | fastify | 43,777 | 22.34 | 43.00 | 7.85 | 23.0 | 108 | 0 | 97% |
| 8 | h3 | 43,434 | 22.51 | 39.00 | 7.62 | 23.1 | 106 | 0 | 97% |
| 9 | hono | 43,311 | 22.59 | 42.00 | 7.10 | 23.2 | 106 | 0 | 96% |
| 10 | restify | 33,353 | 29.49 | 57.00 | 6.01 | 30.2 | 114 | 0 | 74% |
| 11 | hapi | 31,355 | 31.38 | 60.00 | 7.00 | 32.3 | 121 | 0 | 70% |
| 12 | koa | 30,313 | 32.49 | 64.00 | 5.41 | 33.2 | 118 | 0 | 67% |
| 13 | tinyhttp | 23,939 | 41.25 | 84.00 | 4.04 | 55.5 | 173 | 0 | 53% |
| 14 | express | 11,590 | 85.69 | 130.00 | 2.07 | 97.3 | 165 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 114,744 | 8.29 | 15.00 | 16.52 | 8.3 | 60 | 0 | 254% |
| 2 | **kidlat** | 105,144 | 9.19 | 15.00 | 19.15 | 9.3 | 65 | 0 | 233% |
| 3 | hyper-express | 101,586 | 9.49 | 20.00 | 12.98 | 10.0 | 79 | 0 | 225% |
| 4 | 0http | 52,056 | 18.71 | 33.00 | 8.99 | 19.5 | 105 | 0 | 115% |
| 5 | node-http | 45,172 | 21.67 | 35.00 | 8.57 | 22.2 | 110 | 0 | 100% |
| 6 | fastify | 43,265 | 22.60 | 44.00 | 7.51 | 23.2 | 112 | 0 | 96% |
| 7 | polka | 42,437 | 23.03 | 43.00 | 7.33 | 23.6 | 107 | 0 | 94% |
| 8 | hono | 41,679 | 23.53 | 46.00 | 6.60 | 24.1 | 110 | 0 | 92% |
| 9 | h3 | 40,885 | 23.93 | 45.00 | 6.94 | 24.5 | 111 | 0 | 91% |
| 10 | restify | 32,391 | 30.35 | 60.00 | 5.65 | 31.0 | 127 | 0 | 72% |
| 11 | koa | 30,232 | 32.57 | 61.00 | 5.22 | 33.2 | 127 | 0 | 67% |
| 12 | hapi | 29,309 | 33.61 | 68.00 | 6.37 | 34.7 | 130 | 0 | 65% |
| 13 | tinyhttp | 23,451 | 42.13 | 86.00 | 3.82 | 56.7 | 173 | 0 | 52% |
| 14 | express | 11,266 | 88.19 | 132.00 | 1.94 | 99.3 | 165 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 110,952 | 8.45 | 15.00 | 55.23 | 8.9 | 68 | 0 | 592% |
| 2 | uws | 89,822 | 10.54 | 20.00 | 41.29 | 11.4 | 67 | 0 | 480% |
| 3 | hyper-express | 47,158 | 20.67 | 35.00 | 20.91 | 21.6 | 101 | 0 | 252% |
| 4 | 0http | 21,526 | 45.93 | 95.00 | 10.51 | 47.5 | 110 | 0 | 115% |
| 5 | node-http | 18,728 | 52.87 | 78.00 | 9.48 | 54.0 | 108 | 0 | 100% |
| 6 | fastify | 17,552 | 56.44 | 84.00 | 8.59 | 57.6 | 109 | 0 | 94% |
| 7 | h3 | 17,338 | 57.15 | 89.00 | 8.42 | 58.3 | 108 | 0 | 93% |
| 8 | hono | 16,598 | 59.73 | 92.00 | 7.87 | 61.0 | 104 | 0 | 89% |
| 9 | polka | 15,440 | 64.20 | 102.00 | 7.54 | 65.7 | 102 | 0 | 82% |
| 10 | restify | 12,353 | 80.37 | 117.00 | 6.06 | 82.0 | 120 | 0 | 66% |
| 11 | tinyhttp | 12,102 | 82.07 | 119.00 | 6.75 | 99.8 | 176 | 0 | 65% |
| 12 | koa | 10,609 | 93.64 | 131.00 | 5.18 | 95.6 | 116 | 0 | 57% |
| 13 | hapi | 9,507 | 104.55 | 138.00 | 4.87 | 106.0 | 131 | 0 | 51% |
| 14 | express | 6,052 | 164.42 | 207.00 | 2.96 | 180.9 | 166 | 0 | 32% |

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
