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
Run on 12/27/2026, 00:10:39 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 179,706 | 186,963 | 183,914 | 183,503 | 197% |
| 2 | hyper-express | 7.0.2 | 236,416 | 222,070 | 107,800 | 178,209 | 191% |
| 3 | **kidlat** | 2.6.0 | 168,598 | 165,085 | 195,296 | 175,827 | 189% |
| 4 | fastify | 5.12.7 | 117,011 | 115,624 | 60,044 | 93,307 | 100% |
| 5 | node-http | 22.24.0 | 113,851 | 112,342 | 63,165 | 93,136 | 100% |
| 6 | h3 | 2.0.2 | 110,832 | 105,746 | 60,075 | 88,963 | 96% |
| 7 | hono | 4.13.13 | 112,512 | 110,176 | 56,039 | 88,564 | 95% |
| 8 | polka | 0.5.2 | 113,674 | 108,518 | 54,298 | 87,495 | 94% |
| 9 | 0http | 5.2.0 | 94,414 | 93,166 | 50,280 | 76,190 | 82% |
| 10 | restify | 12.0.0 | 83,824 | 82,762 | 41,306 | 65,928 | 71% |
| 11 | koa | 3.2.1 | 77,291 | 76,566 | 40,078 | 61,900 | 66% |
| 12 | hapi | 21.4.10 | 72,531 | 72,155 | 31,746 | 54,974 | 59% |
| 13 | tinyhttp | 3.0.11 | 53,736 | 53,900 | 34,875 | 46,572 | 50% |
| 14 | express | 5.3.0 | 21,530 | 21,280 | 14,939 | 18,987 | 20% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 236,416 | 3.83 | 6.00 | 31.56 | 4.4 | 79 | 0 | 208% |
| 2 | uws | 179,706 | 5.14 | 7.00 | 26.91 | 4.9 | 57 | 0 | 158% |
| 3 | **kidlat** | 168,598 | 5.39 | 8.00 | 31.67 | 5.4 | 63 | 0 | 148% |
| 4 | fastify | 117,011 | 8.01 | 11.00 | 20.98 | 8.6 | 106 | 0 | 103% |
| 5 | node-http | 113,851 | 8.30 | 13.00 | 22.37 | 8.8 | 104 | 0 | 100% |
| 6 | polka | 113,674 | 8.30 | 13.00 | 20.27 | 8.9 | 100 | 0 | 100% |
| 7 | hono | 112,512 | 8.41 | 13.00 | 18.46 | 9.0 | 107 | 0 | 99% |
| 8 | h3 | 110,832 | 8.54 | 13.00 | 19.45 | 9.1 | 107 | 0 | 97% |
| 9 | 0http | 94,414 | 10.09 | 21.00 | 16.84 | 15.1 | 145 | 0 | 83% |
| 10 | restify | 83,824 | 11.41 | 22.00 | 15.11 | 12.0 | 115 | 0 | 74% |
| 11 | koa | 77,291 | 12.43 | 24.00 | 13.78 | 13.1 | 119 | 0 | 68% |
| 12 | hapi | 72,531 | 13.29 | 24.00 | 16.19 | 14.1 | 120 | 0 | 64% |
| 13 | tinyhttp | 53,736 | 18.11 | 35.00 | 9.07 | 31.5 | 183 | 0 | 47% |
| 14 | express | 21,530 | 45.93 | 86.00 | 3.84 | 55.3 | 191 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 222,070 | 4.07 | 6.00 | 28.38 | 4.7 | 78 | 0 | 198% |
| 2 | uws | 186,963 | 5.09 | 7.00 | 26.92 | 4.7 | 59 | 0 | 166% |
| 3 | **kidlat** | 165,085 | 5.45 | 8.00 | 30.07 | 5.5 | 64 | 0 | 147% |
| 4 | fastify | 115,624 | 8.11 | 12.00 | 20.07 | 8.7 | 111 | 0 | 103% |
| 5 | node-http | 112,342 | 8.39 | 12.00 | 21.32 | 8.9 | 109 | 0 | 100% |
| 6 | hono | 110,176 | 8.61 | 13.00 | 17.44 | 9.1 | 111 | 0 | 98% |
| 7 | polka | 108,518 | 8.70 | 13.00 | 18.73 | 9.3 | 106 | 0 | 97% |
| 8 | h3 | 105,746 | 8.87 | 13.00 | 17.95 | 9.5 | 111 | 0 | 94% |
| 9 | 0http | 93,166 | 10.22 | 22.00 | 16.08 | 15.1 | 145 | 0 | 83% |
| 10 | restify | 82,762 | 11.57 | 22.00 | 14.44 | 12.2 | 125 | 0 | 74% |
| 11 | koa | 76,566 | 12.55 | 24.00 | 13.22 | 13.2 | 128 | 0 | 68% |
| 12 | hapi | 72,155 | 13.35 | 25.00 | 15.69 | 14.1 | 120 | 0 | 64% |
| 13 | tinyhttp | 53,900 | 18.05 | 34.00 | 8.79 | 31.4 | 183 | 0 | 48% |
| 14 | express | 21,280 | 46.47 | 85.00 | 3.67 | 55.7 | 191 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 195,296 | 4.55 | 7.00 | 97.21 | 5.0 | 67 | 0 | 309% |
| 2 | uws | 183,914 | 5.06 | 8.00 | 84.55 | 5.8 | 67 | 0 | 291% |
| 3 | hyper-express | 107,800 | 8.82 | 12.00 | 47.81 | 9.8 | 99 | 0 | 171% |
| 4 | node-http | 63,165 | 15.35 | 35.00 | 31.99 | 16.3 | 105 | 0 | 100% |
| 5 | h3 | 60,075 | 16.12 | 36.00 | 29.16 | 17.1 | 116 | 0 | 95% |
| 6 | fastify | 60,044 | 16.16 | 38.00 | 29.38 | 17.0 | 111 | 0 | 95% |
| 7 | hono | 56,039 | 17.37 | 40.00 | 26.56 | 18.3 | 112 | 0 | 89% |
| 8 | polka | 54,298 | 17.92 | 41.00 | 26.51 | 19.2 | 106 | 0 | 86% |
| 9 | 0http | 50,280 | 19.39 | 41.00 | 24.55 | 28.6 | 168 | 0 | 80% |
| 10 | restify | 41,306 | 23.71 | 52.00 | 20.25 | 24.8 | 116 | 0 | 65% |
| 11 | koa | 40,078 | 24.46 | 52.00 | 19.57 | 25.8 | 126 | 0 | 63% |
| 12 | tinyhttp | 34,875 | 28.18 | 61.00 | 19.46 | 45.0 | 189 | 0 | 55% |
| 13 | hapi | 31,746 | 30.99 | 65.00 | 16.26 | 32.2 | 121 | 0 | 50% |
| 14 | express | 14,939 | 66.39 | 88.00 | 7.29 | 79.2 | 192 | 0 | 24% |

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
