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
Run on 12/25/2026, 10:19:26 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 155,587 | 150,752 | 125,610 | 143,357 | 229% |
| 2 | **kidlat** | 2.6.0 | 130,726 | 128,111 | 155,011 | 137,437 | 220% |
| 3 | hyper-express | 7.0.2 | 165,450 | 155,149 | 74,058 | 123,878 | 198% |
| 4 | 0http | 5.2.0 | 85,602 | 85,216 | 44,842 | 68,902 | 110% |
| 5 | node-http | 22.24.0 | 77,065 | 78,477 | 40,343 | 62,487 | 100% |
| 6 | fastify | 5.12.7 | 77,691 | 76,954 | 38,298 | 61,178 | 98% |
| 7 | h3 | 2.0.2 | 75,026 | 72,640 | 37,641 | 58,977 | 94% |
| 8 | polka | 0.5.2 | 79,042 | 75,138 | 34,013 | 58,675 | 94% |
| 9 | hono | 4.13.13 | 74,288 | 73,077 | 34,975 | 57,476 | 92% |
| 10 | restify | 12.0.0 | 54,042 | 53,418 | 26,512 | 42,457 | 68% |
| 11 | koa | 3.2.1 | 53,818 | 53,478 | 24,562 | 41,348 | 66% |
| 12 | tinyhttp | 3.0.11 | 39,965 | 38,510 | 23,106 | 32,884 | 53% |
| 13 | hapi | 21.4.10 | 37,975 | 36,952 | 18,635 | 29,682 | 48% |
| 14 | express | 5.3.0 | 15,989 | 16,072 | 10,516 | 13,929 | 22% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 165,450 | 5.53 | 9.00 | 22.09 | 6.3 | 78 | 0 | 215% |
| 2 | uws | 155,587 | 6.05 | 9.00 | 23.29 | 5.6 | 57 | 0 | 202% |
| 3 | **kidlat** | 130,726 | 7.20 | 11.00 | 24.56 | 6.2 | 63 | 0 | 170% |
| 4 | 0http | 85,602 | 11.19 | 18.00 | 15.27 | 12.1 | 102 | 0 | 111% |
| 5 | polka | 79,042 | 12.17 | 22.00 | 14.10 | 12.7 | 101 | 0 | 103% |
| 6 | fastify | 77,691 | 12.39 | 23.00 | 13.93 | 13.0 | 105 | 0 | 101% |
| 7 | node-http | 77,065 | 12.47 | 22.00 | 15.14 | 13.1 | 100 | 0 | 100% |
| 8 | h3 | 75,026 | 12.83 | 24.00 | 13.17 | 13.4 | 106 | 0 | 97% |
| 9 | hono | 74,288 | 12.96 | 24.00 | 12.19 | 13.6 | 106 | 0 | 96% |
| 10 | restify | 54,042 | 18.00 | 36.00 | 9.74 | 18.7 | 114 | 0 | 70% |
| 11 | koa | 53,818 | 18.08 | 36.00 | 9.60 | 18.8 | 114 | 0 | 70% |
| 12 | tinyhttp | 39,965 | 24.52 | 47.00 | 6.75 | 39.6 | 173 | 0 | 52% |
| 13 | hapi | 37,975 | 25.82 | 56.00 | 8.48 | 26.9 | 117 | 0 | 49% |
| 14 | express | 15,989 | 62.01 | 82.00 | 2.85 | 73.6 | 155 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 155,149 | 5.92 | 9.00 | 19.83 | 6.7 | 78 | 0 | 198% |
| 2 | uws | 150,752 | 6.23 | 10.00 | 21.71 | 5.8 | 59 | 0 | 192% |
| 3 | **kidlat** | 128,111 | 7.29 | 11.00 | 23.34 | 6.3 | 64 | 0 | 163% |
| 4 | 0http | 85,216 | 11.24 | 19.00 | 14.71 | 12.1 | 106 | 0 | 109% |
| 5 | node-http | 78,477 | 12.25 | 19.00 | 14.89 | 12.8 | 105 | 0 | 100% |
| 6 | fastify | 76,954 | 12.50 | 21.00 | 13.36 | 13.1 | 110 | 0 | 98% |
| 7 | polka | 75,138 | 12.80 | 23.00 | 12.97 | 13.4 | 107 | 0 | 96% |
| 8 | hono | 73,077 | 13.18 | 24.00 | 11.57 | 13.8 | 111 | 0 | 93% |
| 9 | h3 | 72,640 | 13.26 | 24.00 | 12.33 | 13.8 | 111 | 0 | 93% |
| 10 | koa | 53,478 | 18.20 | 37.00 | 9.23 | 18.8 | 123 | 0 | 68% |
| 11 | restify | 53,418 | 18.22 | 35.00 | 9.32 | 18.9 | 125 | 0 | 68% |
| 12 | tinyhttp | 38,510 | 25.47 | 48.00 | 6.28 | 41.3 | 173 | 0 | 49% |
| 13 | hapi | 36,952 | 26.56 | 54.00 | 8.03 | 27.5 | 155 | 0 | 47% |
| 14 | express | 16,072 | 61.68 | 81.00 | 2.77 | 72.6 | 168 | 0 | 20% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 155,011 | 6.10 | 10.00 | 77.17 | 6.2 | 68 | 0 | 384% |
| 2 | uws | 125,610 | 7.50 | 12.00 | 57.74 | 8.4 | 67 | 0 | 311% |
| 3 | hyper-express | 74,058 | 13.03 | 19.00 | 32.84 | 14.3 | 100 | 0 | 184% |
| 4 | 0http | 44,842 | 21.80 | 45.00 | 21.90 | 23.6 | 112 | 0 | 111% |
| 5 | node-http | 40,343 | 24.29 | 52.00 | 20.43 | 25.4 | 109 | 0 | 100% |
| 6 | fastify | 38,298 | 25.61 | 55.00 | 18.74 | 26.8 | 109 | 0 | 95% |
| 7 | h3 | 37,641 | 26.06 | 57.00 | 18.27 | 27.1 | 112 | 0 | 93% |
| 8 | hono | 34,975 | 28.09 | 60.00 | 16.58 | 29.3 | 112 | 0 | 87% |
| 9 | polka | 34,013 | 28.89 | 60.00 | 16.61 | 30.4 | 106 | 0 | 84% |
| 10 | restify | 26,512 | 37.20 | 73.00 | 12.99 | 38.7 | 114 | 0 | 66% |
| 11 | koa | 24,562 | 40.19 | 77.00 | 11.99 | 41.9 | 114 | 0 | 61% |
| 12 | tinyhttp | 23,106 | 42.77 | 85.00 | 12.89 | 65.3 | 190 | 0 | 57% |
| 13 | hapi | 18,635 | 53.13 | 81.00 | 9.54 | 54.6 | 157 | 0 | 46% |
| 14 | express | 10,516 | 94.49 | 129.00 | 5.13 | 110.6 | 177 | 0 | 26% |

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
