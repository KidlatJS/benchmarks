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
Run on 12/25/2026, 00:17:01 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 139,370 | 134,638 | 145,239 | 139,682 | 271% |
| 2 | uws | 20.71.0 | 137,594 | 143,754 | 126,269 | 135,677 | 263% |
| 3 | hyper-express | 7.0.2 | 146,751 | 140,618 | 74,328 | 115,325 | 224% |
| 4 | node-http | 22.24.0 | 65,040 | 65,888 | 31,911 | 51,520 | 100% |
| 5 | fastify | 5.12.7 | 65,863 | 63,366 | 30,221 | 50,150 | 97% |
| 6 | polka | 0.5.2 | 66,375 | 62,484 | 26,446 | 47,868 | 93% |
| 7 | hono | 4.13.13 | 63,307 | 61,490 | 27,866 | 47,692 | 93% |
| 8 | h3 | 2.0.2 | 61,047 | 57,258 | 28,868 | 46,556 | 90% |
| 9 | 0http | 5.2.0 | 54,726 | 53,990 | 30,235 | 44,703 | 87% |
| 10 | restify | 12.0.0 | 49,209 | 47,955 | 21,738 | 37,157 | 72% |
| 11 | koa | 3.2.1 | 48,182 | 47,311 | 19,156 | 35,214 | 68% |
| 12 | tinyhttp | 3.0.11 | 34,170 | 33,932 | 19,764 | 28,404 | 55% |
| 13 | hapi | 21.4.10 | 37,166 | 36,122 | 13,547 | 26,297 | 51% |
| 14 | express | 5.3.0 | 15,985 | 15,576 | 8,538 | 12,858 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 146,751 | 6.26 | 11.00 | 19.59 | 7.0 | 71 | 0 | 226% |
| 2 | **kidlat** | 139,370 | 6.69 | 10.00 | 26.19 | 6.9 | 63 | 0 | 214% |
| 3 | uws | 137,594 | 6.87 | 11.00 | 20.60 | 6.8 | 57 | 0 | 212% |
| 4 | polka | 66,375 | 14.57 | 26.00 | 11.84 | 15.2 | 97 | 0 | 102% |
| 5 | fastify | 65,863 | 14.69 | 27.00 | 11.81 | 15.3 | 108 | 0 | 101% |
| 6 | node-http | 65,040 | 14.88 | 29.00 | 12.78 | 15.5 | 102 | 0 | 100% |
| 7 | hono | 63,307 | 15.31 | 30.00 | 10.38 | 15.9 | 104 | 0 | 97% |
| 8 | h3 | 61,047 | 15.87 | 31.00 | 10.71 | 16.5 | 104 | 0 | 94% |
| 9 | 0http | 54,726 | 17.79 | 38.00 | 9.76 | 24.0 | 156 | 0 | 84% |
| 10 | restify | 49,209 | 19.82 | 39.00 | 8.87 | 20.5 | 113 | 0 | 76% |
| 11 | koa | 48,182 | 20.26 | 40.00 | 8.59 | 20.9 | 118 | 0 | 74% |
| 12 | hapi | 37,166 | 26.40 | 55.00 | 8.29 | 27.4 | 118 | 0 | 57% |
| 13 | tinyhttp | 34,170 | 28.76 | 60.00 | 5.77 | 42.6 | 183 | 0 | 53% |
| 14 | express | 15,985 | 62.02 | 87.00 | 2.85 | 74.8 | 165 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 143,754 | 6.44 | 11.00 | 20.70 | 6.6 | 59 | 0 | 218% |
| 2 | hyper-express | 140,618 | 6.57 | 11.00 | 17.97 | 7.3 | 79 | 0 | 213% |
| 3 | **kidlat** | 134,638 | 7.10 | 10.00 | 24.53 | 7.1 | 63 | 0 | 204% |
| 4 | node-http | 65,888 | 14.66 | 28.00 | 12.51 | 15.2 | 107 | 0 | 100% |
| 5 | fastify | 63,366 | 15.28 | 33.00 | 11.00 | 15.9 | 113 | 0 | 96% |
| 6 | polka | 62,484 | 15.50 | 31.00 | 10.79 | 16.1 | 104 | 0 | 95% |
| 7 | hono | 61,490 | 15.77 | 34.00 | 9.73 | 16.4 | 109 | 0 | 93% |
| 8 | h3 | 57,258 | 16.96 | 32.00 | 9.72 | 17.5 | 110 | 0 | 87% |
| 9 | 0http | 53,990 | 18.02 | 41.00 | 9.32 | 24.3 | 156 | 0 | 82% |
| 10 | restify | 47,955 | 20.35 | 43.00 | 8.37 | 21.0 | 124 | 0 | 73% |
| 11 | koa | 47,311 | 20.63 | 44.00 | 8.17 | 21.3 | 127 | 0 | 72% |
| 12 | hapi | 36,122 | 27.18 | 56.00 | 7.85 | 28.2 | 137 | 0 | 55% |
| 13 | tinyhttp | 33,932 | 28.97 | 58.00 | 5.53 | 43.0 | 183 | 0 | 51% |
| 14 | express | 15,576 | 63.68 | 90.00 | 2.69 | 76.3 | 172 | 0 | 24% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 145,239 | 6.39 | 11.00 | 72.30 | 6.7 | 68 | 0 | 455% |
| 2 | uws | 126,269 | 7.34 | 13.00 | 58.04 | 8.2 | 67 | 0 | 396% |
| 3 | hyper-express | 74,328 | 12.99 | 22.00 | 32.96 | 14.1 | 101 | 0 | 233% |
| 4 | node-http | 31,911 | 30.83 | 63.00 | 16.16 | 31.9 | 109 | 0 | 100% |
| 5 | 0http | 30,235 | 32.57 | 71.00 | 14.76 | 44.1 | 168 | 0 | 95% |
| 6 | fastify | 30,221 | 32.57 | 68.00 | 14.79 | 33.7 | 105 | 0 | 95% |
| 7 | h3 | 28,868 | 34.13 | 68.00 | 14.01 | 35.3 | 113 | 0 | 90% |
| 8 | hono | 27,866 | 35.37 | 72.00 | 13.21 | 36.6 | 117 | 0 | 87% |
| 9 | polka | 26,446 | 37.31 | 75.00 | 12.91 | 38.7 | 98 | 0 | 83% |
| 10 | restify | 21,738 | 45.49 | 80.00 | 10.65 | 46.9 | 112 | 0 | 68% |
| 11 | tinyhttp | 19,764 | 50.08 | 81.00 | 11.03 | 68.7 | 187 | 0 | 62% |
| 12 | koa | 19,156 | 51.66 | 87.00 | 9.35 | 53.3 | 113 | 0 | 60% |
| 13 | hapi | 13,547 | 73.24 | 110.00 | 6.94 | 74.8 | 138 | 0 | 42% |
| 14 | express | 8,538 | 116.50 | 153.00 | 4.17 | 135.3 | 173 | 0 | 27% |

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
