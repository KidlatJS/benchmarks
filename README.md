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
Run on 12/20/2026, 06:53:54 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 176,861 | 179,398 | 139,666 | 164,253 | 236% |
| 2 | **kidlat** | 2.6.0 | 152,746 | 153,590 | 181,565 | 162,102 | 233% |
| 3 | hyper-express | 7.0.2 | 188,995 | 175,734 | 84,253 | 140,917 | 202% |
| 4 | 0http | 5.2.0 | 98,016 | 95,714 | 53,134 | 79,289 | 114% |
| 5 | fastify | 5.12.7 | 89,069 | 88,280 | 43,000 | 69,666 | 100% |
| 6 | node-http | 22.24.0 | 86,461 | 87,027 | 44,818 | 69,605 | 100% |
| 7 | hono | 4.13.13 | 89,955 | 86,386 | 41,103 | 68,357 | 98% |
| 8 | h3 | 2.0.2 | 87,386 | 81,810 | 42,321 | 67,132 | 96% |
| 9 | polka | 0.5.2 | 89,968 | 86,606 | 37,426 | 66,314 | 95% |
| 10 | koa | 3.2.1 | 64,334 | 64,158 | 29,020 | 49,295 | 71% |
| 11 | restify | 12.0.0 | 62,721 | 62,012 | 28,640 | 48,116 | 69% |
| 12 | hapi | 21.4.10 | 59,718 | 57,880 | 24,114 | 43,682 | 63% |
| 13 | tinyhttp | 3.0.11 | 45,642 | 46,207 | 27,274 | 38,602 | 55% |
| 14 | express | 5.3.0 | 18,191 | 17,753 | 11,185 | 15,343 | 22% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 188,995 | 4.81 | 8.00 | 25.23 | 5.6 | 79 | 0 | 219% |
| 2 | uws | 176,861 | 5.21 | 9.00 | 26.48 | 5.1 | 57 | 0 | 205% |
| 3 | **kidlat** | 152,746 | 6.12 | 10.00 | 28.70 | 5.3 | 63 | 0 | 177% |
| 4 | 0http | 98,016 | 9.71 | 16.00 | 17.48 | 10.5 | 102 | 0 | 113% |
| 5 | polka | 89,968 | 10.62 | 19.00 | 16.04 | 11.2 | 98 | 0 | 104% |
| 6 | hono | 89,955 | 10.64 | 19.00 | 14.76 | 11.2 | 103 | 0 | 104% |
| 7 | fastify | 89,069 | 10.73 | 18.00 | 15.97 | 11.3 | 105 | 0 | 103% |
| 8 | h3 | 87,386 | 10.96 | 20.00 | 15.33 | 11.5 | 107 | 0 | 101% |
| 9 | node-http | 86,461 | 11.06 | 20.00 | 16.99 | 11.7 | 106 | 0 | 100% |
| 10 | koa | 64,334 | 15.04 | 30.00 | 11.47 | 15.7 | 118 | 0 | 74% |
| 11 | restify | 62,721 | 15.44 | 31.00 | 11.30 | 16.1 | 113 | 0 | 73% |
| 12 | hapi | 59,718 | 16.24 | 31.00 | 13.33 | 17.1 | 119 | 0 | 69% |
| 13 | tinyhttp | 45,642 | 21.41 | 42.00 | 7.70 | 34.1 | 183 | 0 | 53% |
| 14 | express | 18,191 | 54.44 | 74.00 | 3.24 | 63.8 | 168 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 179,398 | 5.15 | 8.00 | 25.83 | 5.1 | 59 | 0 | 206% |
| 2 | hyper-express | 175,734 | 5.24 | 9.00 | 22.46 | 5.9 | 79 | 0 | 202% |
| 3 | **kidlat** | 153,590 | 6.08 | 10.00 | 27.97 | 5.4 | 64 | 0 | 176% |
| 4 | 0http | 95,714 | 9.95 | 15.00 | 16.52 | 10.9 | 107 | 0 | 110% |
| 5 | fastify | 88,280 | 10.84 | 20.00 | 15.32 | 11.4 | 110 | 0 | 101% |
| 6 | node-http | 87,027 | 10.99 | 19.00 | 16.52 | 11.5 | 110 | 0 | 100% |
| 7 | polka | 86,606 | 11.06 | 20.00 | 14.95 | 11.6 | 103 | 0 | 100% |
| 8 | hono | 86,386 | 11.10 | 21.00 | 13.67 | 11.6 | 108 | 0 | 99% |
| 9 | h3 | 81,810 | 11.72 | 22.00 | 13.89 | 12.3 | 112 | 0 | 94% |
| 10 | koa | 64,158 | 15.09 | 30.00 | 11.07 | 15.7 | 127 | 0 | 74% |
| 11 | restify | 62,012 | 15.63 | 30.00 | 10.82 | 16.2 | 124 | 0 | 71% |
| 12 | hapi | 57,880 | 16.79 | 32.00 | 12.59 | 17.6 | 136 | 0 | 67% |
| 13 | tinyhttp | 46,207 | 21.15 | 41.00 | 7.54 | 33.6 | 182 | 0 | 53% |
| 14 | express | 17,753 | 55.80 | 76.00 | 3.06 | 64.7 | 168 | 0 | 20% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 181,565 | 5.10 | 8.00 | 90.38 | 5.3 | 67 | 0 | 405% |
| 2 | uws | 139,666 | 6.67 | 11.00 | 64.20 | 7.5 | 67 | 0 | 312% |
| 3 | hyper-express | 84,253 | 11.37 | 17.00 | 37.36 | 12.4 | 100 | 0 | 188% |
| 4 | 0http | 53,134 | 18.33 | 39.00 | 25.94 | 19.8 | 107 | 0 | 119% |
| 5 | node-http | 44,818 | 21.81 | 46.00 | 22.70 | 22.8 | 110 | 0 | 100% |
| 6 | fastify | 43,000 | 22.76 | 51.00 | 21.03 | 23.7 | 111 | 0 | 96% |
| 7 | h3 | 42,321 | 23.13 | 49.00 | 20.54 | 24.1 | 118 | 0 | 94% |
| 8 | hono | 41,103 | 23.83 | 54.00 | 19.48 | 24.8 | 116 | 0 | 92% |
| 9 | polka | 37,426 | 26.22 | 61.00 | 18.27 | 27.5 | 106 | 0 | 84% |
| 10 | koa | 29,020 | 33.95 | 70.00 | 14.17 | 35.3 | 125 | 0 | 65% |
| 11 | restify | 28,640 | 34.40 | 71.00 | 14.04 | 35.6 | 114 | 0 | 64% |
| 12 | tinyhttp | 27,274 | 36.14 | 76.00 | 15.22 | 52.6 | 191 | 0 | 61% |
| 13 | hapi | 24,114 | 40.96 | 76.00 | 12.35 | 42.3 | 138 | 0 | 54% |
| 14 | express | 11,185 | 88.80 | 119.00 | 5.46 | 102.0 | 181 | 0 | 25% |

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
