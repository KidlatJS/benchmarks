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
Run on 12/18/2026, 00:24:31 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1018-aws (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 183,283 | 187,168 | 187,021 | 185,815 | 201% |
| 2 | hyper-express | 7.0.2 | 239,181 | 228,925 | 106,680 | 180,095 | 195% |
| 3 | **kidlat** | 2.6.0 | 165,795 | 168,992 | 192,710 | 175,434 | 190% |
| 4 | 0http | 5.2.0 | 118,666 | 118,330 | 61,776 | 95,370 | 103% |
| 5 | fastify | 5.12.7 | 114,056 | 112,550 | 62,012 | 92,679 | 100% |
| 6 | node-http | 22.23.5 | 113,966 | 113,299 | 61,074 | 92,389 | 100% |
| 7 | polka | 0.5.2 | 117,059 | 111,245 | 55,751 | 89,877 | 97% |
| 8 | hono | 4.13.13 | 114,525 | 110,640 | 55,062 | 88,693 | 96% |
| 9 | h3 | 2.0.2 | 109,672 | 103,870 | 57,780 | 86,987 | 94% |
| 10 | restify | 12.0.0 | 83,725 | 83,243 | 41,842 | 66,314 | 72% |
| 11 | koa | 3.2.1 | 80,405 | 77,966 | 39,911 | 63,013 | 68% |
| 12 | hapi | 21.4.10 | 75,227 | 70,501 | 31,910 | 55,314 | 60% |
| 13 | tinyhttp | 3.0.11 | 55,536 | 54,662 | 35,424 | 47,554 | 51% |
| 14 | express | 5.3.0 | 21,492 | 21,467 | 15,070 | 19,086 | 21% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 239,181 | 3.69 | 5.00 | 31.93 | 4.4 | 79 | 0 | 210% |
| 2 | uws | 183,283 | 5.15 | 7.00 | 27.44 | 4.8 | 58 | 0 | 161% |
| 3 | **kidlat** | 165,795 | 5.48 | 8.00 | 31.15 | 5.5 | 63 | 0 | 145% |
| 4 | 0http | 118,666 | 7.92 | 12.00 | 21.16 | 8.7 | 101 | 0 | 104% |
| 5 | polka | 117,059 | 8.01 | 12.00 | 20.88 | 8.6 | 99 | 0 | 103% |
| 6 | hono | 114,525 | 8.20 | 12.00 | 18.78 | 8.8 | 109 | 0 | 100% |
| 7 | fastify | 114,056 | 8.26 | 12.00 | 20.45 | 8.8 | 107 | 0 | 100% |
| 8 | node-http | 113,966 | 8.28 | 12.00 | 22.39 | 8.8 | 102 | 0 | 100% |
| 9 | h3 | 109,672 | 8.64 | 14.00 | 19.24 | 9.2 | 105 | 0 | 96% |
| 10 | restify | 83,725 | 11.44 | 22.00 | 15.09 | 12.1 | 113 | 0 | 73% |
| 11 | koa | 80,405 | 11.90 | 23.00 | 14.34 | 12.6 | 118 | 0 | 71% |
| 12 | hapi | 75,227 | 12.87 | 24.00 | 16.79 | 13.5 | 129 | 0 | 66% |
| 13 | tinyhttp | 55,536 | 17.52 | 34.00 | 9.37 | 30.2 | 185 | 0 | 49% |
| 14 | express | 21,492 | 46.01 | 85.00 | 3.83 | 55.8 | 188 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 228,925 | 3.98 | 6.00 | 29.25 | 4.6 | 79 | 0 | 202% |
| 2 | uws | 187,168 | 5.05 | 7.00 | 26.95 | 4.8 | 59 | 0 | 165% |
| 3 | **kidlat** | 168,992 | 5.34 | 8.00 | 30.78 | 5.4 | 64 | 0 | 149% |
| 4 | 0http | 118,330 | 7.96 | 11.00 | 20.43 | 8.8 | 104 | 0 | 104% |
| 5 | node-http | 113,299 | 8.33 | 13.00 | 21.50 | 8.9 | 107 | 0 | 100% |
| 6 | fastify | 112,550 | 8.40 | 12.00 | 19.53 | 8.9 | 112 | 0 | 99% |
| 7 | polka | 111,245 | 8.51 | 13.00 | 19.20 | 9.0 | 105 | 0 | 98% |
| 8 | hono | 110,640 | 8.57 | 13.00 | 17.52 | 9.1 | 113 | 0 | 98% |
| 9 | h3 | 103,870 | 9.07 | 15.00 | 17.63 | 9.7 | 111 | 0 | 92% |
| 10 | restify | 83,243 | 11.50 | 20.00 | 14.53 | 12.1 | 124 | 0 | 73% |
| 11 | koa | 77,966 | 12.37 | 23.00 | 13.46 | 12.9 | 126 | 0 | 69% |
| 12 | hapi | 70,501 | 13.66 | 25.00 | 15.33 | 14.4 | 161 | 0 | 62% |
| 13 | tinyhttp | 54,662 | 17.80 | 35.00 | 8.91 | 30.3 | 185 | 0 | 48% |
| 14 | express | 21,467 | 46.06 | 86.00 | 3.71 | 55.6 | 188 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 192,710 | 4.61 | 7.00 | 95.93 | 5.0 | 67 | 0 | 316% |
| 2 | uws | 187,021 | 4.89 | 8.00 | 85.96 | 5.7 | 67 | 0 | 306% |
| 3 | hyper-express | 106,680 | 8.91 | 12.00 | 47.31 | 10.0 | 102 | 0 | 175% |
| 4 | fastify | 62,012 | 15.64 | 36.00 | 30.34 | 16.6 | 117 | 0 | 102% |
| 5 | 0http | 61,776 | 15.68 | 33.00 | 30.16 | 17.1 | 111 | 0 | 101% |
| 6 | node-http | 61,074 | 15.87 | 37.00 | 30.93 | 16.9 | 110 | 0 | 100% |
| 7 | h3 | 57,780 | 16.83 | 38.00 | 28.05 | 17.8 | 110 | 0 | 95% |
| 8 | polka | 55,751 | 17.44 | 40.00 | 27.22 | 18.7 | 110 | 0 | 91% |
| 9 | hono | 55,062 | 17.66 | 40.00 | 26.10 | 18.7 | 114 | 0 | 90% |
| 10 | restify | 41,842 | 23.40 | 51.00 | 20.51 | 24.5 | 118 | 0 | 69% |
| 11 | koa | 39,911 | 24.56 | 54.00 | 19.49 | 25.9 | 118 | 0 | 65% |
| 12 | tinyhttp | 35,424 | 27.73 | 61.00 | 19.76 | 44.0 | 192 | 0 | 58% |
| 13 | hapi | 31,910 | 30.82 | 64.00 | 16.34 | 32.1 | 163 | 0 | 52% |
| 14 | express | 15,070 | 65.81 | 86.00 | 7.36 | 78.9 | 189 | 0 | 25% |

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
