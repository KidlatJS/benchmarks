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
Run on 12/25/2026, 05:54:23 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 150,557 | 152,595 | 129,286 | 143,746 | 236% |
| 2 | **kidlat** | 2.6.0 | 128,192 | 128,395 | 151,370 | 135,566 | 223% |
| 3 | hyper-express | 7.0.2 | 166,541 | 148,479 | 74,203 | 122,425 | 201% |
| 4 | node-http | 22.24.0 | 76,045 | 75,826 | 39,191 | 60,910 | 100% |
| 5 | fastify | 5.12.7 | 76,778 | 75,928 | 37,202 | 60,081 | 99% |
| 6 | h3 | 2.0.2 | 75,976 | 72,197 | 36,617 | 58,564 | 96% |
| 7 | polka | 0.5.2 | 78,434 | 75,227 | 33,407 | 58,197 | 96% |
| 8 | 0http | 5.2.0 | 71,041 | 69,534 | 37,823 | 57,168 | 94% |
| 9 | hono | 4.13.13 | 73,828 | 71,551 | 34,448 | 56,668 | 93% |
| 10 | restify | 12.0.0 | 53,011 | 52,093 | 25,964 | 41,544 | 68% |
| 11 | koa | 3.2.1 | 53,694 | 52,890 | 23,977 | 40,835 | 67% |
| 12 | hapi | 21.4.10 | 51,990 | 50,475 | 20,963 | 38,032 | 62% |
| 13 | tinyhttp | 3.0.11 | 38,954 | 38,990 | 23,012 | 32,695 | 54% |
| 14 | express | 5.3.0 | 16,122 | 15,898 | 10,167 | 13,761 | 23% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 166,541 | 5.48 | 9.00 | 22.24 | 6.3 | 70 | 0 | 219% |
| 2 | uws | 150,557 | 6.16 | 10.00 | 22.54 | 5.8 | 57 | 0 | 198% |
| 3 | **kidlat** | 128,192 | 7.24 | 11.00 | 24.08 | 6.4 | 63 | 0 | 169% |
| 4 | polka | 78,434 | 12.27 | 21.00 | 13.99 | 12.9 | 98 | 0 | 103% |
| 5 | fastify | 76,778 | 12.52 | 22.00 | 13.77 | 13.1 | 106 | 0 | 101% |
| 6 | node-http | 76,045 | 12.63 | 21.00 | 14.94 | 13.2 | 102 | 0 | 100% |
| 7 | h3 | 75,976 | 12.66 | 22.00 | 13.33 | 13.3 | 107 | 0 | 100% |
| 8 | hono | 73,828 | 13.04 | 24.00 | 12.11 | 13.7 | 103 | 0 | 97% |
| 9 | 0http | 71,041 | 13.58 | 28.00 | 12.67 | 19.5 | 144 | 0 | 93% |
| 10 | koa | 53,694 | 18.14 | 37.00 | 9.58 | 18.8 | 116 | 0 | 71% |
| 11 | restify | 53,011 | 18.36 | 37.00 | 9.56 | 19.0 | 113 | 0 | 70% |
| 12 | hapi | 51,990 | 18.73 | 36.00 | 11.60 | 19.6 | 125 | 0 | 68% |
| 13 | tinyhttp | 38,954 | 25.17 | 49.00 | 6.58 | 41.2 | 178 | 0 | 51% |
| 14 | express | 16,122 | 61.47 | 82.00 | 2.87 | 71.9 | 174 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 152,595 | 6.08 | 9.00 | 21.97 | 5.8 | 59 | 0 | 201% |
| 2 | hyper-express | 148,479 | 6.28 | 10.00 | 18.98 | 7.0 | 79 | 0 | 196% |
| 3 | **kidlat** | 128,395 | 7.23 | 10.00 | 23.38 | 6.4 | 63 | 0 | 169% |
| 4 | fastify | 75,928 | 12.66 | 21.00 | 13.18 | 13.2 | 111 | 0 | 100% |
| 5 | node-http | 75,826 | 12.67 | 22.00 | 14.39 | 13.2 | 107 | 0 | 100% |
| 6 | polka | 75,227 | 12.79 | 24.00 | 12.98 | 13.3 | 103 | 0 | 99% |
| 7 | h3 | 72,197 | 13.33 | 23.00 | 12.26 | 13.9 | 111 | 0 | 95% |
| 8 | hono | 71,551 | 13.46 | 25.00 | 11.33 | 14.1 | 108 | 0 | 94% |
| 9 | 0http | 69,534 | 13.88 | 28.00 | 12.00 | 19.9 | 144 | 0 | 92% |
| 10 | koa | 52,890 | 18.42 | 37.00 | 9.13 | 19.1 | 124 | 0 | 70% |
| 11 | restify | 52,093 | 18.69 | 37.00 | 9.09 | 19.3 | 124 | 0 | 69% |
| 12 | hapi | 50,475 | 19.33 | 37.00 | 10.97 | 20.1 | 142 | 0 | 67% |
| 13 | tinyhttp | 38,990 | 25.15 | 48.00 | 6.36 | 41.7 | 183 | 0 | 51% |
| 14 | express | 15,898 | 62.37 | 83.00 | 2.74 | 72.2 | 174 | 0 | 21% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 151,370 | 6.14 | 9.00 | 75.35 | 6.4 | 68 | 0 | 386% |
| 2 | uws | 129,286 | 7.29 | 12.00 | 59.43 | 8.1 | 67 | 0 | 330% |
| 3 | hyper-express | 74,203 | 12.97 | 19.00 | 32.91 | 14.1 | 99 | 0 | 189% |
| 4 | node-http | 39,191 | 25.01 | 54.00 | 19.85 | 26.1 | 113 | 0 | 100% |
| 5 | 0http | 37,823 | 25.94 | 56.00 | 18.47 | 37.1 | 168 | 0 | 97% |
| 6 | fastify | 37,202 | 26.38 | 55.00 | 18.20 | 27.5 | 112 | 0 | 95% |
| 7 | h3 | 36,617 | 26.81 | 57.00 | 17.77 | 27.9 | 111 | 0 | 93% |
| 8 | hono | 34,448 | 28.53 | 58.00 | 16.33 | 29.7 | 110 | 0 | 88% |
| 9 | polka | 33,407 | 29.43 | 62.00 | 16.31 | 30.8 | 105 | 0 | 85% |
| 10 | restify | 25,964 | 38.00 | 74.00 | 12.73 | 39.4 | 114 | 0 | 66% |
| 11 | koa | 23,977 | 41.19 | 80.00 | 11.71 | 42.9 | 114 | 0 | 61% |
| 12 | tinyhttp | 23,012 | 42.94 | 85.00 | 12.84 | 64.0 | 187 | 0 | 59% |
| 13 | hapi | 20,963 | 47.18 | 72.00 | 10.73 | 48.5 | 142 | 0 | 53% |
| 14 | express | 10,167 | 97.73 | 131.00 | 4.96 | 112.5 | 175 | 0 | 26% |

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
