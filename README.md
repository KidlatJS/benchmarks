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
Run on 12/09/2026, 04:11:59 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 152,723 | 155,338 | 130,618 | 145,790 | 278% |
| 2 | **kidlat** | 2.6.0 | 137,929 | 135,992 | 149,920 | 141,148 | 269% |
| 3 | hyper-express | 7.0.2 | 144,772 | 138,566 | 74,597 | 114,381 | 218% |
| 4 | 0http | 5.2.0 | 72,562 | 70,672 | 35,138 | 56,482 | 108% |
| 5 | node-http | 22.23.5 | 66,539 | 66,977 | 32,460 | 52,495 | 100% |
| 6 | fastify | 5.12.7 | 66,708 | 65,679 | 30,251 | 50,986 | 97% |
| 7 | h3 | 2.0.2 | 66,337 | 63,009 | 29,998 | 50,052 | 95% |
| 8 | hono | 4.13.13 | 65,661 | 64,276 | 28,424 | 49,319 | 94% |
| 9 | polka | 0.5.2 | 68,902 | 64,497 | 26,608 | 49,082 | 93% |
| 10 | restify | 12.0.0 | 50,209 | 50,645 | 21,956 | 38,220 | 73% |
| 11 | koa | 3.2.1 | 48,788 | 48,068 | 18,859 | 35,364 | 67% |
| 12 | tinyhttp | 3.0.11 | 36,078 | 36,150 | 19,927 | 29,621 | 56% |
| 13 | hapi | 21.4.10 | 38,787 | 37,264 | 13,802 | 27,121 | 52% |
| 14 | express | 5.3.0 | 15,840 | 15,905 | 8,952 | 13,114 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 152,723 | 6.17 | 10.00 | 22.87 | 6.2 | 58 | 0 | 230% |
| 2 | hyper-express | 144,772 | 6.27 | 11.00 | 19.33 | 7.0 | 70 | 0 | 218% |
| 3 | **kidlat** | 137,929 | 6.79 | 10.00 | 25.92 | 7.0 | 63 | 0 | 207% |
| 4 | 0http | 72,562 | 13.28 | 23.00 | 12.94 | 14.1 | 104 | 0 | 109% |
| 5 | polka | 68,902 | 14.05 | 25.00 | 12.29 | 14.6 | 101 | 0 | 104% |
| 6 | fastify | 66,708 | 14.49 | 30.00 | 11.96 | 15.1 | 108 | 0 | 100% |
| 7 | node-http | 66,539 | 14.51 | 27.00 | 13.07 | 15.1 | 102 | 0 | 100% |
| 8 | h3 | 66,337 | 14.56 | 27.00 | 11.64 | 15.2 | 105 | 0 | 100% |
| 9 | hono | 65,661 | 14.72 | 29.00 | 10.77 | 15.3 | 108 | 0 | 99% |
| 10 | restify | 50,209 | 19.43 | 41.00 | 9.05 | 20.1 | 114 | 0 | 75% |
| 11 | koa | 48,788 | 20.01 | 41.00 | 8.70 | 20.6 | 118 | 0 | 73% |
| 12 | hapi | 38,787 | 25.28 | 51.00 | 8.65 | 26.2 | 117 | 0 | 58% |
| 13 | tinyhttp | 36,078 | 27.21 | 56.00 | 6.09 | 39.9 | 181 | 0 | 54% |
| 14 | express | 15,840 | 62.58 | 83.00 | 2.82 | 73.1 | 175 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 155,338 | 6.09 | 10.00 | 22.37 | 6.2 | 59 | 0 | 232% |
| 2 | hyper-express | 138,566 | 6.67 | 12.00 | 17.71 | 7.4 | 78 | 0 | 207% |
| 3 | **kidlat** | 135,992 | 7.03 | 10.00 | 24.77 | 7.0 | 64 | 0 | 203% |
| 4 | 0http | 70,672 | 13.66 | 26.00 | 12.20 | 14.4 | 108 | 0 | 106% |
| 5 | node-http | 66,977 | 14.42 | 28.00 | 12.71 | 15.0 | 108 | 0 | 100% |
| 6 | fastify | 65,679 | 14.72 | 29.00 | 11.40 | 15.3 | 113 | 0 | 98% |
| 7 | polka | 64,497 | 14.99 | 30.00 | 11.13 | 15.6 | 107 | 0 | 96% |
| 8 | hono | 64,276 | 15.06 | 27.00 | 10.18 | 15.6 | 113 | 0 | 96% |
| 9 | h3 | 63,009 | 15.38 | 30.00 | 10.70 | 15.9 | 110 | 0 | 94% |
| 10 | restify | 50,645 | 19.25 | 38.00 | 8.84 | 19.9 | 125 | 0 | 76% |
| 11 | koa | 48,068 | 20.30 | 41.00 | 8.30 | 20.9 | 127 | 0 | 72% |
| 12 | hapi | 37,264 | 26.34 | 55.00 | 8.10 | 27.2 | 128 | 0 | 56% |
| 13 | tinyhttp | 36,150 | 27.16 | 56.00 | 5.90 | 40.0 | 181 | 0 | 54% |
| 14 | express | 15,905 | 62.31 | 84.00 | 2.75 | 72.8 | 175 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 149,920 | 6.18 | 10.00 | 74.64 | 6.5 | 68 | 0 | 462% |
| 2 | uws | 130,618 | 7.26 | 13.00 | 60.04 | 7.9 | 67 | 0 | 402% |
| 3 | hyper-express | 74,597 | 12.93 | 21.00 | 33.08 | 13.9 | 101 | 0 | 230% |
| 4 | 0http | 35,138 | 27.96 | 65.00 | 17.16 | 30.6 | 170 | 0 | 108% |
| 5 | node-http | 32,460 | 30.30 | 63.00 | 16.44 | 31.4 | 105 | 0 | 100% |
| 6 | fastify | 30,251 | 32.55 | 68.00 | 14.80 | 33.5 | 111 | 0 | 93% |
| 7 | h3 | 29,998 | 32.83 | 70.00 | 14.56 | 33.8 | 115 | 0 | 92% |
| 8 | hono | 28,424 | 34.68 | 70.00 | 13.47 | 35.8 | 115 | 0 | 88% |
| 9 | polka | 26,608 | 37.08 | 74.00 | 12.99 | 38.4 | 111 | 0 | 82% |
| 10 | restify | 21,956 | 45.04 | 80.00 | 10.76 | 46.3 | 121 | 0 | 68% |
| 11 | tinyhttp | 19,927 | 49.67 | 80.00 | 11.12 | 67.0 | 186 | 0 | 61% |
| 12 | koa | 18,859 | 52.50 | 87.00 | 9.21 | 53.8 | 139 | 0 | 58% |
| 13 | hapi | 13,802 | 71.91 | 108.00 | 7.07 | 73.3 | 129 | 0 | 43% |
| 14 | express | 8,952 | 111.09 | 147.00 | 4.37 | 127.5 | 175 | 0 | 28% |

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
