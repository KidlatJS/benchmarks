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
Run on 12/19/2026, 23:46:08 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 162,570 | 166,906 | 130,670 | 152,486 | 285% |
| 2 | **kidlat** | 2.6.0 | 143,583 | 142,215 | 154,643 | 146,710 | 275% |
| 3 | hyper-express | 7.0.2 | 151,718 | 139,123 | 74,032 | 116,043 | 217% |
| 4 | 0http | 5.2.0 | 74,626 | 72,245 | 38,222 | 59,066 | 111% |
| 5 | node-http | 22.24.0 | 68,313 | 68,387 | 32,666 | 53,439 | 100% |
| 6 | fastify | 5.12.7 | 67,758 | 67,234 | 31,313 | 52,250 | 98% |
| 7 | hono | 4.13.13 | 67,322 | 65,629 | 28,993 | 50,410 | 94% |
| 8 | h3 | 2.0.2 | 65,929 | 61,940 | 29,962 | 49,645 | 93% |
| 9 | polka | 0.5.2 | 69,249 | 66,206 | 26,577 | 49,576 | 93% |
| 10 | restify | 12.0.0 | 49,303 | 50,090 | 22,751 | 38,301 | 72% |
| 11 | koa | 3.2.1 | 49,477 | 49,059 | 19,515 | 36,182 | 68% |
| 12 | hapi | 21.4.10 | 47,091 | 45,483 | 15,354 | 32,038 | 60% |
| 13 | tinyhttp | 3.0.11 | 34,593 | 36,100 | 20,317 | 29,384 | 55% |
| 14 | express | 5.3.0 | 16,032 | 15,729 | 9,116 | 13,198 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 162,570 | 5.50 | 10.00 | 24.34 | 6.0 | 57 | 0 | 238% |
| 2 | hyper-express | 151,718 | 6.13 | 10.00 | 20.26 | 6.7 | 78 | 0 | 222% |
| 3 | **kidlat** | 143,583 | 6.34 | 10.00 | 26.98 | 6.7 | 63 | 0 | 210% |
| 4 | 0http | 74,626 | 12.90 | 23.00 | 13.31 | 13.7 | 105 | 0 | 109% |
| 5 | polka | 69,249 | 13.96 | 27.00 | 12.35 | 14.5 | 98 | 0 | 101% |
| 6 | node-http | 68,313 | 14.12 | 28.00 | 13.42 | 14.7 | 103 | 0 | 100% |
| 7 | fastify | 67,758 | 14.25 | 27.00 | 12.15 | 14.8 | 106 | 0 | 99% |
| 8 | hono | 67,322 | 14.33 | 27.00 | 11.04 | 15.0 | 106 | 0 | 99% |
| 9 | h3 | 65,929 | 14.66 | 29.00 | 11.57 | 15.3 | 104 | 0 | 97% |
| 10 | koa | 49,477 | 19.72 | 42.00 | 8.82 | 20.4 | 115 | 0 | 72% |
| 11 | restify | 49,303 | 19.77 | 42.00 | 8.89 | 20.5 | 113 | 0 | 72% |
| 12 | hapi | 47,091 | 20.76 | 44.00 | 10.51 | 21.5 | 124 | 0 | 69% |
| 13 | tinyhttp | 34,593 | 28.41 | 58.00 | 5.84 | 41.6 | 179 | 0 | 51% |
| 14 | express | 16,032 | 61.83 | 86.00 | 2.86 | 74.2 | 165 | 0 | 23% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 166,906 | 5.35 | 8.00 | 24.04 | 5.9 | 59 | 0 | 244% |
| 2 | **kidlat** | 142,215 | 6.39 | 10.00 | 25.91 | 6.7 | 63 | 0 | 208% |
| 3 | hyper-express | 139,123 | 6.60 | 12.00 | 17.78 | 7.3 | 78 | 0 | 203% |
| 4 | 0http | 72,245 | 13.35 | 25.00 | 12.47 | 14.1 | 109 | 0 | 106% |
| 5 | node-http | 68,387 | 14.10 | 26.00 | 12.98 | 14.7 | 108 | 0 | 100% |
| 6 | fastify | 67,234 | 14.35 | 28.00 | 11.67 | 14.9 | 111 | 0 | 98% |
| 7 | polka | 66,206 | 14.58 | 29.00 | 11.43 | 15.2 | 103 | 0 | 97% |
| 8 | hono | 65,629 | 14.71 | 30.00 | 10.39 | 15.3 | 111 | 0 | 96% |
| 9 | h3 | 61,940 | 15.65 | 31.00 | 10.51 | 16.2 | 109 | 0 | 91% |
| 10 | restify | 50,090 | 19.48 | 43.00 | 8.74 | 20.1 | 123 | 0 | 73% |
| 11 | koa | 49,059 | 19.90 | 40.00 | 8.47 | 20.5 | 124 | 0 | 72% |
| 12 | hapi | 45,483 | 21.47 | 44.00 | 9.89 | 22.3 | 137 | 0 | 67% |
| 13 | tinyhttp | 36,100 | 27.21 | 56.00 | 5.89 | 39.8 | 179 | 0 | 53% |
| 14 | express | 15,729 | 63.03 | 88.00 | 2.71 | 74.6 | 165 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 154,643 | 6.14 | 10.00 | 76.99 | 6.4 | 68 | 0 | 473% |
| 2 | uws | 130,670 | 7.16 | 12.00 | 60.06 | 7.9 | 67 | 0 | 400% |
| 3 | hyper-express | 74,032 | 13.06 | 21.00 | 32.83 | 14.0 | 100 | 0 | 227% |
| 4 | 0http | 38,222 | 25.65 | 56.00 | 18.66 | 27.1 | 107 | 0 | 117% |
| 5 | node-http | 32,666 | 30.10 | 62.00 | 16.54 | 31.0 | 109 | 0 | 100% |
| 6 | fastify | 31,313 | 31.43 | 66.00 | 15.32 | 32.5 | 114 | 0 | 96% |
| 7 | h3 | 29,962 | 32.86 | 66.00 | 14.54 | 34.0 | 118 | 0 | 92% |
| 8 | hono | 28,993 | 33.98 | 69.00 | 13.74 | 35.0 | 109 | 0 | 89% |
| 9 | polka | 26,577 | 37.11 | 76.00 | 12.98 | 38.4 | 106 | 0 | 81% |
| 10 | restify | 22,751 | 43.44 | 78.00 | 11.15 | 44.6 | 123 | 0 | 70% |
| 11 | tinyhttp | 20,317 | 48.71 | 81.00 | 11.33 | 65.1 | 183 | 0 | 62% |
| 12 | koa | 19,515 | 50.72 | 84.00 | 9.53 | 52.1 | 122 | 0 | 60% |
| 13 | hapi | 15,354 | 64.57 | 99.00 | 7.86 | 65.8 | 138 | 0 | 47% |
| 14 | express | 9,116 | 109.07 | 149.00 | 4.45 | 124.4 | 166 | 0 | 28% |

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
