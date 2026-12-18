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
Run on 12/18/2026, 15:57:44 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 102,555 | 103,406 | 109,850 | 105,221 | 321% |
| 2 | uws | 20.71.0 | 102,920 | 100,048 | 89,282 | 97,235 | 296% |
| 3 | hyper-express | 7.0.2 | 105,253 | 101,971 | 46,795 | 79,488 | 242% |
| 4 | 0http | 5.2.0 | 44,206 | 44,023 | 19,540 | 33,627 | 102% |
| 5 | node-http | 22.24.0 | 44,257 | 44,120 | 18,106 | 32,821 | 100% |
| 6 | fastify | 5.12.7 | 43,614 | 42,809 | 17,320 | 31,859 | 97% |
| 7 | h3 | 2.0.2 | 41,996 | 40,138 | 17,569 | 30,939 | 94% |
| 8 | hono | 4.13.13 | 42,208 | 41,772 | 16,539 | 30,780 | 94% |
| 9 | polka | 0.5.2 | 45,126 | 42,285 | 15,052 | 30,624 | 93% |
| 10 | restify | 12.0.0 | 31,887 | 31,918 | 11,851 | 22,933 | 70% |
| 11 | koa | 3.2.1 | 31,328 | 30,383 | 10,831 | 21,764 | 66% |
| 12 | hapi | 21.4.10 | 30,874 | 30,091 | 9,357 | 20,562 | 63% |
| 13 | tinyhttp | 3.0.11 | 23,865 | 23,448 | 11,758 | 18,739 | 57% |
| 14 | express | 5.3.0 | 11,444 | 11,186 | 5,976 | 9,146 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 105,253 | 9.12 | 17.00 | 14.05 | 9.7 | 71 | 0 | 238% |
| 2 | uws | 102,920 | 9.21 | 13.00 | 15.41 | 8.8 | 57 | 0 | 233% |
| 3 | **kidlat** | 102,555 | 9.29 | 17.00 | 19.27 | 9.5 | 63 | 0 | 232% |
| 4 | polka | 45,126 | 21.65 | 43.00 | 8.05 | 22.3 | 97 | 0 | 102% |
| 5 | node-http | 44,257 | 22.10 | 41.00 | 8.69 | 22.7 | 104 | 0 | 100% |
| 6 | 0http | 44,206 | 22.12 | 53.00 | 7.88 | 28.5 | 146 | 0 | 100% |
| 7 | fastify | 43,614 | 22.42 | 42.00 | 7.82 | 23.1 | 107 | 0 | 99% |
| 8 | hono | 42,208 | 23.20 | 43.00 | 6.92 | 23.8 | 107 | 0 | 95% |
| 9 | h3 | 41,996 | 23.30 | 51.00 | 7.37 | 23.9 | 107 | 0 | 95% |
| 10 | restify | 31,887 | 30.86 | 61.00 | 5.75 | 31.6 | 113 | 0 | 72% |
| 11 | koa | 31,328 | 31.42 | 58.00 | 5.59 | 32.1 | 117 | 0 | 71% |
| 12 | hapi | 30,874 | 31.88 | 66.00 | 6.89 | 32.8 | 120 | 0 | 70% |
| 13 | tinyhttp | 23,865 | 41.38 | 85.00 | 4.03 | 56.5 | 172 | 0 | 54% |
| 14 | express | 11,444 | 86.81 | 118.00 | 2.04 | 98.9 | 156 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 103,406 | 9.22 | 13.00 | 18.84 | 9.3 | 64 | 0 | 234% |
| 2 | hyper-express | 101,971 | 9.28 | 15.00 | 13.03 | 10.0 | 78 | 0 | 231% |
| 3 | uws | 100,048 | 9.42 | 14.00 | 14.41 | 9.0 | 57 | 0 | 227% |
| 4 | node-http | 44,120 | 22.15 | 35.00 | 8.37 | 22.7 | 110 | 0 | 100% |
| 5 | 0http | 44,023 | 22.21 | 52.00 | 7.60 | 28.7 | 146 | 0 | 100% |
| 6 | fastify | 42,809 | 22.86 | 39.00 | 7.43 | 23.4 | 112 | 0 | 97% |
| 7 | polka | 42,285 | 23.12 | 43.00 | 7.30 | 23.7 | 103 | 0 | 96% |
| 8 | hono | 41,772 | 23.47 | 40.00 | 6.61 | 24.0 | 112 | 0 | 95% |
| 9 | h3 | 40,138 | 24.39 | 46.00 | 6.81 | 25.0 | 111 | 0 | 91% |
| 10 | restify | 31,918 | 30.82 | 61.00 | 5.57 | 31.5 | 124 | 0 | 72% |
| 11 | koa | 30,383 | 32.40 | 65.00 | 5.24 | 33.1 | 127 | 0 | 69% |
| 12 | hapi | 30,091 | 32.73 | 59.00 | 6.54 | 33.5 | 139 | 0 | 68% |
| 13 | tinyhttp | 23,448 | 42.13 | 82.00 | 3.82 | 57.1 | 174 | 0 | 53% |
| 14 | express | 11,186 | 88.82 | 122.00 | 1.93 | 101.0 | 160 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 109,850 | 8.51 | 14.00 | 54.68 | 9.0 | 68 | 0 | 607% |
| 2 | uws | 89,282 | 10.57 | 18.00 | 41.04 | 11.4 | 67 | 0 | 493% |
| 3 | hyper-express | 46,795 | 20.84 | 34.00 | 20.75 | 21.8 | 97 | 0 | 258% |
| 4 | 0http | 19,540 | 50.66 | 105.00 | 9.54 | 62.7 | 166 | 0 | 108% |
| 5 | node-http | 18,106 | 54.70 | 79.00 | 9.17 | 55.8 | 108 | 0 | 100% |
| 6 | h3 | 17,569 | 56.39 | 80.00 | 8.53 | 57.6 | 109 | 0 | 97% |
| 7 | fastify | 17,320 | 57.21 | 82.00 | 8.47 | 58.3 | 103 | 0 | 96% |
| 8 | hono | 16,539 | 59.89 | 86.00 | 7.84 | 61.2 | 105 | 0 | 91% |
| 9 | polka | 15,052 | 65.90 | 102.00 | 7.35 | 67.4 | 102 | 0 | 83% |
| 10 | restify | 11,851 | 83.78 | 123.00 | 5.81 | 85.4 | 111 | 0 | 65% |
| 11 | tinyhttp | 11,758 | 84.48 | 118.00 | 6.56 | 103.7 | 177 | 0 | 65% |
| 12 | koa | 10,831 | 91.73 | 128.00 | 5.29 | 93.7 | 118 | 0 | 60% |
| 13 | hapi | 9,357 | 106.25 | 143.00 | 4.79 | 107.7 | 139 | 0 | 52% |
| 14 | express | 5,976 | 166.45 | 209.00 | 2.92 | 183.9 | 164 | 0 | 33% |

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
