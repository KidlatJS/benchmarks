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
Run on 12/28/2026, 07:38:14 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 106,744 | 105,797 | 110,627 | 107,703 | 331% |
| 2 | uws | 20.71.0 | 103,749 | 112,579 | 90,308 | 101,794 | 313% |
| 3 | hyper-express | 7.0.2 | 111,672 | 103,437 | 47,743 | 82,006 | 252% |
| 4 | 0http | 5.2.0 | 45,224 | 44,183 | 19,884 | 34,123 | 105% |
| 5 | node-http | 22.24.0 | 43,588 | 43,384 | 18,169 | 32,509 | 100% |
| 6 | fastify | 5.12.7 | 43,786 | 42,260 | 16,999 | 31,567 | 97% |
| 7 | hono | 4.13.13 | 43,232 | 42,618 | 16,716 | 31,346 | 96% |
| 8 | h3 | 2.0.2 | 43,643 | 40,619 | 16,704 | 30,938 | 95% |
| 9 | polka | 0.5.2 | 45,237 | 42,071 | 15,410 | 30,838 | 95% |
| 10 | restify | 12.0.0 | 32,350 | 31,965 | 12,049 | 23,183 | 71% |
| 11 | koa | 3.2.1 | 30,977 | 30,407 | 10,544 | 21,495 | 66% |
| 12 | hapi | 21.4.10 | 30,994 | 30,278 | 8,990 | 20,358 | 63% |
| 13 | tinyhttp | 3.0.11 | 23,359 | 22,979 | 12,029 | 18,621 | 57% |
| 14 | express | 5.3.0 | 11,290 | 11,056 | 6,006 | 9,084 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 111,672 | 8.32 | 15.00 | 14.91 | 9.1 | 70 | 0 | 256% |
| 2 | **kidlat** | 106,744 | 9.07 | 14.00 | 20.05 | 9.1 | 63 | 0 | 245% |
| 3 | uws | 103,749 | 9.26 | 15.00 | 15.53 | 8.7 | 57 | 0 | 238% |
| 4 | polka | 45,237 | 21.59 | 46.00 | 8.07 | 22.2 | 97 | 0 | 104% |
| 5 | 0http | 45,224 | 21.63 | 52.00 | 8.06 | 28.0 | 144 | 0 | 104% |
| 6 | fastify | 43,786 | 22.33 | 40.00 | 7.85 | 23.0 | 107 | 0 | 100% |
| 7 | h3 | 43,643 | 22.41 | 40.00 | 7.66 | 23.0 | 108 | 0 | 100% |
| 8 | node-http | 43,588 | 22.43 | 45.00 | 8.56 | 23.1 | 105 | 0 | 100% |
| 9 | hono | 43,232 | 22.61 | 45.00 | 7.09 | 23.3 | 104 | 0 | 99% |
| 10 | restify | 32,350 | 30.41 | 64.00 | 5.83 | 31.1 | 112 | 0 | 74% |
| 11 | hapi | 30,994 | 31.75 | 61.00 | 6.92 | 32.7 | 121 | 0 | 71% |
| 12 | koa | 30,977 | 31.78 | 61.00 | 5.52 | 32.5 | 116 | 0 | 71% |
| 13 | tinyhttp | 23,359 | 42.29 | 89.00 | 3.94 | 58.7 | 174 | 0 | 54% |
| 14 | express | 11,290 | 88.00 | 125.00 | 2.01 | 100.5 | 146 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 112,579 | 8.34 | 11.00 | 16.21 | 8.3 | 57 | 0 | 259% |
| 2 | **kidlat** | 105,797 | 9.16 | 14.00 | 19.27 | 9.2 | 63 | 0 | 244% |
| 3 | hyper-express | 103,437 | 9.31 | 17.00 | 13.22 | 9.8 | 78 | 0 | 238% |
| 4 | 0http | 44,183 | 22.14 | 52.00 | 7.63 | 28.6 | 145 | 0 | 102% |
| 5 | node-http | 43,384 | 22.54 | 43.00 | 8.23 | 23.1 | 110 | 0 | 100% |
| 6 | hono | 42,618 | 22.95 | 37.00 | 6.75 | 23.6 | 108 | 0 | 98% |
| 7 | fastify | 42,260 | 23.15 | 49.00 | 7.33 | 23.8 | 112 | 0 | 97% |
| 8 | polka | 42,071 | 23.25 | 51.00 | 7.26 | 23.8 | 103 | 0 | 97% |
| 9 | h3 | 40,619 | 24.13 | 51.00 | 6.90 | 24.7 | 111 | 0 | 94% |
| 10 | restify | 31,965 | 30.77 | 60.00 | 5.58 | 31.4 | 123 | 0 | 74% |
| 11 | koa | 30,407 | 32.37 | 62.00 | 5.25 | 33.0 | 125 | 0 | 70% |
| 12 | hapi | 30,278 | 32.52 | 61.00 | 6.58 | 33.3 | 142 | 0 | 70% |
| 13 | tinyhttp | 22,979 | 43.01 | 84.00 | 3.75 | 59.2 | 174 | 0 | 53% |
| 14 | express | 11,056 | 89.86 | 128.00 | 1.91 | 102.0 | 146 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 110,627 | 8.53 | 15.00 | 55.07 | 8.9 | 64 | 0 | 609% |
| 2 | uws | 90,308 | 10.63 | 21.00 | 41.51 | 11.3 | 67 | 0 | 497% |
| 3 | hyper-express | 47,743 | 20.49 | 34.00 | 21.17 | 21.3 | 97 | 0 | 263% |
| 4 | 0http | 19,884 | 49.77 | 104.00 | 9.71 | 61.1 | 165 | 0 | 109% |
| 5 | node-http | 18,169 | 54.51 | 78.00 | 9.20 | 55.7 | 109 | 0 | 100% |
| 6 | fastify | 16,999 | 58.29 | 83.00 | 8.32 | 59.5 | 110 | 0 | 94% |
| 7 | hono | 16,716 | 59.27 | 86.00 | 7.92 | 60.6 | 110 | 0 | 92% |
| 8 | h3 | 16,704 | 59.33 | 90.00 | 8.11 | 60.6 | 109 | 0 | 92% |
| 9 | polka | 15,410 | 64.34 | 98.00 | 7.52 | 65.9 | 102 | 0 | 85% |
| 10 | restify | 12,049 | 82.44 | 125.00 | 5.91 | 84.1 | 112 | 0 | 66% |
| 11 | tinyhttp | 12,029 | 82.56 | 113.00 | 6.71 | 102.2 | 177 | 0 | 66% |
| 12 | koa | 10,544 | 94.25 | 131.00 | 5.15 | 96.2 | 114 | 0 | 58% |
| 13 | hapi | 8,990 | 110.56 | 149.00 | 4.60 | 112.4 | 144 | 0 | 49% |
| 14 | express | 6,006 | 165.71 | 200.00 | 2.93 | 182.9 | 147 | 0 | 33% |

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
