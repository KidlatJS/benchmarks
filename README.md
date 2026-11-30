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
Run on 11/30/2026, 07:54:50 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 148,973 | 151,863 | 126,763 | 142,075 | 229% |
| 2 | **kidlat** | 2.6.0 | 127,943 | 129,710 | 150,122 | 135,564 | 218% |
| 3 | hyper-express | 7.0.2 | 160,899 | 155,235 | 75,440 | 123,514 | 199% |
| 4 | node-http | 22.23.5 | 78,016 | 77,498 | 39,509 | 62,047 | 100% |
| 5 | fastify | 5.12.7 | 78,515 | 77,528 | 38,699 | 61,760 | 100% |
| 6 | hono | 4.13.13 | 75,253 | 75,090 | 35,661 | 58,627 | 94% |
| 7 | h3 | 2.0.2 | 76,382 | 72,104 | 35,969 | 58,294 | 94% |
| 8 | polka | 0.5.2 | 76,554 | 74,797 | 33,759 | 57,820 | 93% |
| 9 | 0http | 5.2.0 | 68,258 | 68,878 | 36,319 | 55,479 | 89% |
| 10 | restify | 12.0.0 | 54,904 | 52,344 | 26,290 | 42,275 | 68% |
| 11 | koa | 3.2.1 | 55,308 | 53,774 | 24,960 | 42,028 | 68% |
| 12 | hapi | 21.4.10 | 48,874 | 47,013 | 21,344 | 36,603 | 59% |
| 13 | tinyhttp | 3.0.11 | 37,882 | 37,771 | 23,074 | 32,080 | 52% |
| 14 | express | 5.3.0 | 15,850 | 16,058 | 10,390 | 13,829 | 22% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 160,899 | 5.74 | 9.00 | 21.48 | 6.5 | 70 | 0 | 206% |
| 2 | uws | 148,973 | 6.22 | 10.00 | 22.30 | 5.8 | 58 | 0 | 191% |
| 3 | **kidlat** | 127,943 | 7.30 | 11.00 | 24.03 | 6.3 | 64 | 0 | 164% |
| 4 | fastify | 78,515 | 12.25 | 21.00 | 14.08 | 12.8 | 104 | 0 | 101% |
| 5 | node-http | 78,016 | 12.32 | 20.00 | 15.33 | 12.9 | 102 | 0 | 100% |
| 6 | polka | 76,554 | 12.57 | 22.00 | 13.65 | 13.2 | 101 | 0 | 98% |
| 7 | h3 | 76,382 | 12.60 | 22.00 | 13.40 | 13.2 | 105 | 0 | 98% |
| 8 | hono | 75,253 | 12.79 | 24.00 | 12.34 | 13.4 | 107 | 0 | 96% |
| 9 | 0http | 68,258 | 14.16 | 29.00 | 12.17 | 20.7 | 144 | 0 | 87% |
| 10 | koa | 55,308 | 17.58 | 35.00 | 9.86 | 18.3 | 118 | 0 | 71% |
| 11 | restify | 54,904 | 17.71 | 34.00 | 9.90 | 18.4 | 114 | 0 | 70% |
| 12 | hapi | 48,874 | 19.96 | 38.00 | 10.91 | 20.9 | 119 | 0 | 63% |
| 13 | tinyhttp | 37,882 | 25.91 | 49.00 | 6.39 | 42.5 | 177 | 0 | 49% |
| 14 | express | 15,850 | 62.55 | 86.00 | 2.83 | 74.4 | 171 | 0 | 20% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 155,235 | 5.97 | 9.00 | 19.84 | 6.7 | 79 | 0 | 200% |
| 2 | uws | 151,863 | 6.18 | 10.00 | 21.87 | 5.7 | 59 | 0 | 196% |
| 3 | **kidlat** | 129,710 | 7.26 | 11.00 | 23.63 | 6.3 | 64 | 0 | 167% |
| 4 | fastify | 77,528 | 12.41 | 22.00 | 13.46 | 13.0 | 109 | 0 | 100% |
| 5 | node-http | 77,498 | 12.40 | 21.00 | 14.71 | 13.0 | 107 | 0 | 100% |
| 6 | hono | 75,090 | 12.82 | 22.00 | 11.89 | 13.4 | 112 | 0 | 97% |
| 7 | polka | 74,797 | 12.87 | 22.00 | 12.91 | 13.4 | 107 | 0 | 97% |
| 8 | h3 | 72,104 | 13.36 | 25.00 | 12.24 | 13.9 | 110 | 0 | 93% |
| 9 | 0http | 68,878 | 14.02 | 30.00 | 11.89 | 20.3 | 144 | 0 | 89% |
| 10 | koa | 53,774 | 18.10 | 36.00 | 9.28 | 18.8 | 127 | 0 | 69% |
| 11 | restify | 52,344 | 18.61 | 36.00 | 9.13 | 19.3 | 125 | 0 | 68% |
| 12 | hapi | 47,013 | 20.77 | 39.00 | 10.22 | 21.7 | 139 | 0 | 61% |
| 13 | tinyhttp | 37,771 | 25.98 | 48.00 | 6.16 | 42.4 | 179 | 0 | 49% |
| 14 | express | 16,058 | 61.73 | 82.00 | 2.77 | 72.9 | 172 | 0 | 21% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 150,122 | 6.21 | 10.00 | 74.73 | 6.4 | 64 | 0 | 380% |
| 2 | uws | 126,763 | 7.43 | 12.00 | 58.27 | 8.3 | 67 | 0 | 321% |
| 3 | hyper-express | 75,440 | 12.76 | 19.00 | 33.46 | 14.0 | 101 | 0 | 191% |
| 4 | node-http | 39,509 | 24.81 | 54.00 | 20.01 | 26.0 | 115 | 0 | 100% |
| 5 | fastify | 38,699 | 25.33 | 55.00 | 18.93 | 26.4 | 107 | 0 | 98% |
| 6 | 0http | 36,319 | 27.03 | 58.00 | 17.73 | 39.0 | 169 | 0 | 92% |
| 7 | h3 | 35,969 | 27.30 | 60.00 | 17.46 | 28.5 | 118 | 0 | 91% |
| 8 | hono | 35,661 | 27.54 | 58.00 | 16.90 | 28.8 | 116 | 0 | 90% |
| 9 | polka | 33,759 | 29.11 | 63.00 | 16.48 | 30.8 | 110 | 0 | 85% |
| 10 | restify | 26,290 | 37.52 | 75.00 | 12.89 | 39.0 | 126 | 0 | 67% |
| 11 | koa | 24,960 | 39.56 | 77.00 | 12.19 | 41.3 | 116 | 0 | 63% |
| 12 | tinyhttp | 23,074 | 42.83 | 85.00 | 12.87 | 64.2 | 192 | 0 | 58% |
| 13 | hapi | 21,344 | 46.33 | 78.00 | 10.93 | 47.9 | 140 | 0 | 54% |
| 14 | express | 10,390 | 95.65 | 128.00 | 5.07 | 112.3 | 178 | 0 | 26% |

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
