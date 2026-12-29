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
Run on 12/30/2026, 06:38:49 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 104,502 | 99,389 | 110,666 | 104,751 | 316% |
| 2 | uws | 20.71.0 | 102,400 | 107,242 | 89,598 | 99,461 | 300% |
| 3 | hyper-express | 7.0.2 | 105,832 | 99,582 | 45,973 | 78,542 | 237% |
| 4 | 0http | 5.2.0 | 44,750 | 44,064 | 19,627 | 33,825 | 102% |
| 5 | node-http | 22.24.0 | 44,581 | 44,188 | 18,419 | 33,106 | 100% |
| 6 | fastify | 5.12.7 | 44,439 | 43,232 | 17,554 | 32,309 | 98% |
| 7 | hono | 4.13.13 | 42,284 | 41,322 | 16,502 | 30,664 | 93% |
| 8 | h3 | 2.0.2 | 42,622 | 38,775 | 17,136 | 30,481 | 92% |
| 9 | polka | 0.5.2 | 43,752 | 41,408 | 15,514 | 30,404 | 92% |
| 10 | restify | 12.0.0 | 32,390 | 31,163 | 12,319 | 23,167 | 70% |
| 11 | koa | 3.2.1 | 30,929 | 30,589 | 10,889 | 21,759 | 66% |
| 12 | hapi | 21.4.10 | 30,799 | 30,028 | 9,146 | 20,375 | 62% |
| 13 | tinyhttp | 3.0.11 | 23,797 | 23,450 | 12,093 | 18,897 | 57% |
| 14 | express | 5.3.0 | 11,289 | 10,852 | 5,997 | 9,023 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 105,832 | 8.98 | 17.00 | 14.13 | 9.6 | 70 | 0 | 237% |
| 2 | **kidlat** | 104,502 | 9.15 | 13.00 | 19.63 | 9.3 | 63 | 0 | 234% |
| 3 | uws | 102,400 | 9.21 | 13.00 | 15.33 | 8.8 | 57 | 0 | 230% |
| 4 | 0http | 44,750 | 21.85 | 51.00 | 7.98 | 28.3 | 145 | 0 | 100% |
| 5 | node-http | 44,581 | 21.93 | 39.00 | 8.76 | 22.5 | 105 | 0 | 100% |
| 6 | fastify | 44,439 | 22.02 | 39.00 | 7.97 | 22.6 | 106 | 0 | 100% |
| 7 | polka | 43,752 | 22.38 | 47.00 | 7.80 | 23.0 | 97 | 0 | 98% |
| 8 | h3 | 42,622 | 22.94 | 42.00 | 7.48 | 23.6 | 108 | 0 | 96% |
| 9 | hono | 42,284 | 23.13 | 46.00 | 6.94 | 23.8 | 104 | 0 | 95% |
| 10 | restify | 32,390 | 30.38 | 64.00 | 5.84 | 31.1 | 112 | 0 | 73% |
| 11 | koa | 30,929 | 31.83 | 64.00 | 5.52 | 32.5 | 118 | 0 | 69% |
| 12 | hapi | 30,799 | 31.96 | 63.00 | 6.87 | 32.9 | 118 | 0 | 69% |
| 13 | tinyhttp | 23,797 | 41.50 | 86.00 | 4.02 | 56.2 | 173 | 0 | 53% |
| 14 | express | 11,289 | 87.98 | 121.00 | 2.01 | 100.1 | 150 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 107,242 | 8.97 | 16.00 | 15.44 | 8.7 | 57 | 0 | 243% |
| 2 | hyper-express | 99,582 | 9.51 | 20.00 | 12.73 | 10.2 | 78 | 0 | 225% |
| 3 | **kidlat** | 99,389 | 9.55 | 16.00 | 18.10 | 9.6 | 63 | 0 | 225% |
| 4 | node-http | 44,188 | 22.12 | 37.00 | 8.39 | 22.7 | 109 | 0 | 100% |
| 5 | 0http | 44,064 | 22.18 | 52.00 | 7.61 | 28.6 | 145 | 0 | 100% |
| 6 | fastify | 43,232 | 22.62 | 44.00 | 7.50 | 23.2 | 111 | 0 | 98% |
| 7 | polka | 41,408 | 23.68 | 50.00 | 7.15 | 24.2 | 103 | 0 | 94% |
| 8 | hono | 41,322 | 23.70 | 43.00 | 6.54 | 24.3 | 109 | 0 | 94% |
| 9 | h3 | 38,775 | 25.27 | 57.00 | 6.58 | 25.9 | 113 | 0 | 88% |
| 10 | restify | 31,163 | 31.58 | 66.00 | 5.44 | 32.2 | 124 | 0 | 71% |
| 11 | koa | 30,589 | 32.18 | 63.00 | 5.28 | 32.8 | 126 | 0 | 69% |
| 12 | hapi | 30,028 | 32.80 | 63.00 | 6.53 | 33.6 | 119 | 0 | 68% |
| 13 | tinyhttp | 23,450 | 42.14 | 82.00 | 3.82 | 57.0 | 173 | 0 | 53% |
| 14 | express | 10,852 | 91.56 | 136.00 | 1.87 | 103.4 | 152 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 110,666 | 8.48 | 14.00 | 55.09 | 8.9 | 68 | 0 | 601% |
| 2 | uws | 89,598 | 10.61 | 20.00 | 41.18 | 11.4 | 67 | 0 | 486% |
| 3 | hyper-express | 45,973 | 21.22 | 35.00 | 20.39 | 22.1 | 100 | 0 | 250% |
| 4 | 0http | 19,627 | 50.42 | 107.00 | 9.58 | 61.7 | 161 | 0 | 107% |
| 5 | node-http | 18,419 | 53.76 | 81.00 | 9.33 | 54.9 | 105 | 0 | 100% |
| 6 | fastify | 17,554 | 56.42 | 82.00 | 8.59 | 57.6 | 109 | 0 | 95% |
| 7 | h3 | 17,136 | 57.82 | 84.00 | 8.32 | 59.1 | 104 | 0 | 93% |
| 8 | hono | 16,502 | 60.05 | 92.00 | 7.82 | 61.3 | 111 | 0 | 90% |
| 9 | polka | 15,514 | 63.92 | 94.00 | 7.58 | 65.4 | 101 | 0 | 84% |
| 10 | restify | 12,319 | 80.60 | 118.00 | 6.04 | 82.2 | 112 | 0 | 67% |
| 11 | tinyhttp | 12,093 | 82.10 | 119.00 | 6.75 | 100.5 | 176 | 0 | 66% |
| 12 | koa | 10,889 | 91.24 | 130.00 | 5.32 | 93.1 | 115 | 0 | 59% |
| 13 | hapi | 9,146 | 108.67 | 146.00 | 4.68 | 110.3 | 120 | 0 | 50% |
| 14 | express | 5,997 | 165.97 | 211.00 | 2.93 | 182.8 | 153 | 0 | 33% |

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
