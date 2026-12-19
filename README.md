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
Run on 12/19/2026, 07:29:48 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 206,672 | 208,067 | 188,733 | 200,961 | 210% |
| 2 | **kidlat** | 2.6.0 | 172,557 | 172,586 | 217,046 | 186,279 | 195% |
| 3 | hyper-express | 7.0.2 | 238,624 | 233,312 | 109,598 | 182,734 | 191% |
| 4 | node-http | 22.24.0 | 115,782 | 116,222 | 65,024 | 95,646 | 100% |
| 5 | fastify | 5.12.7 | 117,896 | 116,894 | 61,804 | 94,792 | 99% |
| 6 | polka | 0.5.2 | 118,022 | 111,578 | 56,976 | 90,868 | 95% |
| 7 | h3 | 2.0.2 | 113,374 | 107,877 | 60,358 | 90,377 | 94% |
| 8 | hono | 4.13.13 | 115,365 | 109,456 | 57,115 | 89,678 | 94% |
| 9 | 0http | 5.2.0 | 98,742 | 96,506 | 52,103 | 79,185 | 83% |
| 10 | restify | 12.0.0 | 82,288 | 83,278 | 42,904 | 66,495 | 70% |
| 11 | koa | 3.2.1 | 81,483 | 80,275 | 39,694 | 63,796 | 67% |
| 12 | hapi | 21.4.10 | 72,890 | 71,907 | 33,736 | 56,128 | 59% |
| 13 | tinyhttp | 3.0.11 | 58,502 | 57,023 | 35,465 | 49,091 | 51% |
| 14 | express | 5.3.0 | 22,045 | 21,903 | 15,040 | 19,365 | 20% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 238,624 | 3.68 | 6.00 | 31.86 | 4.4 | 78 | 0 | 206% |
| 2 | uws | 206,672 | 4.20 | 7.00 | 30.95 | 4.4 | 57 | 0 | 179% |
| 3 | **kidlat** | 172,557 | 5.24 | 8.00 | 32.42 | 5.4 | 63 | 0 | 149% |
| 4 | polka | 118,022 | 7.97 | 13.00 | 21.05 | 8.5 | 99 | 0 | 102% |
| 5 | fastify | 117,896 | 7.98 | 13.00 | 21.14 | 8.5 | 103 | 0 | 102% |
| 6 | node-http | 115,782 | 8.16 | 12.00 | 22.74 | 8.7 | 105 | 0 | 100% |
| 7 | hono | 115,365 | 8.11 | 12.00 | 18.93 | 8.7 | 101 | 0 | 100% |
| 8 | h3 | 113,374 | 8.31 | 13.00 | 19.89 | 8.9 | 103 | 0 | 98% |
| 9 | 0http | 98,742 | 9.64 | 20.00 | 17.61 | 14.2 | 141 | 0 | 85% |
| 10 | restify | 82,288 | 11.62 | 22.00 | 14.83 | 12.3 | 114 | 0 | 71% |
| 11 | koa | 81,483 | 11.81 | 23.00 | 14.53 | 12.4 | 116 | 0 | 70% |
| 12 | hapi | 72,890 | 13.24 | 24.00 | 16.27 | 14.0 | 123 | 0 | 63% |
| 13 | tinyhttp | 58,502 | 16.60 | 31.00 | 9.88 | 27.5 | 176 | 0 | 51% |
| 14 | express | 22,045 | 44.85 | 86.00 | 3.93 | 53.3 | 189 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 233,312 | 3.99 | 6.00 | 29.81 | 4.5 | 78 | 0 | 201% |
| 2 | uws | 208,067 | 4.16 | 6.00 | 29.96 | 4.4 | 59 | 0 | 179% |
| 3 | **kidlat** | 172,586 | 5.25 | 7.00 | 31.44 | 5.3 | 64 | 0 | 148% |
| 4 | fastify | 116,894 | 8.02 | 13.00 | 20.29 | 8.6 | 109 | 0 | 101% |
| 5 | node-http | 116,222 | 8.12 | 12.00 | 22.06 | 8.6 | 110 | 0 | 100% |
| 6 | polka | 111,578 | 8.49 | 13.00 | 19.26 | 9.0 | 104 | 0 | 96% |
| 7 | hono | 109,456 | 8.63 | 13.00 | 17.33 | 9.2 | 106 | 0 | 94% |
| 8 | h3 | 107,877 | 8.76 | 14.00 | 18.31 | 9.3 | 108 | 0 | 93% |
| 9 | 0http | 96,506 | 9.87 | 21.00 | 16.66 | 14.3 | 141 | 0 | 83% |
| 10 | restify | 83,278 | 11.51 | 20.00 | 14.53 | 12.1 | 125 | 0 | 72% |
| 11 | koa | 80,275 | 12.07 | 23.00 | 13.86 | 12.5 | 125 | 0 | 69% |
| 12 | hapi | 71,907 | 13.39 | 24.00 | 15.64 | 14.1 | 136 | 0 | 62% |
| 13 | tinyhttp | 57,023 | 17.04 | 31.00 | 9.30 | 28.1 | 176 | 0 | 49% |
| 14 | express | 21,903 | 45.14 | 86.00 | 3.78 | 53.4 | 190 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 217,046 | 4.10 | 7.00 | 108.05 | 4.5 | 68 | 0 | 334% |
| 2 | uws | 188,733 | 4.78 | 8.00 | 86.75 | 5.6 | 67 | 0 | 290% |
| 3 | hyper-express | 109,598 | 8.69 | 11.00 | 48.60 | 9.6 | 99 | 0 | 169% |
| 4 | node-http | 65,024 | 14.85 | 34.00 | 32.93 | 15.7 | 110 | 0 | 100% |
| 5 | fastify | 61,804 | 15.70 | 37.00 | 30.24 | 16.6 | 111 | 0 | 95% |
| 6 | h3 | 60,358 | 16.09 | 38.00 | 29.30 | 16.9 | 113 | 0 | 93% |
| 7 | hono | 57,115 | 17.03 | 39.00 | 27.07 | 18.0 | 115 | 0 | 88% |
| 8 | polka | 56,976 | 17.06 | 39.00 | 27.82 | 18.2 | 111 | 0 | 88% |
| 9 | 0http | 52,103 | 18.69 | 39.00 | 25.44 | 27.3 | 168 | 0 | 80% |
| 10 | restify | 42,904 | 22.85 | 51.00 | 21.03 | 23.8 | 120 | 0 | 66% |
| 11 | koa | 39,694 | 24.68 | 54.00 | 19.38 | 26.0 | 113 | 0 | 61% |
| 12 | tinyhttp | 35,465 | 27.70 | 60.00 | 19.79 | 43.1 | 189 | 0 | 55% |
| 13 | hapi | 33,736 | 29.12 | 63.00 | 17.28 | 30.3 | 136 | 0 | 52% |
| 14 | express | 15,040 | 65.95 | 86.00 | 7.34 | 78.0 | 191 | 0 | 23% |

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
