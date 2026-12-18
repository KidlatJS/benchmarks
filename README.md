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
Run on 12/18/2026, 09:19:49 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 188,470 | 187,018 | 168,221 | 180,996 | 248% |
| 2 | **kidlat** | 2.6.0 | 182,870 | 180,477 | 174,355 | 179,198 | 245% |
| 3 | hyper-express | 7.0.2 | 189,795 | 179,229 | 103,994 | 152,370 | 209% |
| 4 | node-http | 22.24.0 | 86,085 | 85,805 | 52,666 | 73,000 | 100% |
| 5 | fastify | 5.12.7 | 84,333 | 82,774 | 51,530 | 71,119 | 97% |
| 6 | polka | 0.5.2 | 84,986 | 82,301 | 48,748 | 69,861 | 96% |
| 7 | h3 | 2.0.2 | 82,198 | 81,200 | 50,392 | 69,544 | 95% |
| 8 | hono | 4.13.13 | 81,295 | 80,822 | 48,552 | 68,328 | 94% |
| 9 | 0http | 5.2.0 | 74,034 | 72,915 | 49,918 | 64,591 | 88% |
| 10 | restify | 12.0.0 | 68,612 | 67,112 | 37,727 | 55,798 | 76% |
| 11 | koa | 3.2.1 | 66,398 | 66,353 | 37,384 | 54,815 | 75% |
| 12 | hapi | 21.4.10 | 63,650 | 62,537 | 31,015 | 49,793 | 68% |
| 13 | tinyhttp | 3.0.11 | 50,239 | 49,470 | 32,069 | 43,035 | 59% |
| 14 | express | 5.3.0 | 22,103 | 22,014 | 15,949 | 19,799 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 189,795 | 4.83 | 9.00 | 25.34 | 5.4 | 78 | 0 | 220% |
| 2 | uws | 188,470 | 4.75 | 8.00 | 28.22 | 4.7 | 58 | 0 | 219% |
| 3 | **kidlat** | 182,870 | 4.86 | 8.00 | 34.37 | 4.8 | 63 | 0 | 212% |
| 4 | node-http | 86,085 | 11.12 | 20.00 | 16.91 | 11.7 | 104 | 0 | 100% |
| 5 | polka | 84,986 | 11.28 | 21.00 | 15.16 | 11.8 | 100 | 0 | 99% |
| 6 | fastify | 84,333 | 11.36 | 21.00 | 15.12 | 11.9 | 104 | 0 | 98% |
| 7 | h3 | 82,198 | 11.67 | 25.00 | 14.42 | 12.2 | 104 | 0 | 95% |
| 8 | hono | 81,295 | 11.79 | 26.00 | 13.33 | 12.3 | 106 | 0 | 94% |
| 9 | 0http | 74,034 | 13.01 | 26.00 | 13.20 | 17.2 | 152 | 0 | 86% |
| 10 | restify | 68,612 | 14.08 | 26.00 | 12.37 | 14.6 | 117 | 0 | 80% |
| 11 | koa | 66,398 | 14.57 | 28.00 | 11.84 | 15.1 | 115 | 0 | 77% |
| 12 | hapi | 63,650 | 15.21 | 30.00 | 14.20 | 15.9 | 135 | 0 | 74% |
| 13 | tinyhttp | 50,239 | 19.41 | 39.00 | 8.48 | 29.3 | 197 | 0 | 58% |
| 14 | express | 22,103 | 44.72 | 82.00 | 3.94 | 52.7 | 188 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 187,018 | 4.75 | 8.00 | 26.93 | 4.7 | 59 | 0 | 218% |
| 2 | **kidlat** | 180,477 | 4.89 | 9.00 | 32.87 | 4.8 | 64 | 0 | 210% |
| 3 | hyper-express | 179,229 | 5.11 | 9.00 | 22.90 | 5.7 | 78 | 0 | 209% |
| 4 | node-http | 85,805 | 11.15 | 20.00 | 16.28 | 11.7 | 108 | 0 | 100% |
| 5 | fastify | 82,774 | 11.58 | 22.00 | 14.37 | 12.1 | 109 | 0 | 96% |
| 6 | polka | 82,301 | 11.66 | 22.00 | 14.21 | 12.2 | 106 | 0 | 96% |
| 7 | h3 | 81,200 | 11.81 | 22.00 | 13.78 | 12.3 | 109 | 0 | 95% |
| 8 | hono | 80,822 | 11.88 | 22.00 | 12.79 | 12.4 | 110 | 0 | 94% |
| 9 | 0http | 72,915 | 13.22 | 27.00 | 12.59 | 17.4 | 152 | 0 | 85% |
| 10 | restify | 67,112 | 14.41 | 27.00 | 11.71 | 14.9 | 127 | 0 | 78% |
| 11 | koa | 66,353 | 14.57 | 27.00 | 11.45 | 15.1 | 124 | 0 | 77% |
| 12 | hapi | 62,537 | 15.49 | 29.00 | 13.60 | 16.1 | 166 | 0 | 73% |
| 13 | tinyhttp | 49,470 | 19.71 | 39.00 | 8.07 | 30.1 | 197 | 0 | 58% |
| 14 | express | 22,014 | 44.90 | 83.00 | 3.80 | 52.8 | 188 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 174,355 | 5.06 | 9.00 | 86.80 | 5.0 | 68 | 0 | 331% |
| 2 | uws | 168,221 | 5.45 | 11.00 | 77.33 | 6.1 | 68 | 0 | 319% |
| 3 | hyper-express | 103,994 | 9.08 | 14.00 | 46.11 | 9.9 | 100 | 0 | 197% |
| 4 | node-http | 52,666 | 18.48 | 40.00 | 26.67 | 19.2 | 110 | 0 | 100% |
| 5 | fastify | 51,530 | 18.91 | 43.00 | 25.21 | 19.6 | 110 | 0 | 98% |
| 6 | h3 | 50,392 | 19.35 | 42.00 | 24.46 | 20.1 | 113 | 0 | 96% |
| 7 | 0http | 49,918 | 19.54 | 40.00 | 24.37 | 20.6 | 168 | 0 | 95% |
| 8 | polka | 48,748 | 20.02 | 43.00 | 23.80 | 21.0 | 103 | 0 | 93% |
| 9 | hono | 48,552 | 20.09 | 43.00 | 23.01 | 20.8 | 115 | 0 | 92% |
| 10 | restify | 37,727 | 26.00 | 58.00 | 18.49 | 26.9 | 113 | 0 | 72% |
| 11 | koa | 37,384 | 26.25 | 59.00 | 18.25 | 27.2 | 112 | 0 | 71% |
| 12 | tinyhttp | 32,069 | 30.68 | 66.00 | 17.89 | 44.3 | 202 | 0 | 61% |
| 13 | hapi | 31,015 | 31.73 | 69.00 | 15.88 | 32.6 | 167 | 0 | 59% |
| 14 | express | 15,949 | 62.17 | 85.00 | 7.79 | 73.0 | 192 | 0 | 30% |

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
