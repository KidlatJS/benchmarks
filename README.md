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
Run on 12/23/2026, 08:17:27 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 209,914 | 207,328 | 192,035 | 202,936 | 213% |
| 2 | **kidlat** | 2.6.0 | 176,765 | 177,488 | 211,693 | 187,971 | 198% |
| 3 | hyper-express | 7.0.2 | 243,168 | 236,566 | 110,341 | 185,153 | 195% |
| 4 | 0http | 5.2.0 | 125,645 | 123,453 | 66,403 | 100,990 | 106% |
| 5 | fastify | 5.12.7 | 118,370 | 117,054 | 63,744 | 95,945 | 101% |
| 6 | node-http | 22.24.0 | 115,301 | 115,061 | 64,922 | 95,145 | 100% |
| 7 | polka | 0.5.2 | 118,557 | 113,026 | 56,481 | 91,131 | 96% |
| 8 | h3 | 2.0.2 | 115,498 | 109,429 | 59,746 | 91,062 | 96% |
| 9 | hono | 4.13.13 | 116,445 | 112,392 | 57,570 | 90,995 | 96% |
| 10 | restify | 12.0.0 | 86,314 | 85,936 | 44,944 | 69,339 | 73% |
| 11 | koa | 3.2.1 | 82,392 | 81,437 | 40,811 | 64,937 | 68% |
| 12 | hapi | 21.4.10 | 76,197 | 74,299 | 33,530 | 57,471 | 60% |
| 13 | tinyhttp | 3.0.11 | 59,976 | 59,256 | 37,618 | 51,133 | 54% |
| 14 | express | 5.3.0 | 22,457 | 22,419 | 15,122 | 19,672 | 21% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 243,168 | 3.60 | 6.00 | 32.46 | 4.3 | 78 | 0 | 211% |
| 2 | uws | 209,914 | 4.17 | 6.00 | 31.43 | 4.4 | 57 | 0 | 182% |
| 3 | **kidlat** | 176,765 | 5.15 | 8.00 | 33.22 | 5.3 | 63 | 0 | 153% |
| 4 | 0http | 125,645 | 7.46 | 11.00 | 22.41 | 8.2 | 103 | 0 | 109% |
| 5 | polka | 118,557 | 7.95 | 12.00 | 21.14 | 8.5 | 98 | 0 | 103% |
| 6 | fastify | 118,370 | 7.96 | 11.00 | 21.22 | 8.5 | 106 | 0 | 103% |
| 7 | hono | 116,445 | 8.02 | 12.00 | 19.10 | 8.7 | 106 | 0 | 101% |
| 8 | h3 | 115,498 | 8.11 | 13.00 | 20.27 | 8.7 | 107 | 0 | 100% |
| 9 | node-http | 115,301 | 8.19 | 12.00 | 22.65 | 8.7 | 105 | 0 | 100% |
| 10 | restify | 86,314 | 11.15 | 21.00 | 15.56 | 11.7 | 113 | 0 | 75% |
| 11 | koa | 82,392 | 11.70 | 23.00 | 14.69 | 12.3 | 117 | 0 | 71% |
| 12 | hapi | 76,197 | 12.73 | 24.00 | 17.00 | 13.4 | 121 | 0 | 66% |
| 13 | tinyhttp | 59,976 | 16.16 | 30.00 | 10.12 | 26.5 | 175 | 0 | 52% |
| 14 | express | 22,457 | 44.01 | 85.00 | 4.00 | 51.8 | 189 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 236,566 | 3.94 | 5.00 | 30.23 | 4.5 | 78 | 0 | 206% |
| 2 | uws | 207,328 | 4.19 | 6.00 | 29.86 | 4.4 | 59 | 0 | 180% |
| 3 | **kidlat** | 177,488 | 5.10 | 7.00 | 32.33 | 5.2 | 63 | 0 | 154% |
| 4 | 0http | 123,453 | 7.60 | 11.00 | 21.31 | 8.4 | 106 | 0 | 107% |
| 5 | fastify | 117,054 | 8.02 | 12.00 | 20.32 | 8.6 | 112 | 0 | 102% |
| 6 | node-http | 115,061 | 8.21 | 12.00 | 21.84 | 8.7 | 110 | 0 | 100% |
| 7 | polka | 113,026 | 8.35 | 12.00 | 19.51 | 8.9 | 104 | 0 | 98% |
| 8 | hono | 112,392 | 8.42 | 14.00 | 17.79 | 8.9 | 110 | 0 | 98% |
| 9 | h3 | 109,429 | 8.67 | 12.00 | 18.57 | 9.2 | 112 | 0 | 95% |
| 10 | restify | 85,936 | 11.08 | 21.00 | 15.00 | 11.7 | 123 | 0 | 75% |
| 11 | koa | 81,437 | 11.90 | 23.00 | 14.06 | 12.4 | 126 | 0 | 71% |
| 12 | hapi | 74,299 | 12.99 | 24.00 | 16.16 | 13.7 | 121 | 0 | 65% |
| 13 | tinyhttp | 59,256 | 16.36 | 30.00 | 9.66 | 26.6 | 175 | 0 | 51% |
| 14 | express | 22,419 | 44.08 | 84.00 | 3.87 | 51.7 | 189 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 211,693 | 4.26 | 7.00 | 105.38 | 4.6 | 67 | 0 | 326% |
| 2 | uws | 192,035 | 4.71 | 7.00 | 88.28 | 5.5 | 68 | 0 | 296% |
| 3 | hyper-express | 110,341 | 8.61 | 11.00 | 48.93 | 9.5 | 99 | 0 | 170% |
| 4 | 0http | 66,403 | 14.54 | 32.00 | 32.42 | 15.9 | 116 | 0 | 102% |
| 5 | node-http | 64,922 | 14.89 | 34.00 | 32.88 | 15.8 | 110 | 0 | 100% |
| 6 | fastify | 63,744 | 15.19 | 34.00 | 31.18 | 16.1 | 112 | 0 | 98% |
| 7 | h3 | 59,746 | 16.27 | 38.00 | 29.00 | 17.1 | 114 | 0 | 92% |
| 8 | hono | 57,570 | 16.84 | 38.00 | 27.29 | 17.8 | 112 | 0 | 89% |
| 9 | polka | 56,481 | 17.22 | 41.00 | 27.58 | 18.3 | 105 | 0 | 87% |
| 10 | restify | 44,944 | 21.72 | 48.00 | 22.03 | 22.8 | 116 | 0 | 69% |
| 11 | koa | 40,811 | 24.03 | 53.00 | 19.93 | 25.2 | 116 | 0 | 63% |
| 12 | tinyhttp | 37,618 | 26.09 | 58.00 | 20.99 | 40.3 | 190 | 0 | 58% |
| 13 | hapi | 33,530 | 29.34 | 65.00 | 17.17 | 30.4 | 135 | 0 | 52% |
| 14 | express | 15,122 | 65.58 | 84.00 | 7.38 | 77.0 | 190 | 0 | 23% |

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
