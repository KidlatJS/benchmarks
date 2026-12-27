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
Run on 12/27/2026, 08:30:10 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6973P-C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 160,346 | 170,458 | 202,534 | 176,898 | 224% |
| 2 | uws | 20.71.0 | 170,867 | 173,014 | 169,104 | 170,988 | 217% |
| 3 | hyper-express | 7.0.2 | 230,102 | 202,554 | 94,254 | 163,778 | 208% |
| 4 | 0http | 5.2.0 | 107,706 | 110,219 | 61,522 | 90,055 | 114% |
| 5 | node-http | 22.24.0 | 100,898 | 97,286 | 49,994 | 78,877 | 100% |
| 6 | fastify | 5.12.7 | 96,654 | 95,843 | 46,527 | 75,538 | 96% |
| 7 | polka | 0.5.2 | 97,590 | 94,000 | 42,182 | 72,871 | 92% |
| 8 | h3 | 2.0.2 | 92,214 | 90,437 | 46,186 | 72,758 | 92% |
| 9 | hono | 4.13.13 | 94,320 | 92,240 | 42,684 | 71,878 | 91% |
| 10 | restify | 12.0.0 | 74,076 | 70,892 | 32,287 | 55,348 | 70% |
| 11 | koa | 3.2.1 | 69,697 | 68,718 | 30,821 | 52,850 | 67% |
| 12 | tinyhttp | 3.0.11 | 48,755 | 47,802 | 27,691 | 40,111 | 51% |
| 13 | hapi | 21.4.10 | 50,521 | 48,089 | 21,188 | 37,200 | 47% |
| 14 | express | 5.3.0 | 20,100 | 20,170 | 12,251 | 17,062 | 22% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 230,102 | 3.86 | 6.00 | 30.72 | 4.5 | 79 | 0 | 228% |
| 2 | uws | 170,867 | 5.37 | 8.00 | 25.58 | 4.7 | 57 | 0 | 169% |
| 3 | **kidlat** | 160,346 | 5.79 | 8.00 | 30.12 | 5.0 | 63 | 0 | 159% |
| 4 | 0http | 107,706 | 8.78 | 14.00 | 19.21 | 9.6 | 104 | 0 | 107% |
| 5 | node-http | 100,898 | 9.41 | 15.00 | 19.82 | 10.0 | 105 | 0 | 100% |
| 6 | polka | 97,590 | 9.74 | 17.00 | 17.40 | 10.3 | 100 | 0 | 97% |
| 7 | fastify | 96,654 | 9.85 | 17.00 | 17.33 | 10.4 | 103 | 0 | 96% |
| 8 | hono | 94,320 | 10.10 | 18.00 | 15.47 | 10.7 | 107 | 0 | 93% |
| 9 | h3 | 92,214 | 10.33 | 18.00 | 16.18 | 10.9 | 107 | 0 | 91% |
| 10 | restify | 74,076 | 13.00 | 25.00 | 13.35 | 13.6 | 113 | 0 | 73% |
| 11 | koa | 69,697 | 13.84 | 27.00 | 12.43 | 14.5 | 115 | 0 | 69% |
| 12 | hapi | 50,521 | 19.30 | 39.00 | 11.27 | 20.2 | 115 | 0 | 50% |
| 13 | tinyhttp | 48,755 | 20.01 | 39.00 | 8.23 | 32.9 | 185 | 0 | 48% |
| 14 | express | 20,100 | 49.24 | 86.00 | 3.58 | 59.3 | 188 | 0 | 20% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 202,554 | 4.45 | 7.00 | 25.88 | 5.1 | 79 | 0 | 208% |
| 2 | uws | 173,014 | 5.30 | 7.00 | 24.91 | 4.7 | 59 | 0 | 178% |
| 3 | **kidlat** | 170,458 | 5.37 | 8.00 | 31.05 | 4.7 | 64 | 0 | 175% |
| 4 | 0http | 110,219 | 8.58 | 14.00 | 19.03 | 9.4 | 107 | 0 | 113% |
| 5 | node-http | 97,286 | 9.78 | 16.00 | 18.46 | 10.3 | 109 | 0 | 100% |
| 6 | fastify | 95,843 | 9.94 | 17.00 | 16.63 | 10.5 | 108 | 0 | 99% |
| 7 | polka | 94,000 | 10.13 | 18.00 | 16.23 | 10.7 | 106 | 0 | 97% |
| 8 | hono | 92,240 | 10.33 | 18.00 | 14.60 | 10.9 | 112 | 0 | 95% |
| 9 | h3 | 90,437 | 10.54 | 19.00 | 15.35 | 11.1 | 112 | 0 | 93% |
| 10 | restify | 70,892 | 13.61 | 27.00 | 12.37 | 14.2 | 124 | 0 | 73% |
| 11 | koa | 68,718 | 14.05 | 27.00 | 11.86 | 14.7 | 124 | 0 | 71% |
| 12 | hapi | 48,089 | 20.30 | 42.00 | 10.46 | 21.1 | 144 | 0 | 49% |
| 13 | tinyhttp | 47,802 | 20.42 | 38.00 | 7.80 | 33.4 | 185 | 0 | 49% |
| 14 | express | 20,170 | 49.06 | 77.00 | 3.48 | 59.1 | 188 | 0 | 21% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 202,534 | 4.41 | 7.00 | 100.83 | 4.7 | 68 | 0 | 405% |
| 2 | uws | 169,104 | 5.45 | 8.00 | 77.74 | 6.2 | 67 | 0 | 338% |
| 3 | hyper-express | 94,254 | 10.11 | 15.00 | 41.79 | 11.2 | 100 | 0 | 189% |
| 4 | 0http | 61,522 | 15.76 | 35.00 | 30.04 | 17.2 | 107 | 0 | 123% |
| 5 | node-http | 49,994 | 19.50 | 44.00 | 25.32 | 20.5 | 115 | 0 | 100% |
| 6 | fastify | 46,527 | 20.99 | 48.00 | 22.76 | 21.9 | 111 | 0 | 93% |
| 7 | h3 | 46,186 | 21.15 | 48.00 | 22.42 | 22.1 | 112 | 0 | 92% |
| 8 | hono | 42,684 | 22.92 | 55.00 | 20.23 | 23.9 | 105 | 0 | 85% |
| 9 | polka | 42,182 | 23.20 | 53.00 | 20.60 | 24.5 | 105 | 0 | 84% |
| 10 | restify | 32,287 | 30.47 | 69.00 | 15.83 | 31.7 | 113 | 0 | 65% |
| 11 | koa | 30,821 | 31.93 | 67.00 | 15.05 | 33.3 | 121 | 0 | 62% |
| 12 | tinyhttp | 27,691 | 35.61 | 75.00 | 15.45 | 53.9 | 190 | 0 | 55% |
| 13 | hapi | 21,188 | 46.67 | 77.00 | 10.85 | 48.1 | 145 | 0 | 42% |
| 14 | express | 12,251 | 81.05 | 107.00 | 5.98 | 96.1 | 189 | 0 | 25% |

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
