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
Run on 12/05/2026, 15:12:05 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1018-aws (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 180,003 | 191,082 | 185,142 | 185,354 | 205% |
| 2 | hyper-express | 7.0.2 | 238,086 | 227,414 | 110,118 | 181,330 | 201% |
| 3 | **kidlat** | 2.6.0 | 169,443 | 167,747 | 195,053 | 176,988 | 196% |
| 4 | 0http | 5.2.0 | 120,989 | 118,984 | 64,133 | 97,373 | 108% |
| 5 | fastify | 5.12.7 | 116,432 | 115,966 | 61,138 | 93,808 | 104% |
| 6 | node-http | 22.23.5 | 110,758 | 110,397 | 60,089 | 90,235 | 100% |
| 7 | polka | 0.5.2 | 117,544 | 110,698 | 56,237 | 90,113 | 100% |
| 8 | h3 | 2.0.2 | 110,910 | 106,360 | 58,537 | 88,388 | 98% |
| 9 | hono | 4.13.13 | 108,582 | 107,611 | 57,106 | 87,384 | 97% |
| 10 | restify | 12.0.0 | 83,277 | 82,392 | 41,534 | 65,807 | 73% |
| 11 | koa | 3.2.1 | 80,378 | 82,029 | 40,248 | 64,261 | 71% |
| 12 | hapi | 21.4.10 | 74,910 | 74,242 | 32,296 | 56,422 | 63% |
| 13 | tinyhttp | 3.0.11 | 57,286 | 56,450 | 35,849 | 48,760 | 54% |
| 14 | express | 5.3.0 | 22,042 | 21,424 | 14,886 | 19,156 | 21% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 238,086 | 3.76 | 6.00 | 31.79 | 4.4 | 79 | 0 | 215% |
| 2 | uws | 180,003 | 5.21 | 7.00 | 26.95 | 4.9 | 58 | 0 | 163% |
| 3 | **kidlat** | 169,443 | 5.30 | 8.00 | 31.84 | 5.4 | 64 | 0 | 153% |
| 4 | 0http | 120,989 | 7.76 | 11.00 | 21.58 | 8.5 | 101 | 0 | 109% |
| 5 | polka | 117,544 | 7.99 | 12.00 | 20.96 | 8.6 | 101 | 0 | 106% |
| 6 | fastify | 116,432 | 8.06 | 12.00 | 20.88 | 8.7 | 103 | 0 | 105% |
| 7 | h3 | 110,910 | 8.54 | 13.00 | 19.46 | 9.1 | 106 | 0 | 100% |
| 8 | node-http | 110,758 | 8.48 | 12.00 | 21.76 | 9.1 | 105 | 0 | 100% |
| 9 | hono | 108,582 | 8.71 | 15.00 | 17.81 | 9.3 | 106 | 0 | 98% |
| 10 | restify | 83,277 | 11.51 | 21.00 | 15.01 | 12.1 | 114 | 0 | 75% |
| 11 | koa | 80,378 | 11.91 | 22.00 | 14.33 | 12.6 | 120 | 0 | 73% |
| 12 | hapi | 74,910 | 12.94 | 24.00 | 16.72 | 13.6 | 126 | 0 | 68% |
| 13 | tinyhttp | 57,286 | 16.97 | 31.00 | 9.67 | 28.7 | 175 | 0 | 52% |
| 14 | express | 22,042 | 44.86 | 85.00 | 3.93 | 53.4 | 184 | 0 | 20% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 227,414 | 4.02 | 6.00 | 29.06 | 4.6 | 79 | 0 | 206% |
| 2 | uws | 191,082 | 4.84 | 7.00 | 27.52 | 4.6 | 59 | 0 | 173% |
| 3 | **kidlat** | 167,747 | 5.32 | 8.00 | 30.55 | 5.5 | 64 | 0 | 152% |
| 4 | 0http | 118,984 | 7.92 | 12.00 | 20.54 | 8.8 | 106 | 0 | 108% |
| 5 | fastify | 115,966 | 8.10 | 14.00 | 20.13 | 8.7 | 108 | 0 | 105% |
| 6 | polka | 110,698 | 8.56 | 14.00 | 19.11 | 9.1 | 107 | 0 | 100% |
| 7 | node-http | 110,397 | 8.51 | 14.00 | 20.95 | 9.1 | 110 | 0 | 100% |
| 8 | hono | 107,611 | 8.76 | 15.00 | 17.04 | 9.4 | 111 | 0 | 97% |
| 9 | h3 | 106,360 | 8.86 | 16.00 | 18.05 | 9.4 | 111 | 0 | 96% |
| 10 | restify | 82,392 | 11.61 | 22.00 | 14.38 | 12.2 | 124 | 0 | 75% |
| 11 | koa | 82,029 | 11.62 | 22.00 | 14.16 | 12.3 | 129 | 0 | 74% |
| 12 | hapi | 74,242 | 12.94 | 24.00 | 16.14 | 13.7 | 153 | 0 | 67% |
| 13 | tinyhttp | 56,450 | 17.22 | 32.00 | 9.21 | 28.6 | 182 | 0 | 51% |
| 14 | express | 21,424 | 46.15 | 86.00 | 3.70 | 55.0 | 191 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 195,053 | 4.53 | 7.00 | 97.10 | 5.0 | 69 | 0 | 325% |
| 2 | uws | 185,142 | 4.92 | 8.00 | 85.11 | 5.7 | 68 | 0 | 308% |
| 3 | hyper-express | 110,118 | 8.68 | 11.00 | 48.83 | 9.6 | 100 | 0 | 183% |
| 4 | 0http | 64,133 | 15.10 | 32.00 | 31.32 | 16.5 | 114 | 0 | 107% |
| 5 | fastify | 61,138 | 15.88 | 37.00 | 29.91 | 16.8 | 114 | 0 | 102% |
| 6 | node-http | 60,089 | 16.16 | 37.00 | 30.43 | 17.1 | 115 | 0 | 100% |
| 7 | h3 | 58,537 | 16.55 | 38.00 | 28.42 | 17.5 | 113 | 0 | 97% |
| 8 | hono | 57,106 | 17.04 | 39.00 | 27.07 | 18.0 | 115 | 0 | 95% |
| 9 | polka | 56,237 | 17.28 | 40.00 | 27.46 | 18.5 | 107 | 0 | 94% |
| 10 | restify | 41,534 | 23.58 | 51.00 | 20.36 | 24.7 | 114 | 0 | 69% |
| 11 | koa | 40,248 | 24.34 | 53.00 | 19.65 | 25.6 | 120 | 0 | 67% |
| 12 | tinyhttp | 35,849 | 27.39 | 59.00 | 20.00 | 42.4 | 189 | 0 | 60% |
| 13 | hapi | 32,296 | 30.46 | 65.00 | 16.54 | 31.6 | 154 | 0 | 54% |
| 14 | express | 14,886 | 66.62 | 87.00 | 7.27 | 79.6 | 192 | 0 | 25% |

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
