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
Run on 01/02/2027, 09:53:42 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 158,352 | 159,747 | 133,258 | 149,940 | 237% |
| 2 | **kidlat** | 2.6.0 | 130,626 | 132,379 | 158,925 | 140,071 | 222% |
| 3 | hyper-express | 7.0.2 | 181,933 | 167,226 | 79,326 | 134,136 | 212% |
| 4 | node-http | 22.24.0 | 79,368 | 77,632 | 41,016 | 63,224 | 100% |
| 5 | fastify | 5.12.7 | 80,106 | 78,845 | 39,170 | 62,777 | 99% |
| 6 | h3 | 2.0.2 | 77,018 | 74,798 | 39,063 | 60,825 | 96% |
| 7 | polka | 0.5.2 | 82,613 | 77,549 | 35,120 | 60,822 | 96% |
| 8 | hono | 4.13.13 | 78,650 | 75,990 | 36,647 | 60,279 | 95% |
| 9 | 0http | 5.2.0 | 72,982 | 72,613 | 38,273 | 58,754 | 93% |
| 10 | restify | 12.0.0 | 57,692 | 56,470 | 27,049 | 44,500 | 70% |
| 11 | koa | 3.2.1 | 56,788 | 55,910 | 26,405 | 43,767 | 69% |
| 12 | hapi | 21.4.10 | 49,090 | 47,701 | 22,388 | 37,426 | 59% |
| 13 | tinyhttp | 3.0.11 | 40,462 | 39,242 | 24,146 | 33,720 | 53% |
| 14 | express | 5.3.0 | 16,918 | 16,383 | 10,821 | 14,421 | 23% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 181,933 | 5.02 | 8.00 | 24.29 | 5.7 | 70 | 0 | 229% |
| 2 | uws | 158,352 | 5.91 | 9.00 | 23.71 | 5.5 | 57 | 0 | 200% |
| 3 | **kidlat** | 130,626 | 7.21 | 11.00 | 24.54 | 6.2 | 64 | 0 | 165% |
| 4 | polka | 82,613 | 11.60 | 20.00 | 14.73 | 12.2 | 101 | 0 | 104% |
| 5 | fastify | 80,106 | 11.99 | 21.00 | 14.36 | 12.6 | 106 | 0 | 101% |
| 6 | node-http | 79,368 | 12.11 | 21.00 | 15.59 | 12.7 | 103 | 0 | 100% |
| 7 | hono | 78,650 | 12.23 | 22.00 | 12.90 | 12.8 | 103 | 0 | 99% |
| 8 | h3 | 77,018 | 12.49 | 22.00 | 13.52 | 13.1 | 108 | 0 | 97% |
| 9 | 0http | 72,982 | 13.21 | 27.00 | 13.02 | 19.2 | 141 | 0 | 92% |
| 10 | restify | 57,692 | 16.83 | 33.00 | 10.40 | 17.5 | 113 | 0 | 73% |
| 11 | koa | 56,788 | 17.10 | 33.00 | 10.13 | 17.8 | 118 | 0 | 72% |
| 12 | hapi | 49,090 | 19.87 | 38.00 | 10.95 | 20.8 | 127 | 0 | 62% |
| 13 | tinyhttp | 40,462 | 24.22 | 47.00 | 6.83 | 39.9 | 190 | 0 | 51% |
| 14 | express | 16,918 | 58.56 | 80.00 | 3.02 | 70.1 | 175 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 167,226 | 5.44 | 9.00 | 21.37 | 6.2 | 78 | 0 | 215% |
| 2 | uws | 159,747 | 5.85 | 9.00 | 23.00 | 5.5 | 59 | 0 | 206% |
| 3 | **kidlat** | 132,379 | 7.12 | 11.00 | 24.11 | 6.2 | 64 | 0 | 171% |
| 4 | fastify | 78,845 | 12.19 | 21.00 | 13.68 | 12.8 | 111 | 0 | 102% |
| 5 | node-http | 77,632 | 12.38 | 21.00 | 14.73 | 12.9 | 108 | 0 | 100% |
| 6 | polka | 77,549 | 12.40 | 22.00 | 13.38 | 13.0 | 107 | 0 | 100% |
| 7 | hono | 75,990 | 12.66 | 22.00 | 12.03 | 13.2 | 107 | 0 | 98% |
| 8 | h3 | 74,798 | 12.87 | 24.00 | 12.70 | 13.4 | 112 | 0 | 96% |
| 9 | 0http | 72,613 | 13.28 | 27.00 | 12.53 | 19.3 | 142 | 0 | 94% |
| 10 | restify | 56,470 | 17.21 | 35.00 | 9.86 | 17.8 | 124 | 0 | 73% |
| 11 | koa | 55,910 | 17.39 | 35.00 | 9.65 | 18.0 | 128 | 0 | 72% |
| 12 | hapi | 47,701 | 20.46 | 39.00 | 10.37 | 21.3 | 142 | 0 | 61% |
| 13 | tinyhttp | 39,242 | 24.99 | 47.00 | 6.40 | 40.8 | 189 | 0 | 51% |
| 14 | express | 16,383 | 60.52 | 80.00 | 2.83 | 71.5 | 175 | 0 | 21% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 158,925 | 5.90 | 9.00 | 79.12 | 6.1 | 67 | 0 | 387% |
| 2 | uws | 133,258 | 7.03 | 11.00 | 61.25 | 7.9 | 66 | 0 | 325% |
| 3 | hyper-express | 79,326 | 12.11 | 18.00 | 35.18 | 13.2 | 100 | 0 | 193% |
| 4 | node-http | 41,016 | 23.88 | 51.00 | 20.77 | 25.0 | 113 | 0 | 100% |
| 5 | fastify | 39,170 | 25.03 | 57.00 | 19.16 | 26.1 | 114 | 0 | 96% |
| 6 | h3 | 39,063 | 25.09 | 56.00 | 18.96 | 26.2 | 112 | 0 | 95% |
| 7 | 0http | 38,273 | 25.63 | 56.00 | 18.69 | 37.1 | 169 | 0 | 93% |
| 8 | hono | 36,647 | 26.78 | 60.00 | 17.37 | 27.9 | 116 | 0 | 89% |
| 9 | polka | 35,120 | 27.97 | 60.00 | 17.15 | 29.4 | 110 | 0 | 86% |
| 10 | restify | 27,049 | 36.46 | 72.00 | 13.26 | 37.8 | 112 | 0 | 66% |
| 11 | koa | 26,405 | 37.37 | 73.00 | 12.89 | 39.0 | 122 | 0 | 64% |
| 12 | tinyhttp | 24,146 | 40.91 | 84.00 | 13.47 | 61.3 | 195 | 0 | 59% |
| 13 | hapi | 22,388 | 44.14 | 78.00 | 11.46 | 45.5 | 146 | 0 | 55% |
| 14 | express | 10,821 | 91.80 | 122.00 | 5.28 | 107.7 | 184 | 0 | 26% |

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
