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
Run on 12/30/2026, 19:42:17 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 154,739 | 157,107 | 130,378 | 146,893 | 236% |
| 2 | **kidlat** | 2.6.0 | 131,331 | 135,440 | 153,504 | 139,769 | 224% |
| 3 | hyper-express | 7.0.2 | 167,978 | 157,971 | 75,523 | 126,077 | 202% |
| 4 | node-http | 22.24.0 | 76,699 | 77,426 | 40,834 | 62,359 | 100% |
| 5 | fastify | 5.12.7 | 76,496 | 75,669 | 37,719 | 60,215 | 97% |
| 6 | 0http | 5.2.0 | 73,325 | 70,933 | 38,702 | 58,606 | 94% |
| 7 | polka | 0.5.2 | 78,560 | 74,370 | 33,656 | 58,150 | 93% |
| 8 | h3 | 2.0.2 | 74,798 | 70,397 | 37,026 | 57,985 | 93% |
| 9 | hono | 4.13.13 | 72,937 | 71,832 | 34,714 | 56,658 | 91% |
| 10 | restify | 12.0.0 | 57,022 | 55,157 | 26,930 | 43,916 | 70% |
| 11 | koa | 3.2.1 | 55,307 | 54,808 | 24,481 | 42,023 | 67% |
| 12 | hapi | 21.4.10 | 52,542 | 50,135 | 21,286 | 38,275 | 61% |
| 13 | tinyhttp | 3.0.11 | 40,405 | 40,006 | 23,626 | 33,676 | 54% |
| 14 | express | 5.3.0 | 15,981 | 15,617 | 10,191 | 13,650 | 22% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 167,978 | 5.40 | 9.00 | 22.43 | 6.2 | 79 | 0 | 219% |
| 2 | uws | 154,739 | 6.08 | 10.00 | 23.17 | 5.7 | 57 | 0 | 202% |
| 3 | **kidlat** | 131,331 | 7.18 | 11.00 | 24.68 | 6.3 | 63 | 0 | 171% |
| 4 | polka | 78,560 | 12.25 | 20.00 | 14.01 | 12.8 | 99 | 0 | 102% |
| 5 | node-http | 76,699 | 12.53 | 22.00 | 15.07 | 13.1 | 103 | 0 | 100% |
| 6 | fastify | 76,496 | 12.57 | 21.00 | 13.71 | 13.2 | 107 | 0 | 100% |
| 7 | h3 | 74,798 | 12.86 | 23.00 | 13.13 | 13.5 | 107 | 0 | 98% |
| 8 | 0http | 73,325 | 13.15 | 28.00 | 13.08 | 18.8 | 144 | 0 | 96% |
| 9 | hono | 72,937 | 13.20 | 25.00 | 11.96 | 13.8 | 104 | 0 | 95% |
| 10 | restify | 57,022 | 17.03 | 32.00 | 10.28 | 17.7 | 117 | 0 | 74% |
| 11 | koa | 55,307 | 17.58 | 35.00 | 9.86 | 18.3 | 119 | 0 | 72% |
| 12 | hapi | 52,542 | 18.51 | 36.00 | 11.72 | 19.4 | 126 | 0 | 69% |
| 13 | tinyhttp | 40,405 | 24.24 | 48.00 | 6.82 | 39.0 | 188 | 0 | 53% |
| 14 | express | 15,981 | 62.05 | 83.00 | 2.85 | 72.5 | 162 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 157,971 | 5.80 | 9.00 | 20.19 | 6.6 | 78 | 0 | 204% |
| 2 | uws | 157,107 | 5.96 | 9.00 | 22.63 | 5.7 | 59 | 0 | 203% |
| 3 | **kidlat** | 135,440 | 7.01 | 11.00 | 24.67 | 6.3 | 63 | 0 | 175% |
| 4 | node-http | 77,426 | 12.41 | 21.00 | 14.69 | 13.0 | 108 | 0 | 100% |
| 5 | fastify | 75,669 | 12.71 | 21.00 | 13.13 | 13.3 | 112 | 0 | 98% |
| 6 | polka | 74,370 | 12.94 | 22.00 | 12.84 | 13.5 | 104 | 0 | 96% |
| 7 | hono | 71,832 | 13.40 | 25.00 | 11.37 | 14.0 | 108 | 0 | 93% |
| 8 | 0http | 70,933 | 13.61 | 28.00 | 12.24 | 19.4 | 144 | 0 | 92% |
| 9 | h3 | 70,397 | 13.69 | 26.00 | 11.95 | 14.3 | 111 | 0 | 91% |
| 10 | restify | 55,157 | 17.63 | 35.00 | 9.63 | 18.2 | 127 | 0 | 71% |
| 11 | koa | 54,808 | 17.75 | 32.00 | 9.46 | 18.4 | 128 | 0 | 71% |
| 12 | hapi | 50,135 | 19.46 | 39.00 | 10.90 | 20.6 | 142 | 0 | 65% |
| 13 | tinyhttp | 40,006 | 24.50 | 46.00 | 6.52 | 39.3 | 188 | 0 | 52% |
| 14 | express | 15,617 | 63.50 | 83.00 | 2.70 | 73.6 | 171 | 0 | 20% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 153,504 | 6.15 | 10.00 | 76.42 | 6.3 | 68 | 0 | 376% |
| 2 | uws | 130,378 | 7.19 | 12.00 | 59.93 | 8.1 | 67 | 0 | 319% |
| 3 | hyper-express | 75,523 | 12.76 | 18.00 | 33.49 | 13.8 | 99 | 0 | 185% |
| 4 | node-http | 40,834 | 23.99 | 49.00 | 20.68 | 25.1 | 109 | 0 | 100% |
| 5 | 0http | 38,702 | 25.33 | 55.00 | 18.90 | 35.9 | 168 | 0 | 95% |
| 6 | fastify | 37,719 | 26.01 | 56.00 | 18.45 | 27.1 | 113 | 0 | 92% |
| 7 | h3 | 37,026 | 26.51 | 55.00 | 17.97 | 27.6 | 113 | 0 | 91% |
| 8 | hono | 34,714 | 28.30 | 61.00 | 16.45 | 29.5 | 112 | 0 | 85% |
| 9 | polka | 33,656 | 29.21 | 62.00 | 16.43 | 30.6 | 105 | 0 | 82% |
| 10 | restify | 26,930 | 36.62 | 70.00 | 13.20 | 37.9 | 115 | 0 | 66% |
| 11 | koa | 24,481 | 40.32 | 79.00 | 11.95 | 41.9 | 119 | 0 | 60% |
| 12 | tinyhttp | 23,626 | 41.82 | 83.00 | 13.18 | 62.8 | 193 | 0 | 58% |
| 13 | hapi | 21,286 | 46.45 | 79.00 | 10.90 | 47.8 | 142 | 0 | 52% |
| 14 | express | 10,191 | 97.52 | 133.00 | 4.98 | 113.2 | 178 | 0 | 25% |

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
