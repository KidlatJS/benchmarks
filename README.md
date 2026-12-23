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
Run on 12/24/2026, 04:31:14 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 101,525 | 97,985 | 108,978 | 102,728 | 320% |
| 2 | uws | 20.71.0 | 107,499 | 109,176 | 87,217 | 100,781 | 314% |
| 3 | hyper-express | 7.0.2 | 106,450 | 100,864 | 47,199 | 79,727 | 249% |
| 4 | 0http | 5.2.0 | 43,390 | 43,565 | 21,434 | 34,346 | 107% |
| 5 | node-http | 22.24.0 | 43,102 | 42,498 | 18,002 | 32,067 | 100% |
| 6 | fastify | 5.12.7 | 42,774 | 42,215 | 17,696 | 31,733 | 99% |
| 7 | polka | 0.5.2 | 44,131 | 41,635 | 15,778 | 30,720 | 96% |
| 8 | h3 | 2.0.2 | 41,432 | 38,534 | 16,796 | 29,932 | 93% |
| 9 | hono | 4.13.13 | 41,143 | 40,515 | 16,075 | 29,924 | 93% |
| 10 | restify | 12.0.0 | 32,010 | 31,565 | 12,193 | 23,096 | 72% |
| 11 | koa | 3.2.1 | 29,964 | 29,760 | 10,805 | 21,279 | 66% |
| 12 | hapi | 21.4.10 | 30,456 | 29,566 | 8,936 | 20,039 | 62% |
| 13 | tinyhttp | 3.0.11 | 23,546 | 23,367 | 11,995 | 18,757 | 58% |
| 14 | express | 5.3.0 | 10,866 | 10,780 | 5,904 | 8,843 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 107,499 | 8.98 | 13.00 | 16.09 | 8.6 | 57 | 0 | 249% |
| 2 | hyper-express | 106,450 | 8.93 | 16.00 | 14.21 | 9.6 | 71 | 0 | 247% |
| 3 | **kidlat** | 101,525 | 9.38 | 17.00 | 19.07 | 9.6 | 63 | 0 | 236% |
| 4 | polka | 44,131 | 22.16 | 39.00 | 7.87 | 22.8 | 100 | 0 | 102% |
| 5 | 0http | 43,390 | 22.54 | 53.00 | 7.74 | 28.8 | 145 | 0 | 101% |
| 6 | node-http | 43,102 | 22.68 | 42.00 | 8.47 | 23.3 | 105 | 0 | 100% |
| 7 | fastify | 42,774 | 22.86 | 47.00 | 7.67 | 23.5 | 106 | 0 | 99% |
| 8 | h3 | 41,432 | 23.64 | 45.00 | 7.27 | 24.3 | 108 | 0 | 96% |
| 9 | hono | 41,143 | 23.81 | 50.00 | 6.75 | 24.4 | 103 | 0 | 95% |
| 10 | restify | 32,010 | 30.73 | 63.00 | 5.77 | 31.4 | 112 | 0 | 74% |
| 11 | hapi | 30,456 | 32.33 | 65.00 | 6.80 | 33.2 | 123 | 0 | 71% |
| 12 | koa | 29,964 | 32.86 | 64.00 | 5.34 | 33.6 | 120 | 0 | 70% |
| 13 | tinyhttp | 23,546 | 41.95 | 85.00 | 3.97 | 56.6 | 175 | 0 | 55% |
| 14 | express | 10,866 | 91.42 | 137.00 | 1.94 | 103.2 | 147 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 109,176 | 8.66 | 15.00 | 15.72 | 8.6 | 57 | 0 | 257% |
| 2 | hyper-express | 100,864 | 9.41 | 19.00 | 12.89 | 10.1 | 78 | 0 | 237% |
| 3 | **kidlat** | 97,985 | 9.63 | 16.00 | 17.85 | 9.6 | 63 | 0 | 231% |
| 4 | 0http | 43,565 | 22.46 | 54.00 | 7.52 | 28.5 | 145 | 0 | 103% |
| 5 | node-http | 42,498 | 23.02 | 44.00 | 8.07 | 23.6 | 110 | 0 | 100% |
| 6 | fastify | 42,215 | 23.18 | 49.00 | 7.33 | 23.8 | 111 | 0 | 99% |
| 7 | polka | 41,635 | 23.52 | 41.00 | 7.19 | 24.1 | 105 | 0 | 98% |
| 8 | hono | 40,515 | 24.17 | 48.00 | 6.41 | 24.8 | 108 | 0 | 95% |
| 9 | h3 | 38,534 | 25.45 | 47.00 | 6.54 | 26.0 | 112 | 0 | 91% |
| 10 | restify | 31,565 | 31.18 | 62.00 | 5.51 | 31.8 | 123 | 0 | 74% |
| 11 | koa | 29,760 | 33.09 | 63.00 | 5.14 | 33.7 | 130 | 0 | 70% |
| 12 | hapi | 29,566 | 33.31 | 63.00 | 6.43 | 34.2 | 138 | 0 | 70% |
| 13 | tinyhttp | 23,367 | 42.28 | 83.00 | 3.81 | 56.8 | 174 | 0 | 55% |
| 14 | express | 10,780 | 92.17 | 126.00 | 1.86 | 103.5 | 160 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 108,978 | 8.60 | 15.00 | 54.25 | 9.0 | 68 | 0 | 605% |
| 2 | uws | 87,217 | 10.89 | 22.00 | 40.09 | 11.7 | 67 | 0 | 484% |
| 3 | hyper-express | 47,199 | 20.68 | 35.00 | 20.93 | 21.6 | 99 | 0 | 262% |
| 4 | 0http | 21,434 | 46.14 | 95.00 | 10.47 | 47.6 | 161 | 0 | 119% |
| 5 | node-http | 18,002 | 55.02 | 87.00 | 9.12 | 56.2 | 106 | 0 | 100% |
| 6 | fastify | 17,696 | 55.97 | 82.00 | 8.66 | 57.2 | 108 | 0 | 98% |
| 7 | h3 | 16,796 | 59.00 | 86.00 | 8.15 | 60.3 | 104 | 0 | 93% |
| 8 | hono | 16,075 | 61.66 | 97.00 | 7.62 | 63.0 | 111 | 0 | 89% |
| 9 | polka | 15,778 | 62.85 | 98.00 | 7.70 | 64.3 | 102 | 0 | 88% |
| 10 | restify | 12,193 | 81.44 | 118.00 | 5.98 | 83.1 | 111 | 0 | 68% |
| 11 | tinyhttp | 11,995 | 82.80 | 112.00 | 6.69 | 101.5 | 177 | 0 | 67% |
| 12 | koa | 10,805 | 91.94 | 131.00 | 5.28 | 93.9 | 114 | 0 | 60% |
| 13 | hapi | 8,936 | 111.23 | 148.00 | 4.58 | 113.0 | 164 | 0 | 50% |
| 14 | express | 5,904 | 168.55 | 214.00 | 2.88 | 185.1 | 160 | 0 | 33% |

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
