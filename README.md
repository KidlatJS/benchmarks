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
Run on 12/06/2026, 14:59:15 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1018-aws (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 187,478 | 189,744 | 185,526 | 187,575 | 202% |
| 2 | hyper-express | 7.0.2 | 235,520 | 223,181 | 108,048 | 178,416 | 192% |
| 3 | **kidlat** | 2.6.0 | 168,973 | 163,584 | 193,741 | 174,955 | 188% |
| 4 | node-http | 22.23.5 | 113,053 | 113,037 | 63,027 | 93,041 | 100% |
| 5 | h3 | 2.0.2 | 111,638 | 106,752 | 60,970 | 89,902 | 97% |
| 6 | polka | 0.5.2 | 117,570 | 111,032 | 54,904 | 89,492 | 96% |
| 7 | fastify | 5.12.7 | 112,050 | 110,302 | 57,346 | 89,159 | 96% |
| 8 | hono | 4.13.13 | 112,101 | 107,843 | 57,410 | 88,538 | 95% |
| 9 | 0http | 5.2.0 | 95,736 | 96,090 | 50,985 | 77,696 | 84% |
| 10 | restify | 12.0.0 | 81,608 | 81,053 | 42,364 | 65,438 | 70% |
| 11 | koa | 3.2.1 | 80,397 | 78,120 | 39,089 | 62,616 | 67% |
| 12 | hapi | 21.4.10 | 72,524 | 70,696 | 32,306 | 54,919 | 59% |
| 13 | tinyhttp | 3.0.11 | 54,074 | 54,402 | 35,274 | 46,992 | 51% |
| 14 | express | 5.3.0 | 21,492 | 21,036 | 14,881 | 18,878 | 20% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 235,520 | 3.79 | 6.00 | 31.45 | 4.5 | 80 | 0 | 208% |
| 2 | uws | 187,478 | 4.99 | 7.00 | 28.07 | 4.8 | 58 | 0 | 166% |
| 3 | **kidlat** | 168,973 | 5.30 | 8.00 | 31.74 | 5.4 | 63 | 0 | 149% |
| 4 | polka | 117,570 | 7.97 | 11.00 | 20.97 | 8.6 | 101 | 0 | 104% |
| 5 | node-http | 113,053 | 8.32 | 12.00 | 22.21 | 8.9 | 105 | 0 | 100% |
| 6 | hono | 112,101 | 8.45 | 12.00 | 18.39 | 9.0 | 103 | 0 | 99% |
| 7 | fastify | 112,050 | 8.44 | 13.00 | 20.09 | 9.0 | 108 | 0 | 99% |
| 8 | h3 | 111,638 | 8.48 | 13.00 | 19.59 | 9.0 | 104 | 0 | 99% |
| 9 | 0http | 95,736 | 9.96 | 21.00 | 17.07 | 14.7 | 158 | 0 | 85% |
| 10 | restify | 81,608 | 11.72 | 23.00 | 14.71 | 12.4 | 117 | 0 | 72% |
| 11 | koa | 80,397 | 11.95 | 22.00 | 14.34 | 12.6 | 115 | 0 | 71% |
| 12 | hapi | 72,524 | 13.27 | 24.00 | 16.18 | 14.1 | 139 | 0 | 64% |
| 13 | tinyhttp | 54,074 | 18.00 | 35.00 | 9.13 | 31.1 | 190 | 0 | 48% |
| 14 | express | 21,492 | 46.02 | 87.00 | 3.83 | 55.6 | 183 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 223,181 | 4.07 | 6.00 | 28.52 | 4.7 | 80 | 0 | 197% |
| 2 | uws | 189,744 | 5.01 | 7.00 | 27.32 | 4.7 | 59 | 0 | 168% |
| 3 | **kidlat** | 163,584 | 5.52 | 8.00 | 29.80 | 5.6 | 64 | 0 | 145% |
| 4 | node-http | 113,037 | 8.32 | 12.00 | 21.45 | 8.9 | 111 | 0 | 100% |
| 5 | polka | 111,032 | 8.54 | 13.00 | 19.16 | 9.1 | 107 | 0 | 98% |
| 6 | fastify | 110,302 | 8.59 | 13.00 | 19.14 | 9.1 | 113 | 0 | 98% |
| 7 | hono | 107,843 | 8.74 | 13.00 | 17.07 | 9.3 | 109 | 0 | 95% |
| 8 | h3 | 106,752 | 8.82 | 13.00 | 18.12 | 9.4 | 110 | 0 | 94% |
| 9 | 0http | 96,090 | 9.92 | 21.00 | 16.59 | 14.6 | 158 | 0 | 85% |
| 10 | restify | 81,053 | 11.79 | 23.00 | 14.15 | 12.4 | 128 | 0 | 72% |
| 11 | koa | 78,120 | 12.37 | 23.00 | 13.48 | 12.9 | 124 | 0 | 69% |
| 12 | hapi | 70,696 | 13.57 | 25.00 | 15.37 | 14.4 | 139 | 0 | 63% |
| 13 | tinyhttp | 54,402 | 17.88 | 33.00 | 8.87 | 30.8 | 190 | 0 | 48% |
| 14 | express | 21,036 | 47.01 | 86.00 | 3.63 | 56.8 | 188 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 193,741 | 4.57 | 7.00 | 96.45 | 5.0 | 67 | 0 | 307% |
| 2 | uws | 185,526 | 5.01 | 8.00 | 85.28 | 5.7 | 68 | 0 | 294% |
| 3 | hyper-express | 108,048 | 8.77 | 12.00 | 47.91 | 9.8 | 100 | 0 | 171% |
| 4 | node-http | 63,027 | 15.38 | 36.00 | 31.92 | 16.3 | 105 | 0 | 100% |
| 5 | h3 | 60,970 | 15.90 | 36.00 | 29.60 | 16.8 | 117 | 0 | 97% |
| 6 | hono | 57,410 | 16.93 | 38.00 | 27.21 | 17.9 | 110 | 0 | 91% |
| 7 | fastify | 57,346 | 16.94 | 38.00 | 28.06 | 17.9 | 112 | 0 | 91% |
| 8 | polka | 54,904 | 17.73 | 41.00 | 26.81 | 18.9 | 101 | 0 | 87% |
| 9 | 0http | 50,985 | 19.12 | 40.00 | 24.89 | 28.0 | 168 | 0 | 81% |
| 10 | restify | 42,364 | 23.10 | 51.00 | 20.77 | 24.3 | 120 | 0 | 67% |
| 11 | koa | 39,089 | 25.08 | 54.00 | 19.09 | 26.5 | 124 | 0 | 62% |
| 12 | tinyhttp | 35,274 | 27.84 | 60.00 | 19.68 | 43.8 | 196 | 0 | 56% |
| 13 | hapi | 32,306 | 30.45 | 64.00 | 16.54 | 31.6 | 140 | 0 | 51% |
| 14 | express | 14,881 | 66.65 | 86.00 | 7.27 | 80.1 | 189 | 0 | 24% |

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
