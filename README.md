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
Run on 12/26/2026, 01:34:26 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 125,237 | 130,292 | 150,560 | 134,933 | 232% |
| 2 | uws | 20.71.0 | 144,323 | 143,597 | 118,435 | 134,892 | 232% |
| 3 | hyper-express | 7.0.2 | 157,840 | 148,928 | 74,136 | 120,339 | 207% |
| 4 | node-http | 22.24.0 | 72,736 | 72,963 | 37,215 | 58,236 | 100% |
| 5 | fastify | 5.12.7 | 73,869 | 73,378 | 36,324 | 58,175 | 100% |
| 6 | h3 | 2.0.2 | 72,448 | 68,140 | 34,783 | 55,581 | 95% |
| 7 | polka | 0.5.2 | 75,118 | 70,437 | 32,258 | 55,470 | 95% |
| 8 | hono | 4.13.13 | 71,810 | 70,301 | 33,279 | 55,179 | 95% |
| 9 | 0http | 5.2.0 | 67,216 | 65,523 | 35,736 | 53,991 | 93% |
| 10 | restify | 12.0.0 | 51,777 | 51,436 | 25,442 | 40,768 | 70% |
| 11 | koa | 3.2.1 | 50,534 | 50,015 | 24,239 | 39,422 | 68% |
| 12 | hapi | 21.4.10 | 46,485 | 44,751 | 19,974 | 34,636 | 59% |
| 13 | tinyhttp | 3.0.11 | 37,313 | 37,328 | 22,324 | 31,445 | 54% |
| 14 | express | 5.3.0 | 15,432 | 15,147 | 9,934 | 13,242 | 23% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 157,840 | 5.83 | 9.00 | 21.07 | 6.6 | 78 | 0 | 217% |
| 2 | uws | 144,323 | 6.35 | 10.00 | 21.61 | 5.9 | 57 | 0 | 198% |
| 3 | **kidlat** | 125,237 | 7.47 | 12.00 | 23.52 | 6.5 | 63 | 0 | 172% |
| 4 | polka | 75,118 | 12.81 | 23.00 | 13.40 | 13.4 | 101 | 0 | 103% |
| 5 | fastify | 73,869 | 13.03 | 23.00 | 13.24 | 13.6 | 103 | 0 | 102% |
| 6 | node-http | 72,736 | 13.26 | 22.00 | 14.29 | 13.9 | 103 | 0 | 100% |
| 7 | h3 | 72,448 | 13.30 | 22.00 | 12.71 | 13.9 | 103 | 0 | 100% |
| 8 | hono | 71,810 | 13.43 | 23.00 | 11.78 | 14.0 | 108 | 0 | 99% |
| 9 | 0http | 67,216 | 14.37 | 30.00 | 11.99 | 20.9 | 144 | 0 | 92% |
| 10 | restify | 51,777 | 18.81 | 35.00 | 9.33 | 19.5 | 113 | 0 | 71% |
| 11 | koa | 50,534 | 19.29 | 39.00 | 9.01 | 20.0 | 120 | 0 | 69% |
| 12 | hapi | 46,485 | 21.01 | 39.00 | 10.37 | 22.0 | 122 | 0 | 64% |
| 13 | tinyhttp | 37,313 | 26.30 | 50.00 | 6.30 | 42.6 | 181 | 0 | 51% |
| 14 | express | 15,432 | 64.27 | 84.00 | 2.75 | 76.2 | 171 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 148,928 | 6.31 | 10.00 | 19.03 | 7.0 | 78 | 0 | 204% |
| 2 | uws | 143,597 | 6.38 | 10.00 | 20.68 | 6.0 | 59 | 0 | 197% |
| 3 | **kidlat** | 130,292 | 7.20 | 11.00 | 23.73 | 6.4 | 64 | 0 | 179% |
| 4 | fastify | 73,378 | 13.12 | 22.00 | 12.74 | 13.7 | 108 | 0 | 101% |
| 5 | node-http | 72,963 | 13.22 | 21.00 | 13.85 | 13.8 | 107 | 0 | 100% |
| 6 | polka | 70,437 | 13.71 | 24.00 | 12.16 | 14.3 | 106 | 0 | 97% |
| 7 | hono | 70,301 | 13.74 | 23.00 | 11.13 | 14.3 | 113 | 0 | 96% |
| 8 | h3 | 68,140 | 14.18 | 25.00 | 11.57 | 14.8 | 108 | 0 | 93% |
| 9 | 0http | 65,523 | 14.77 | 31.00 | 11.31 | 21.4 | 144 | 0 | 90% |
| 10 | restify | 51,436 | 18.94 | 37.00 | 8.98 | 19.6 | 123 | 0 | 70% |
| 11 | koa | 50,015 | 19.49 | 38.00 | 8.63 | 20.1 | 129 | 0 | 69% |
| 12 | hapi | 44,751 | 21.85 | 40.00 | 9.73 | 22.7 | 155 | 0 | 61% |
| 13 | tinyhttp | 37,328 | 26.29 | 50.00 | 6.09 | 42.6 | 180 | 0 | 51% |
| 14 | express | 15,147 | 65.47 | 87.00 | 2.61 | 76.9 | 171 | 0 | 21% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 150,560 | 6.20 | 10.00 | 74.95 | 6.4 | 69 | 0 | 405% |
| 2 | uws | 118,435 | 7.90 | 13.00 | 54.44 | 8.9 | 66 | 0 | 318% |
| 3 | hyper-express | 74,136 | 13.00 | 19.00 | 32.88 | 14.2 | 99 | 0 | 199% |
| 4 | node-http | 37,215 | 26.37 | 57.00 | 18.84 | 27.6 | 113 | 0 | 100% |
| 5 | fastify | 36,324 | 27.02 | 58.00 | 17.77 | 28.3 | 111 | 0 | 98% |
| 6 | 0http | 35,736 | 27.49 | 58.00 | 17.45 | 39.6 | 169 | 0 | 96% |
| 7 | h3 | 34,783 | 28.24 | 61.00 | 16.88 | 29.5 | 114 | 0 | 93% |
| 8 | hono | 33,279 | 29.55 | 63.00 | 15.77 | 30.8 | 111 | 0 | 89% |
| 9 | polka | 32,258 | 30.49 | 62.00 | 15.75 | 32.1 | 105 | 0 | 87% |
| 10 | restify | 25,442 | 38.79 | 75.00 | 12.47 | 40.3 | 125 | 0 | 68% |
| 11 | koa | 24,239 | 40.74 | 76.00 | 11.84 | 42.6 | 114 | 0 | 65% |
| 12 | tinyhttp | 22,324 | 44.28 | 86.00 | 12.45 | 66.8 | 185 | 0 | 60% |
| 13 | hapi | 19,974 | 49.54 | 73.00 | 10.23 | 51.1 | 155 | 0 | 54% |
| 14 | express | 9,934 | 100.07 | 133.00 | 4.85 | 117.1 | 172 | 0 | 27% |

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
