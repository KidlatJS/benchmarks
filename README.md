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
Run on 12/23/2026, 14:59:43 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6973P-C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 228,234 | 230,054 | 173,302 | 208,772 | 251% |
| 2 | **kidlat** | 2.6.0 | 191,926 | 191,235 | 227,987 | 203,019 | 244% |
| 3 | hyper-express | 7.0.2 | 237,066 | 220,643 | 105,797 | 176,879 | 212% |
| 4 | 0http | 5.2.0 | 102,190 | 100,795 | 56,168 | 83,326 | 100% |
| 5 | node-http | 22.24.0 | 105,744 | 105,616 | 51,690 | 83,265 | 100% |
| 6 | fastify | 5.12.7 | 106,880 | 103,904 | 49,281 | 81,797 | 98% |
| 7 | polka | 0.5.2 | 109,856 | 103,944 | 44,418 | 79,750 | 96% |
| 8 | h3 | 2.0.2 | 104,363 | 98,165 | 47,169 | 78,473 | 94% |
| 9 | hono | 4.13.13 | 104,256 | 97,280 | 46,352 | 77,755 | 93% |
| 10 | restify | 12.0.0 | 77,965 | 78,384 | 35,398 | 60,030 | 72% |
| 11 | koa | 3.2.1 | 78,211 | 75,906 | 32,754 | 57,934 | 70% |
| 12 | hapi | 21.4.10 | 71,862 | 68,090 | 27,400 | 51,181 | 61% |
| 13 | tinyhttp | 3.0.11 | 54,742 | 55,626 | 31,461 | 45,757 | 55% |
| 14 | express | 5.3.0 | 21,790 | 21,979 | 13,740 | 18,739 | 23% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 237,066 | 3.67 | 6.00 | 31.65 | 4.4 | 79 | 0 | 224% |
| 2 | uws | 228,234 | 4.08 | 6.00 | 34.17 | 3.9 | 59 | 0 | 216% |
| 3 | **kidlat** | 191,926 | 4.70 | 8.00 | 36.07 | 4.3 | 63 | 0 | 182% |
| 4 | polka | 109,856 | 8.51 | 14.00 | 19.59 | 9.2 | 100 | 0 | 104% |
| 5 | fastify | 106,880 | 8.89 | 16.00 | 19.16 | 9.4 | 103 | 0 | 101% |
| 6 | node-http | 105,744 | 9.03 | 15.00 | 20.77 | 9.5 | 102 | 0 | 100% |
| 7 | h3 | 104,363 | 9.19 | 16.00 | 18.31 | 9.7 | 107 | 0 | 99% |
| 8 | hono | 104,256 | 9.20 | 16.00 | 17.10 | 9.7 | 108 | 0 | 99% |
| 9 | 0http | 102,190 | 9.31 | 19.00 | 18.22 | 13.4 | 141 | 0 | 97% |
| 10 | koa | 78,211 | 12.30 | 24.00 | 13.95 | 12.9 | 118 | 0 | 74% |
| 11 | restify | 77,965 | 12.35 | 25.00 | 14.05 | 12.9 | 113 | 0 | 74% |
| 12 | hapi | 71,862 | 13.46 | 25.00 | 16.04 | 14.2 | 122 | 0 | 68% |
| 13 | tinyhttp | 54,742 | 17.76 | 34.00 | 9.24 | 28.8 | 188 | 0 | 52% |
| 14 | express | 21,790 | 45.37 | 89.00 | 3.89 | 53.2 | 192 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 230,054 | 4.05 | 6.00 | 33.13 | 3.9 | 59 | 0 | 218% |
| 2 | hyper-express | 220,643 | 4.16 | 7.00 | 28.20 | 4.7 | 78 | 0 | 209% |
| 3 | **kidlat** | 191,235 | 4.83 | 8.00 | 34.84 | 4.3 | 64 | 0 | 181% |
| 4 | node-http | 105,616 | 9.05 | 14.00 | 20.04 | 9.5 | 108 | 0 | 100% |
| 5 | polka | 103,944 | 9.22 | 17.00 | 17.94 | 9.7 | 106 | 0 | 98% |
| 6 | fastify | 103,904 | 9.19 | 16.00 | 18.04 | 9.7 | 108 | 0 | 98% |
| 7 | 0http | 100,795 | 9.45 | 19.00 | 17.40 | 13.5 | 141 | 0 | 95% |
| 8 | h3 | 98,165 | 9.66 | 17.00 | 16.66 | 10.2 | 113 | 0 | 93% |
| 9 | hono | 97,280 | 9.87 | 17.00 | 15.40 | 10.3 | 112 | 0 | 92% |
| 10 | restify | 78,384 | 12.30 | 24.00 | 13.68 | 12.8 | 124 | 0 | 74% |
| 11 | koa | 75,906 | 12.69 | 25.00 | 13.10 | 13.3 | 126 | 0 | 72% |
| 12 | hapi | 68,090 | 14.16 | 27.00 | 14.80 | 15.2 | 138 | 0 | 64% |
| 13 | tinyhttp | 55,626 | 17.49 | 32.00 | 9.07 | 28.1 | 188 | 0 | 53% |
| 14 | express | 21,979 | 44.98 | 88.00 | 3.79 | 52.4 | 192 | 0 | 21% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 227,987 | 4.09 | 6.00 | 113.50 | 4.2 | 68 | 0 | 441% |
| 2 | uws | 173,302 | 5.33 | 8.00 | 79.66 | 6.0 | 67 | 0 | 335% |
| 3 | hyper-express | 105,797 | 8.89 | 13.00 | 46.92 | 9.9 | 98 | 0 | 205% |
| 4 | 0http | 56,168 | 17.32 | 40.00 | 27.43 | 24.4 | 174 | 0 | 109% |
| 5 | node-http | 51,690 | 18.85 | 43.00 | 26.18 | 19.7 | 115 | 0 | 100% |
| 6 | fastify | 49,281 | 19.79 | 45.00 | 24.11 | 20.7 | 118 | 0 | 95% |
| 7 | h3 | 47,169 | 20.70 | 48.00 | 22.90 | 21.6 | 111 | 0 | 91% |
| 8 | hono | 46,352 | 21.08 | 48.00 | 21.97 | 22.0 | 108 | 0 | 90% |
| 9 | polka | 44,418 | 22.01 | 51.00 | 21.69 | 23.1 | 105 | 0 | 86% |
| 10 | restify | 35,398 | 27.74 | 67.00 | 17.35 | 28.8 | 115 | 0 | 68% |
| 11 | koa | 32,754 | 30.04 | 71.00 | 15.99 | 31.2 | 120 | 0 | 63% |
| 12 | tinyhttp | 31,461 | 31.28 | 69.00 | 17.55 | 45.0 | 193 | 0 | 61% |
| 13 | hapi | 27,400 | 35.98 | 72.00 | 14.03 | 37.1 | 139 | 0 | 53% |
| 14 | express | 13,740 | 72.22 | 92.00 | 6.71 | 82.5 | 194 | 0 | 27% |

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
