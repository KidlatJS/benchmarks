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
Run on 12/27/2026, 14:58:26 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 191,613 | 200,326 | 187,587 | 193,103 | 209% |
| 2 | hyper-express | 7.0.2 | 236,410 | 220,982 | 107,566 | 177,787 | 193% |
| 3 | **kidlat** | 2.6.0 | 165,882 | 164,707 | 195,325 | 174,752 | 189% |
| 4 | node-http | 22.24.0 | 111,928 | 111,691 | 62,952 | 92,326 | 100% |
| 5 | fastify | 5.12.7 | 114,006 | 111,037 | 60,346 | 91,414 | 99% |
| 6 | h3 | 2.0.2 | 111,494 | 106,496 | 60,088 | 89,356 | 97% |
| 7 | hono | 4.13.13 | 112,677 | 108,611 | 56,308 | 88,327 | 96% |
| 8 | polka | 0.5.2 | 116,693 | 109,427 | 53,735 | 88,202 | 96% |
| 9 | 0http | 5.2.0 | 98,453 | 95,781 | 49,203 | 77,416 | 84% |
| 10 | koa | 3.2.1 | 81,069 | 79,234 | 40,690 | 63,937 | 69% |
| 11 | restify | 12.0.0 | 78,894 | 76,534 | 40,167 | 62,363 | 68% |
| 12 | tinyhttp | 3.0.11 | 55,780 | 55,560 | 35,298 | 47,826 | 52% |
| 13 | hapi | 21.4.10 | 55,389 | 53,475 | 27,167 | 43,172 | 47% |
| 14 | express | 5.3.0 | 20,801 | 21,187 | 14,312 | 18,476 | 20% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 236,410 | 3.79 | 6.00 | 31.56 | 4.5 | 78 | 0 | 211% |
| 2 | uws | 191,613 | 4.75 | 7.00 | 28.69 | 4.7 | 57 | 0 | 171% |
| 3 | **kidlat** | 165,882 | 5.47 | 8.00 | 31.17 | 5.5 | 63 | 0 | 148% |
| 4 | polka | 116,693 | 8.04 | 11.00 | 20.81 | 8.6 | 97 | 0 | 104% |
| 5 | fastify | 114,006 | 8.28 | 13.00 | 20.44 | 8.8 | 106 | 0 | 102% |
| 6 | hono | 112,677 | 8.40 | 13.00 | 18.48 | 8.9 | 107 | 0 | 101% |
| 7 | node-http | 111,928 | 8.40 | 12.00 | 21.99 | 9.0 | 105 | 0 | 100% |
| 8 | h3 | 111,494 | 8.49 | 14.00 | 19.56 | 9.0 | 103 | 0 | 100% |
| 9 | 0http | 98,453 | 9.69 | 20.00 | 17.56 | 14.1 | 141 | 0 | 88% |
| 10 | koa | 81,069 | 11.94 | 23.00 | 14.46 | 12.4 | 120 | 0 | 72% |
| 11 | restify | 78,894 | 12.20 | 23.00 | 14.22 | 12.8 | 115 | 0 | 70% |
| 12 | tinyhttp | 55,780 | 17.44 | 33.00 | 9.42 | 29.2 | 191 | 0 | 50% |
| 13 | hapi | 55,389 | 17.57 | 36.00 | 12.36 | 18.4 | 117 | 0 | 49% |
| 14 | express | 20,801 | 47.55 | 86.00 | 3.71 | 58.3 | 187 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 220,982 | 4.11 | 6.00 | 28.24 | 4.8 | 78 | 0 | 198% |
| 2 | uws | 200,326 | 4.35 | 7.00 | 28.85 | 4.6 | 59 | 0 | 179% |
| 3 | **kidlat** | 164,707 | 5.47 | 8.00 | 30.00 | 5.6 | 64 | 0 | 147% |
| 4 | node-http | 111,691 | 8.41 | 12.00 | 21.20 | 9.0 | 109 | 0 | 100% |
| 5 | fastify | 111,037 | 8.53 | 15.00 | 19.27 | 9.1 | 111 | 0 | 99% |
| 6 | polka | 109,427 | 8.65 | 14.00 | 18.89 | 9.2 | 103 | 0 | 98% |
| 7 | hono | 108,611 | 8.69 | 13.00 | 17.19 | 9.3 | 111 | 0 | 97% |
| 8 | h3 | 106,496 | 8.82 | 13.00 | 18.08 | 9.4 | 108 | 0 | 95% |
| 9 | 0http | 95,781 | 9.94 | 21.00 | 16.53 | 14.5 | 142 | 0 | 86% |
| 10 | koa | 79,234 | 12.16 | 24.00 | 13.68 | 12.7 | 129 | 0 | 71% |
| 11 | restify | 76,534 | 12.56 | 24.00 | 13.36 | 13.2 | 125 | 0 | 69% |
| 12 | tinyhttp | 55,560 | 17.50 | 33.00 | 9.06 | 29.3 | 191 | 0 | 50% |
| 13 | hapi | 53,475 | 18.23 | 39.00 | 11.63 | 19.1 | 118 | 0 | 48% |
| 14 | express | 21,187 | 46.68 | 86.00 | 3.66 | 56.9 | 187 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 195,325 | 4.57 | 7.00 | 97.23 | 5.0 | 67 | 0 | 310% |
| 2 | uws | 187,587 | 4.85 | 8.00 | 86.23 | 5.7 | 67 | 0 | 298% |
| 3 | hyper-express | 107,566 | 8.83 | 12.00 | 47.70 | 9.9 | 100 | 0 | 171% |
| 4 | node-http | 62,952 | 15.39 | 36.00 | 31.88 | 16.3 | 114 | 0 | 100% |
| 5 | fastify | 60,346 | 16.06 | 37.00 | 29.52 | 17.0 | 115 | 0 | 96% |
| 6 | h3 | 60,088 | 16.11 | 36.00 | 29.17 | 17.0 | 103 | 0 | 95% |
| 7 | hono | 56,308 | 17.29 | 40.00 | 26.69 | 18.2 | 112 | 0 | 89% |
| 8 | polka | 53,735 | 18.11 | 41.00 | 26.24 | 19.4 | 111 | 0 | 85% |
| 9 | 0http | 49,203 | 19.83 | 41.00 | 24.02 | 29.3 | 167 | 0 | 78% |
| 10 | koa | 40,690 | 24.06 | 52.00 | 19.87 | 25.4 | 119 | 0 | 65% |
| 11 | restify | 40,167 | 24.38 | 53.00 | 19.69 | 25.7 | 113 | 0 | 64% |
| 12 | tinyhttp | 35,298 | 27.84 | 60.00 | 19.69 | 43.5 | 196 | 0 | 56% |
| 13 | hapi | 27,167 | 36.29 | 73.00 | 13.91 | 37.6 | 149 | 0 | 43% |
| 14 | express | 14,312 | 69.33 | 88.00 | 6.99 | 84.2 | 188 | 0 | 23% |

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
