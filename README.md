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
Run on 12/26/2026, 17:39:09 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 102,515 | 101,637 | 106,906 | 103,660 | 325% |
| 2 | uws | 20.71.0 | 99,851 | 101,242 | 88,968 | 96,527 | 302% |
| 3 | hyper-express | 7.0.2 | 94,702 | 93,933 | 43,616 | 72,936 | 229% |
| 4 | 0http | 5.2.0 | 42,390 | 41,638 | 19,235 | 32,380 | 101% |
| 5 | node-http | 22.24.0 | 42,502 | 42,325 | 18,066 | 31,912 | 100% |
| 6 | fastify | 5.12.7 | 42,477 | 42,135 | 17,094 | 31,276 | 98% |
| 7 | polka | 0.5.2 | 44,000 | 41,034 | 15,013 | 30,039 | 94% |
| 8 | hono | 4.13.13 | 42,051 | 40,629 | 15,693 | 29,930 | 94% |
| 9 | h3 | 2.0.2 | 41,111 | 38,506 | 16,648 | 29,759 | 93% |
| 10 | restify | 12.0.0 | 31,592 | 31,131 | 12,216 | 22,903 | 72% |
| 11 | koa | 3.2.1 | 29,880 | 29,625 | 10,784 | 21,213 | 66% |
| 12 | hapi | 21.4.10 | 30,100 | 29,418 | 8,973 | 19,955 | 63% |
| 13 | tinyhttp | 3.0.11 | 22,892 | 22,248 | 11,552 | 18,053 | 57% |
| 14 | express | 5.3.0 | 10,730 | 10,469 | 5,852 | 8,695 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 102,515 | 9.28 | 14.00 | 19.26 | 9.5 | 63 | 0 | 241% |
| 2 | uws | 99,851 | 9.48 | 14.00 | 14.95 | 9.1 | 57 | 0 | 235% |
| 3 | hyper-express | 94,702 | 10.04 | 20.00 | 12.64 | 10.7 | 70 | 0 | 223% |
| 4 | polka | 44,000 | 22.23 | 40.00 | 7.85 | 22.8 | 101 | 0 | 104% |
| 5 | node-http | 42,502 | 23.03 | 37.00 | 8.35 | 23.7 | 105 | 0 | 100% |
| 6 | fastify | 42,477 | 23.03 | 45.00 | 7.62 | 23.7 | 106 | 0 | 100% |
| 7 | 0http | 42,390 | 23.09 | 51.00 | 7.56 | 30.1 | 146 | 0 | 100% |
| 8 | hono | 42,051 | 23.28 | 42.00 | 6.90 | 23.9 | 108 | 0 | 99% |
| 9 | h3 | 41,111 | 23.82 | 43.00 | 7.21 | 24.5 | 106 | 0 | 97% |
| 10 | restify | 31,592 | 31.15 | 62.00 | 5.69 | 31.9 | 114 | 0 | 74% |
| 11 | hapi | 30,100 | 32.71 | 63.00 | 6.72 | 33.7 | 124 | 0 | 71% |
| 12 | koa | 29,880 | 32.95 | 62.00 | 5.33 | 33.7 | 113 | 0 | 70% |
| 13 | tinyhttp | 22,892 | 43.17 | 85.00 | 3.86 | 58.9 | 171 | 0 | 54% |
| 14 | express | 10,730 | 92.61 | 135.00 | 1.91 | 106.1 | 161 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 101,637 | 9.32 | 12.00 | 18.51 | 9.5 | 64 | 0 | 240% |
| 2 | uws | 101,242 | 9.35 | 15.00 | 14.58 | 9.1 | 58 | 0 | 239% |
| 3 | hyper-express | 93,933 | 10.16 | 20.00 | 12.00 | 10.8 | 78 | 0 | 222% |
| 4 | node-http | 42,325 | 23.13 | 39.00 | 8.03 | 23.7 | 110 | 0 | 100% |
| 5 | fastify | 42,135 | 23.23 | 39.00 | 7.31 | 23.8 | 111 | 0 | 100% |
| 6 | 0http | 41,638 | 23.52 | 55.00 | 7.19 | 30.5 | 146 | 0 | 98% |
| 7 | polka | 41,034 | 23.88 | 44.00 | 7.08 | 24.4 | 107 | 0 | 97% |
| 8 | hono | 40,629 | 24.11 | 41.00 | 6.43 | 24.7 | 112 | 0 | 96% |
| 9 | h3 | 38,506 | 25.47 | 45.00 | 6.54 | 26.1 | 111 | 0 | 91% |
| 10 | restify | 31,131 | 31.61 | 61.00 | 5.43 | 32.3 | 125 | 0 | 74% |
| 11 | koa | 29,625 | 33.25 | 61.00 | 5.11 | 33.9 | 122 | 0 | 70% |
| 12 | hapi | 29,418 | 33.48 | 63.00 | 6.40 | 34.3 | 129 | 0 | 70% |
| 13 | tinyhttp | 22,248 | 44.43 | 87.00 | 3.63 | 60.5 | 173 | 0 | 53% |
| 14 | express | 10,469 | 94.92 | 139.00 | 1.81 | 108.4 | 161 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 106,906 | 8.84 | 16.00 | 53.22 | 9.2 | 64 | 0 | 592% |
| 2 | uws | 88,968 | 10.66 | 20.00 | 40.90 | 11.5 | 67 | 0 | 492% |
| 3 | hyper-express | 43,616 | 22.42 | 36.00 | 19.34 | 23.4 | 97 | 0 | 241% |
| 4 | 0http | 19,235 | 51.48 | 107.00 | 9.39 | 63.8 | 161 | 0 | 106% |
| 5 | node-http | 18,066 | 54.82 | 76.00 | 9.15 | 56.2 | 108 | 0 | 100% |
| 6 | fastify | 17,094 | 57.98 | 83.00 | 8.36 | 59.4 | 110 | 0 | 95% |
| 7 | h3 | 16,648 | 59.52 | 84.00 | 8.08 | 60.9 | 108 | 0 | 92% |
| 8 | hono | 15,693 | 63.19 | 100.00 | 7.44 | 64.7 | 104 | 0 | 87% |
| 9 | polka | 15,013 | 66.07 | 100.00 | 7.33 | 67.7 | 102 | 0 | 83% |
| 10 | restify | 12,216 | 81.30 | 118.00 | 5.99 | 83.0 | 111 | 0 | 68% |
| 11 | tinyhttp | 11,552 | 85.99 | 118.00 | 6.44 | 106.5 | 176 | 0 | 64% |
| 12 | koa | 10,784 | 92.14 | 128.00 | 5.27 | 94.1 | 112 | 0 | 60% |
| 13 | hapi | 8,973 | 110.77 | 148.00 | 4.59 | 112.5 | 138 | 0 | 50% |
| 14 | express | 5,852 | 170.09 | 212.00 | 2.86 | 189.2 | 162 | 0 | 32% |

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
