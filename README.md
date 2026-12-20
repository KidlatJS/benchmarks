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
Run on 12/21/2026, 03:11:42 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 145,808 | 149,165 | 128,732 | 140,943 | 271% |
| 2 | **kidlat** | 2.6.0 | 133,812 | 133,546 | 142,849 | 136,668 | 262% |
| 3 | hyper-express | 7.0.2 | 148,755 | 138,646 | 71,167 | 113,646 | 218% |
| 4 | 0http | 5.2.0 | 67,534 | 65,193 | 35,476 | 53,854 | 103% |
| 5 | node-http | 22.24.0 | 65,928 | 66,508 | 32,202 | 52,072 | 100% |
| 6 | fastify | 5.12.7 | 66,777 | 66,390 | 31,005 | 51,609 | 99% |
| 7 | polka | 0.5.2 | 68,462 | 65,974 | 27,455 | 49,867 | 96% |
| 8 | h3 | 2.0.2 | 65,666 | 60,935 | 29,885 | 49,267 | 95% |
| 9 | hono | 4.13.13 | 63,720 | 62,474 | 28,332 | 48,315 | 93% |
| 10 | restify | 12.0.0 | 49,917 | 48,321 | 21,922 | 37,534 | 72% |
| 11 | koa | 3.2.1 | 49,496 | 47,679 | 19,107 | 35,593 | 68% |
| 12 | hapi | 21.4.10 | 45,591 | 44,521 | 15,462 | 31,543 | 61% |
| 13 | tinyhttp | 3.0.11 | 35,327 | 34,860 | 19,752 | 28,974 | 56% |
| 14 | express | 5.3.0 | 15,817 | 15,345 | 8,987 | 12,969 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 148,755 | 6.16 | 10.00 | 19.86 | 6.9 | 70 | 0 | 226% |
| 2 | uws | 145,808 | 6.28 | 10.00 | 21.83 | 6.5 | 57 | 0 | 221% |
| 3 | **kidlat** | 133,812 | 7.15 | 10.00 | 25.14 | 7.2 | 63 | 0 | 203% |
| 4 | polka | 68,462 | 14.13 | 28.00 | 12.21 | 14.7 | 100 | 0 | 104% |
| 5 | 0http | 67,534 | 14.31 | 26.00 | 12.04 | 15.2 | 105 | 0 | 102% |
| 6 | fastify | 66,777 | 14.47 | 28.00 | 11.97 | 15.1 | 106 | 0 | 101% |
| 7 | node-http | 65,928 | 14.66 | 29.00 | 12.95 | 15.3 | 105 | 0 | 100% |
| 8 | h3 | 65,666 | 14.72 | 29.00 | 11.52 | 15.3 | 107 | 0 | 100% |
| 9 | hono | 63,720 | 15.19 | 30.00 | 10.45 | 15.8 | 103 | 0 | 97% |
| 10 | restify | 49,917 | 19.53 | 40.00 | 9.00 | 20.2 | 113 | 0 | 76% |
| 11 | koa | 49,496 | 19.71 | 38.00 | 8.83 | 20.4 | 119 | 0 | 75% |
| 12 | hapi | 45,591 | 21.42 | 45.00 | 10.17 | 22.3 | 120 | 0 | 69% |
| 13 | tinyhttp | 35,327 | 27.81 | 58.00 | 5.96 | 41.3 | 175 | 0 | 54% |
| 14 | express | 15,817 | 62.67 | 86.00 | 2.82 | 75.6 | 160 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 149,165 | 6.17 | 9.00 | 21.48 | 6.4 | 59 | 0 | 224% |
| 2 | hyper-express | 138,646 | 6.62 | 12.00 | 17.72 | 7.4 | 79 | 0 | 208% |
| 3 | **kidlat** | 133,546 | 7.12 | 10.00 | 24.33 | 7.2 | 63 | 0 | 201% |
| 4 | node-http | 66,508 | 14.52 | 29.00 | 12.62 | 15.1 | 110 | 0 | 100% |
| 5 | fastify | 66,390 | 14.55 | 28.00 | 11.52 | 15.1 | 112 | 0 | 100% |
| 6 | polka | 65,974 | 14.65 | 28.00 | 11.39 | 15.2 | 106 | 0 | 99% |
| 7 | 0http | 65,193 | 14.84 | 27.00 | 11.25 | 15.7 | 109 | 0 | 98% |
| 8 | hono | 62,474 | 15.52 | 32.00 | 9.89 | 16.1 | 108 | 0 | 94% |
| 9 | h3 | 60,935 | 15.92 | 34.00 | 10.34 | 16.5 | 111 | 0 | 92% |
| 10 | restify | 48,321 | 20.20 | 43.00 | 8.43 | 20.8 | 123 | 0 | 73% |
| 11 | koa | 47,679 | 20.47 | 43.00 | 8.23 | 21.1 | 128 | 0 | 72% |
| 12 | hapi | 44,521 | 21.95 | 46.00 | 9.68 | 22.8 | 135 | 0 | 67% |
| 13 | tinyhttp | 34,860 | 28.19 | 58.00 | 5.68 | 42.0 | 175 | 0 | 52% |
| 14 | express | 15,345 | 64.61 | 89.00 | 2.65 | 77.4 | 167 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 142,849 | 6.46 | 11.00 | 71.11 | 6.8 | 67 | 0 | 444% |
| 2 | uws | 128,732 | 7.22 | 12.00 | 59.18 | 8.0 | 67 | 0 | 400% |
| 3 | hyper-express | 71,167 | 13.62 | 22.00 | 31.56 | 14.5 | 100 | 0 | 221% |
| 4 | 0http | 35,476 | 27.68 | 60.00 | 17.32 | 29.3 | 114 | 0 | 110% |
| 5 | node-http | 32,202 | 30.54 | 64.00 | 16.31 | 31.6 | 109 | 0 | 100% |
| 6 | fastify | 31,005 | 31.75 | 65.00 | 15.17 | 32.8 | 110 | 0 | 96% |
| 7 | h3 | 29,885 | 32.96 | 68.00 | 14.51 | 34.0 | 109 | 0 | 93% |
| 8 | hono | 28,332 | 34.78 | 70.00 | 13.43 | 35.9 | 108 | 0 | 88% |
| 9 | polka | 27,455 | 35.91 | 73.00 | 13.41 | 37.2 | 107 | 0 | 85% |
| 10 | restify | 21,922 | 45.09 | 80.00 | 10.75 | 46.4 | 119 | 0 | 68% |
| 11 | tinyhttp | 19,752 | 50.10 | 83.00 | 11.02 | 68.4 | 179 | 0 | 61% |
| 12 | koa | 19,107 | 51.83 | 87.00 | 9.33 | 53.4 | 116 | 0 | 59% |
| 13 | hapi | 15,462 | 64.11 | 98.00 | 7.92 | 65.4 | 136 | 0 | 48% |
| 14 | express | 8,987 | 110.65 | 150.00 | 4.39 | 127.6 | 168 | 0 | 28% |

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
