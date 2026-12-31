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
Run on 01/01/2027, 00:12:54 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 196,211 | 187,837 | 187,686 | 190,537 | 212% |
| 2 | hyper-express | 7.0.2 | 238,090 | 227,341 | 109,976 | 181,234 | 201% |
| 3 | **kidlat** | 2.6.0 | 166,314 | 167,510 | 193,990 | 175,489 | 195% |
| 4 | fastify | 5.12.7 | 112,874 | 113,429 | 60,637 | 91,907 | 102% |
| 5 | node-http | 22.24.0 | 110,410 | 110,178 | 60,104 | 90,088 | 100% |
| 6 | h3 | 2.0.2 | 111,309 | 106,782 | 60,188 | 89,436 | 99% |
| 7 | hono | 4.13.13 | 113,435 | 110,565 | 56,810 | 89,316 | 99% |
| 8 | polka | 0.5.2 | 115,374 | 109,651 | 53,990 | 88,067 | 98% |
| 9 | 0http | 5.2.0 | 98,334 | 97,898 | 51,402 | 79,095 | 88% |
| 10 | restify | 12.0.0 | 82,502 | 81,328 | 42,397 | 65,768 | 73% |
| 11 | koa | 3.2.1 | 79,445 | 77,706 | 40,274 | 62,880 | 70% |
| 12 | hapi | 21.4.10 | 70,514 | 69,042 | 33,045 | 54,387 | 60% |
| 13 | tinyhttp | 3.0.11 | 55,936 | 55,440 | 34,679 | 47,555 | 53% |
| 14 | express | 5.3.0 | 21,736 | 21,541 | 14,663 | 19,006 | 21% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 238,090 | 3.76 | 6.00 | 31.79 | 4.4 | 78 | 0 | 216% |
| 2 | uws | 196,211 | 4.50 | 7.00 | 29.38 | 4.6 | 57 | 0 | 178% |
| 3 | **kidlat** | 166,314 | 5.41 | 8.00 | 31.24 | 5.5 | 63 | 0 | 151% |
| 4 | polka | 115,374 | 8.13 | 14.00 | 20.58 | 8.7 | 100 | 0 | 104% |
| 5 | hono | 113,435 | 8.32 | 13.00 | 18.61 | 8.9 | 105 | 0 | 103% |
| 6 | fastify | 112,874 | 8.38 | 12.00 | 20.24 | 8.9 | 106 | 0 | 102% |
| 7 | h3 | 111,309 | 8.50 | 13.00 | 19.53 | 9.1 | 107 | 0 | 101% |
| 8 | node-http | 110,410 | 8.51 | 13.00 | 21.69 | 9.1 | 102 | 0 | 100% |
| 9 | 0http | 98,334 | 9.67 | 20.00 | 17.54 | 14.3 | 140 | 0 | 89% |
| 10 | restify | 82,502 | 11.61 | 22.00 | 14.87 | 12.2 | 114 | 0 | 75% |
| 11 | koa | 79,445 | 12.08 | 23.00 | 14.17 | 12.7 | 116 | 0 | 72% |
| 12 | hapi | 70,514 | 13.66 | 25.00 | 15.74 | 14.5 | 125 | 0 | 64% |
| 13 | tinyhttp | 55,936 | 17.38 | 32.00 | 9.44 | 29.6 | 186 | 0 | 51% |
| 14 | express | 21,736 | 45.49 | 85.00 | 3.88 | 54.3 | 187 | 0 | 20% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 227,341 | 4.01 | 6.00 | 29.05 | 4.6 | 78 | 0 | 206% |
| 2 | uws | 187,837 | 4.94 | 7.00 | 27.05 | 4.7 | 59 | 0 | 170% |
| 3 | **kidlat** | 167,510 | 5.36 | 8.00 | 30.51 | 5.5 | 64 | 0 | 152% |
| 4 | fastify | 113,429 | 8.33 | 12.00 | 19.69 | 8.9 | 111 | 0 | 103% |
| 5 | hono | 110,565 | 8.58 | 13.00 | 17.50 | 9.1 | 110 | 0 | 100% |
| 6 | node-http | 110,178 | 8.54 | 13.00 | 20.91 | 9.1 | 107 | 0 | 100% |
| 7 | polka | 109,651 | 8.63 | 12.00 | 18.93 | 9.2 | 106 | 0 | 100% |
| 8 | h3 | 106,782 | 8.82 | 14.00 | 18.13 | 9.4 | 112 | 0 | 97% |
| 9 | 0http | 97,898 | 9.72 | 20.00 | 16.90 | 14.3 | 141 | 0 | 89% |
| 10 | restify | 81,328 | 11.76 | 22.00 | 14.19 | 12.4 | 125 | 0 | 74% |
| 11 | koa | 77,706 | 12.37 | 23.00 | 13.41 | 13.0 | 125 | 0 | 71% |
| 12 | hapi | 69,042 | 13.93 | 25.00 | 15.01 | 14.7 | 132 | 0 | 63% |
| 13 | tinyhttp | 55,440 | 17.54 | 32.00 | 9.04 | 29.9 | 186 | 0 | 50% |
| 14 | express | 21,541 | 45.90 | 85.00 | 3.72 | 54.7 | 187 | 0 | 20% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 193,990 | 4.54 | 7.00 | 96.57 | 5.0 | 67 | 0 | 323% |
| 2 | uws | 187,686 | 4.83 | 8.00 | 86.27 | 5.7 | 67 | 0 | 312% |
| 3 | hyper-express | 109,976 | 8.66 | 11.00 | 48.77 | 9.6 | 100 | 0 | 183% |
| 4 | fastify | 60,637 | 16.00 | 37.00 | 29.66 | 16.9 | 110 | 0 | 101% |
| 5 | h3 | 60,188 | 16.09 | 37.00 | 29.22 | 17.0 | 113 | 0 | 100% |
| 6 | node-http | 60,104 | 16.15 | 37.00 | 30.44 | 17.1 | 106 | 0 | 100% |
| 7 | hono | 56,810 | 17.13 | 39.00 | 26.93 | 18.0 | 116 | 0 | 95% |
| 8 | polka | 53,990 | 18.02 | 41.00 | 26.36 | 19.2 | 108 | 0 | 90% |
| 9 | 0http | 51,402 | 18.97 | 39.00 | 25.10 | 27.6 | 167 | 0 | 86% |
| 10 | restify | 42,397 | 23.09 | 50.00 | 20.78 | 24.2 | 117 | 0 | 71% |
| 11 | koa | 40,274 | 24.31 | 53.00 | 19.67 | 25.6 | 121 | 0 | 67% |
| 12 | tinyhttp | 34,679 | 28.33 | 61.00 | 19.35 | 44.9 | 191 | 0 | 58% |
| 13 | hapi | 33,045 | 29.75 | 63.00 | 16.92 | 30.9 | 137 | 0 | 55% |
| 14 | express | 14,663 | 67.66 | 87.00 | 7.16 | 80.8 | 188 | 0 | 24% |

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
