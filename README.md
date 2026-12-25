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
Run on 12/26/2026, 06:40:45 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 188,342 | 189,699 | 188,208 | 188,749 | 210% |
| 2 | hyper-express | 7.0.2 | 236,838 | 229,472 | 105,405 | 178,929 | 199% |
| 3 | **kidlat** | 2.6.0 | 170,723 | 166,605 | 200,093 | 178,541 | 198% |
| 4 | node-http | 22.24.0 | 107,170 | 109,006 | 62,350 | 89,975 | 100% |
| 5 | fastify | 5.12.7 | 108,925 | 109,709 | 60,239 | 89,622 | 100% |
| 6 | h3 | 2.0.2 | 108,429 | 105,515 | 59,602 | 88,019 | 98% |
| 7 | hono | 4.13.13 | 109,837 | 107,256 | 57,446 | 87,796 | 98% |
| 8 | polka | 0.5.2 | 112,563 | 106,664 | 53,747 | 86,415 | 96% |
| 9 | 0http | 5.2.0 | 99,563 | 96,982 | 51,219 | 79,081 | 88% |
| 10 | restify | 12.0.0 | 80,650 | 79,086 | 41,026 | 63,962 | 71% |
| 11 | koa | 3.2.1 | 77,059 | 78,982 | 38,928 | 61,878 | 69% |
| 12 | hapi | 21.4.10 | 74,989 | 72,867 | 33,613 | 56,843 | 63% |
| 13 | tinyhttp | 3.0.11 | 53,989 | 53,514 | 35,319 | 46,730 | 52% |
| 14 | express | 5.3.0 | 21,111 | 21,142 | 14,745 | 18,740 | 21% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 236,838 | 3.77 | 6.00 | 31.62 | 4.5 | 78 | 0 | 221% |
| 2 | uws | 188,342 | 4.92 | 7.00 | 28.20 | 4.7 | 57 | 0 | 176% |
| 3 | **kidlat** | 170,723 | 5.27 | 8.00 | 32.08 | 5.4 | 63 | 0 | 159% |
| 4 | polka | 112,563 | 8.40 | 13.00 | 20.08 | 8.9 | 100 | 0 | 105% |
| 5 | hono | 109,837 | 8.61 | 14.00 | 18.02 | 9.2 | 104 | 0 | 102% |
| 6 | fastify | 108,925 | 8.68 | 15.00 | 19.53 | 9.3 | 107 | 0 | 102% |
| 7 | h3 | 108,429 | 8.71 | 15.00 | 19.03 | 9.3 | 105 | 0 | 101% |
| 8 | node-http | 107,170 | 8.83 | 13.00 | 21.05 | 9.4 | 105 | 0 | 100% |
| 9 | 0http | 99,563 | 9.59 | 19.00 | 17.76 | 14.0 | 153 | 0 | 93% |
| 10 | restify | 80,650 | 11.88 | 22.00 | 14.54 | 12.5 | 113 | 0 | 75% |
| 11 | koa | 77,059 | 12.46 | 24.00 | 13.74 | 13.1 | 115 | 0 | 72% |
| 12 | hapi | 74,989 | 12.89 | 24.00 | 16.73 | 13.6 | 117 | 0 | 70% |
| 13 | tinyhttp | 53,989 | 18.02 | 35.00 | 9.11 | 31.3 | 183 | 0 | 50% |
| 14 | express | 21,111 | 46.85 | 86.00 | 3.76 | 56.2 | 185 | 0 | 20% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 229,472 | 4.02 | 6.00 | 29.33 | 4.6 | 78 | 0 | 211% |
| 2 | uws | 189,699 | 4.86 | 7.00 | 27.32 | 4.7 | 59 | 0 | 174% |
| 3 | **kidlat** | 166,605 | 5.41 | 8.00 | 30.35 | 5.5 | 63 | 0 | 153% |
| 4 | fastify | 109,709 | 8.62 | 15.00 | 19.04 | 9.2 | 111 | 0 | 101% |
| 5 | node-http | 109,006 | 8.64 | 13.00 | 20.69 | 9.2 | 109 | 0 | 100% |
| 6 | hono | 107,256 | 8.75 | 13.00 | 16.98 | 9.4 | 109 | 0 | 98% |
| 7 | polka | 106,664 | 8.80 | 14.00 | 18.41 | 9.4 | 106 | 0 | 98% |
| 8 | h3 | 105,515 | 8.89 | 13.00 | 17.91 | 9.5 | 109 | 0 | 97% |
| 9 | 0http | 96,982 | 9.82 | 20.00 | 16.74 | 14.2 | 153 | 0 | 89% |
| 10 | restify | 79,086 | 12.15 | 23.00 | 13.80 | 12.7 | 124 | 0 | 73% |
| 11 | koa | 78,982 | 12.14 | 24.00 | 13.63 | 12.8 | 124 | 0 | 72% |
| 12 | hapi | 72,867 | 13.20 | 24.00 | 15.84 | 14.0 | 137 | 0 | 67% |
| 13 | tinyhttp | 53,514 | 18.18 | 34.00 | 8.73 | 31.6 | 183 | 0 | 49% |
| 14 | express | 21,142 | 46.78 | 85.00 | 3.65 | 56.1 | 187 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 200,093 | 4.37 | 7.00 | 99.61 | 4.9 | 66 | 0 | 321% |
| 2 | uws | 188,208 | 4.84 | 7.00 | 86.52 | 5.6 | 67 | 0 | 302% |
| 3 | hyper-express | 105,405 | 9.09 | 12.00 | 46.75 | 10.0 | 98 | 0 | 169% |
| 4 | node-http | 62,350 | 15.55 | 35.00 | 31.57 | 16.5 | 109 | 0 | 100% |
| 5 | fastify | 60,239 | 16.10 | 38.00 | 29.47 | 17.0 | 110 | 0 | 97% |
| 6 | h3 | 59,602 | 16.25 | 37.00 | 28.93 | 17.2 | 112 | 0 | 96% |
| 7 | hono | 57,446 | 16.92 | 38.00 | 27.23 | 17.9 | 104 | 0 | 92% |
| 8 | polka | 53,747 | 18.09 | 41.00 | 26.24 | 19.4 | 105 | 0 | 86% |
| 9 | 0http | 51,219 | 19.03 | 40.00 | 25.01 | 27.5 | 174 | 0 | 82% |
| 10 | restify | 41,026 | 23.86 | 52.00 | 20.11 | 25.0 | 112 | 0 | 66% |
| 11 | koa | 38,928 | 25.20 | 54.00 | 19.01 | 26.5 | 113 | 0 | 62% |
| 12 | tinyhttp | 35,319 | 27.82 | 61.00 | 19.70 | 44.5 | 188 | 0 | 57% |
| 13 | hapi | 33,613 | 29.25 | 63.00 | 17.21 | 30.4 | 137 | 0 | 54% |
| 14 | express | 14,745 | 67.27 | 85.00 | 7.20 | 80.3 | 188 | 0 | 24% |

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
