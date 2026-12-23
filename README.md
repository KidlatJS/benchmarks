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
Run on 12/23/2026, 22:47:45 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 100,898 | 99,197 | 106,507 | 102,153 | 319% |
| 2 | uws | 20.71.0 | 101,168 | 102,770 | 87,826 | 97,016 | 303% |
| 3 | hyper-express | 7.0.2 | 107,530 | 100,386 | 46,279 | 79,347 | 247% |
| 4 | 0http | 5.2.0 | 42,912 | 43,118 | 19,886 | 33,261 | 104% |
| 5 | node-http | 22.24.0 | 42,750 | 42,693 | 18,057 | 32,061 | 100% |
| 6 | fastify | 5.12.7 | 42,904 | 41,830 | 16,846 | 31,153 | 97% |
| 7 | polka | 0.5.2 | 43,764 | 43,787 | 15,150 | 30,735 | 96% |
| 8 | hono | 4.13.13 | 42,682 | 40,355 | 16,319 | 30,405 | 95% |
| 9 | h3 | 2.0.2 | 42,158 | 39,750 | 16,673 | 30,344 | 95% |
| 10 | restify | 12.0.0 | 31,431 | 31,299 | 11,951 | 22,739 | 71% |
| 11 | koa | 3.2.1 | 30,540 | 29,256 | 10,813 | 21,298 | 66% |
| 12 | hapi | 21.4.10 | 30,364 | 29,143 | 9,066 | 20,018 | 62% |
| 13 | tinyhttp | 3.0.11 | 23,821 | 23,024 | 12,025 | 18,753 | 58% |
| 14 | express | 5.3.0 | 11,385 | 10,964 | 6,009 | 9,086 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 107,530 | 8.88 | 15.00 | 14.36 | 9.5 | 71 | 0 | 252% |
| 2 | uws | 101,168 | 9.41 | 16.00 | 15.15 | 9.0 | 57 | 0 | 237% |
| 3 | **kidlat** | 100,898 | 9.40 | 13.00 | 18.96 | 9.6 | 63 | 0 | 236% |
| 4 | polka | 43,764 | 22.36 | 48.00 | 7.80 | 23.0 | 97 | 0 | 102% |
| 5 | 0http | 42,912 | 22.81 | 53.00 | 7.65 | 29.1 | 145 | 0 | 100% |
| 6 | fastify | 42,904 | 22.80 | 43.00 | 7.69 | 23.4 | 106 | 0 | 100% |
| 7 | node-http | 42,750 | 22.89 | 42.00 | 8.40 | 23.5 | 105 | 0 | 100% |
| 8 | hono | 42,682 | 22.92 | 38.00 | 7.00 | 23.6 | 104 | 0 | 100% |
| 9 | h3 | 42,158 | 23.22 | 42.00 | 7.40 | 23.9 | 106 | 0 | 99% |
| 10 | restify | 31,431 | 31.31 | 60.00 | 5.67 | 32.0 | 113 | 0 | 74% |
| 11 | koa | 30,540 | 32.24 | 59.00 | 5.45 | 33.0 | 117 | 0 | 71% |
| 12 | hapi | 30,364 | 32.43 | 61.00 | 6.78 | 33.4 | 121 | 0 | 71% |
| 13 | tinyhttp | 23,821 | 41.47 | 80.00 | 4.02 | 56.5 | 172 | 0 | 56% |
| 14 | express | 11,385 | 87.27 | 117.00 | 2.03 | 99.4 | 146 | 0 | 27% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 102,770 | 9.28 | 16.00 | 14.80 | 9.0 | 57 | 0 | 241% |
| 2 | hyper-express | 100,386 | 9.43 | 18.00 | 12.83 | 10.1 | 78 | 0 | 235% |
| 3 | **kidlat** | 99,197 | 9.51 | 14.00 | 18.07 | 9.7 | 64 | 0 | 232% |
| 4 | polka | 43,787 | 22.33 | 37.00 | 7.56 | 22.9 | 102 | 0 | 103% |
| 5 | 0http | 43,118 | 22.71 | 52.00 | 7.44 | 28.9 | 144 | 0 | 101% |
| 6 | node-http | 42,693 | 22.91 | 44.00 | 8.10 | 23.5 | 110 | 0 | 100% |
| 7 | fastify | 41,830 | 23.40 | 45.00 | 7.26 | 24.0 | 112 | 0 | 98% |
| 8 | hono | 40,355 | 24.27 | 49.00 | 6.39 | 24.9 | 109 | 0 | 95% |
| 9 | h3 | 39,750 | 24.65 | 45.00 | 6.75 | 25.2 | 111 | 0 | 93% |
| 10 | restify | 31,299 | 31.45 | 60.00 | 5.46 | 32.1 | 124 | 0 | 73% |
| 11 | koa | 29,256 | 33.67 | 67.00 | 5.05 | 34.4 | 126 | 0 | 69% |
| 12 | hapi | 29,143 | 33.80 | 63.00 | 6.34 | 34.7 | 123 | 0 | 68% |
| 13 | tinyhttp | 23,024 | 42.92 | 85.00 | 3.75 | 58.0 | 172 | 0 | 54% |
| 14 | express | 10,964 | 90.61 | 128.00 | 1.89 | 101.9 | 160 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 106,507 | 8.93 | 14.00 | 53.02 | 9.3 | 68 | 0 | 590% |
| 2 | uws | 87,826 | 10.84 | 20.00 | 40.37 | 11.6 | 67 | 0 | 486% |
| 3 | hyper-express | 46,279 | 21.09 | 35.00 | 20.52 | 22.0 | 99 | 0 | 256% |
| 4 | 0http | 19,886 | 49.74 | 103.00 | 9.71 | 61.0 | 161 | 0 | 110% |
| 5 | node-http | 18,057 | 54.85 | 91.00 | 9.14 | 56.1 | 105 | 0 | 100% |
| 6 | fastify | 16,846 | 58.83 | 87.00 | 8.24 | 60.2 | 109 | 0 | 93% |
| 7 | h3 | 16,673 | 59.44 | 95.00 | 8.09 | 60.8 | 106 | 0 | 92% |
| 8 | hono | 16,319 | 60.74 | 91.00 | 7.73 | 62.2 | 113 | 0 | 90% |
| 9 | polka | 15,150 | 65.46 | 102.00 | 7.40 | 67.0 | 103 | 0 | 84% |
| 10 | tinyhttp | 12,025 | 82.59 | 110.00 | 6.71 | 101.9 | 176 | 0 | 67% |
| 11 | restify | 11,951 | 83.10 | 124.00 | 5.86 | 84.9 | 112 | 0 | 66% |
| 12 | koa | 10,813 | 91.90 | 127.00 | 5.28 | 93.9 | 117 | 0 | 60% |
| 13 | hapi | 9,066 | 109.66 | 144.00 | 4.64 | 111.3 | 124 | 0 | 50% |
| 14 | express | 6,009 | 165.61 | 208.00 | 2.93 | 181.6 | 160 | 0 | 33% |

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
