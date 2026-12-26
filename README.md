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
Run on 12/27/2026, 04:43:29 (Manila Time, UTC+8) · AMD EPYC 9V74 80-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 159,898 | 160,797 | 131,606 | 150,129 | 286% |
| 2 | **kidlat** | 2.6.0 | 139,545 | 139,646 | 152,582 | 143,797 | 274% |
| 3 | hyper-express | 7.0.2 | 148,053 | 142,964 | 74,660 | 116,478 | 222% |
| 4 | fastify | 5.12.7 | 68,614 | 68,124 | 32,059 | 53,115 | 101% |
| 5 | node-http | 22.24.0 | 67,688 | 69,037 | 30,974 | 52,505 | 100% |
| 6 | hono | 4.13.13 | 68,879 | 65,737 | 29,814 | 51,299 | 98% |
| 7 | polka | 0.5.2 | 70,040 | 67,281 | 27,880 | 50,836 | 97% |
| 8 | 0http | 5.2.0 | 62,986 | 62,672 | 32,728 | 50,553 | 96% |
| 9 | h3 | 2.0.2 | 67,276 | 63,661 | 30,062 | 50,495 | 96% |
| 10 | restify | 12.0.0 | 52,054 | 51,350 | 22,776 | 39,339 | 75% |
| 11 | koa | 3.2.1 | 50,302 | 49,755 | 19,952 | 36,824 | 70% |
| 12 | hapi | 21.4.10 | 47,244 | 46,230 | 15,644 | 32,449 | 62% |
| 13 | tinyhttp | 3.0.11 | 36,674 | 36,704 | 20,447 | 30,193 | 58% |
| 14 | express | 5.3.0 | 16,079 | 15,660 | 8,752 | 13,013 | 25% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 159,898 | 6.03 | 8.00 | 23.94 | 6.0 | 57 | 0 | 236% |
| 2 | hyper-express | 148,053 | 6.19 | 11.00 | 19.77 | 6.9 | 71 | 0 | 219% |
| 3 | **kidlat** | 139,545 | 6.65 | 10.00 | 26.22 | 6.9 | 63 | 0 | 206% |
| 4 | polka | 70,040 | 13.74 | 25.00 | 12.49 | 14.3 | 96 | 0 | 103% |
| 5 | hono | 68,879 | 14.02 | 25.00 | 11.30 | 14.6 | 107 | 0 | 102% |
| 6 | fastify | 68,614 | 14.05 | 28.00 | 12.30 | 14.6 | 104 | 0 | 101% |
| 7 | node-http | 67,688 | 14.27 | 28.00 | 13.30 | 14.8 | 103 | 0 | 100% |
| 8 | h3 | 67,276 | 14.42 | 27.00 | 11.80 | 15.0 | 104 | 0 | 99% |
| 9 | 0http | 62,986 | 15.40 | 33.00 | 11.23 | 20.6 | 144 | 0 | 93% |
| 10 | restify | 52,054 | 18.71 | 37.00 | 9.38 | 19.4 | 112 | 0 | 77% |
| 11 | koa | 50,302 | 19.38 | 40.00 | 8.97 | 20.0 | 112 | 0 | 74% |
| 12 | hapi | 47,244 | 20.69 | 43.00 | 10.54 | 21.5 | 124 | 0 | 70% |
| 13 | tinyhttp | 36,674 | 26.76 | 57.00 | 6.19 | 40.2 | 185 | 0 | 54% |
| 14 | express | 16,079 | 61.65 | 81.00 | 2.87 | 72.4 | 167 | 0 | 24% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 160,797 | 5.83 | 10.00 | 23.15 | 6.0 | 59 | 0 | 233% |
| 2 | hyper-express | 142,964 | 6.34 | 12.00 | 18.27 | 7.1 | 79 | 0 | 207% |
| 3 | **kidlat** | 139,646 | 6.64 | 10.00 | 25.43 | 6.8 | 64 | 0 | 202% |
| 4 | node-http | 69,037 | 13.96 | 26.00 | 13.10 | 14.5 | 108 | 0 | 100% |
| 5 | fastify | 68,124 | 14.19 | 27.00 | 11.82 | 14.7 | 109 | 0 | 99% |
| 6 | polka | 67,281 | 14.40 | 27.00 | 11.61 | 14.9 | 102 | 0 | 97% |
| 7 | hono | 65,737 | 14.69 | 31.00 | 10.41 | 15.3 | 112 | 0 | 95% |
| 8 | h3 | 63,661 | 15.18 | 30.00 | 10.81 | 15.8 | 109 | 0 | 92% |
| 9 | 0http | 62,672 | 15.47 | 34.00 | 10.82 | 20.4 | 155 | 0 | 91% |
| 10 | restify | 51,350 | 19.00 | 37.00 | 8.96 | 19.6 | 123 | 0 | 74% |
| 11 | koa | 49,755 | 19.57 | 40.00 | 8.59 | 20.2 | 122 | 0 | 72% |
| 12 | hapi | 46,230 | 21.10 | 42.00 | 10.05 | 21.9 | 138 | 0 | 67% |
| 13 | tinyhttp | 36,704 | 26.76 | 55.00 | 5.99 | 40.4 | 185 | 0 | 53% |
| 14 | express | 15,660 | 63.32 | 83.00 | 2.70 | 73.8 | 167 | 0 | 23% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 152,582 | 6.14 | 10.00 | 75.96 | 6.5 | 67 | 0 | 493% |
| 2 | uws | 131,606 | 7.25 | 13.00 | 60.50 | 7.8 | 66 | 0 | 425% |
| 3 | hyper-express | 74,660 | 12.91 | 21.00 | 33.11 | 13.7 | 101 | 0 | 241% |
| 4 | 0http | 32,728 | 30.06 | 67.00 | 15.98 | 39.9 | 168 | 0 | 106% |
| 5 | fastify | 32,059 | 30.69 | 64.00 | 15.68 | 31.6 | 111 | 0 | 104% |
| 6 | node-http | 30,974 | 31.77 | 67.00 | 15.68 | 32.7 | 109 | 0 | 100% |
| 7 | h3 | 30,062 | 32.77 | 67.00 | 14.59 | 33.7 | 114 | 0 | 97% |
| 8 | hono | 29,814 | 33.01 | 67.00 | 14.13 | 34.0 | 115 | 0 | 96% |
| 9 | polka | 27,880 | 35.36 | 72.00 | 13.61 | 36.5 | 107 | 0 | 90% |
| 10 | restify | 22,776 | 43.39 | 79.00 | 11.16 | 44.5 | 123 | 0 | 74% |
| 11 | tinyhttp | 20,447 | 48.39 | 80.00 | 11.41 | 64.7 | 189 | 0 | 66% |
| 12 | koa | 19,952 | 49.60 | 84.00 | 9.74 | 50.9 | 110 | 0 | 64% |
| 13 | hapi | 15,644 | 63.38 | 97.00 | 8.01 | 64.5 | 139 | 0 | 51% |
| 14 | express | 8,752 | 113.64 | 149.00 | 4.27 | 129.7 | 168 | 0 | 28% |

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
