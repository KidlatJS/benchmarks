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
Run on 12/04/2026, 15:42:21 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1018-aws (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 186,352 | 194,208 | 182,742 | 187,707 | 202% |
| 2 | hyper-express | 7.0.2 | 241,744 | 228,512 | 110,030 | 182,498 | 196% |
| 3 | **kidlat** | 2.6.0 | 165,712 | 166,922 | 197,136 | 176,013 | 189% |
| 4 | 0http | 5.2.0 | 122,846 | 120,168 | 62,006 | 97,094 | 104% |
| 5 | fastify | 5.12.7 | 116,616 | 115,338 | 60,316 | 93,265 | 100% |
| 6 | node-http | 22.23.5 | 114,189 | 112,712 | 62,436 | 92,970 | 100% |
| 7 | polka | 0.5.2 | 116,397 | 110,965 | 55,521 | 89,508 | 96% |
| 8 | h3 | 2.0.2 | 112,466 | 107,026 | 59,070 | 89,254 | 96% |
| 9 | hono | 4.13.13 | 111,002 | 108,197 | 54,453 | 86,800 | 93% |
| 10 | restify | 12.0.0 | 82,430 | 80,398 | 41,866 | 65,223 | 70% |
| 11 | koa | 3.2.1 | 78,224 | 78,789 | 40,631 | 63,031 | 68% |
| 12 | hapi | 21.4.10 | 76,366 | 73,794 | 33,849 | 57,565 | 62% |
| 13 | tinyhttp | 3.0.11 | 59,818 | 58,116 | 36,473 | 50,238 | 54% |
| 14 | express | 5.3.0 | 21,556 | 21,195 | 14,704 | 18,869 | 20% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 241,744 | 3.63 | 5.00 | 32.27 | 4.4 | 79 | 0 | 212% |
| 2 | uws | 186,352 | 5.00 | 7.00 | 27.90 | 4.7 | 58 | 0 | 163% |
| 3 | **kidlat** | 165,712 | 5.43 | 8.00 | 31.13 | 5.5 | 63 | 0 | 145% |
| 4 | 0http | 122,846 | 7.64 | 11.00 | 21.91 | 8.4 | 102 | 0 | 108% |
| 5 | fastify | 116,616 | 8.04 | 12.00 | 20.91 | 8.6 | 106 | 0 | 102% |
| 6 | polka | 116,397 | 8.08 | 12.00 | 20.76 | 8.7 | 97 | 0 | 102% |
| 7 | node-http | 114,189 | 8.26 | 13.00 | 22.43 | 8.8 | 102 | 0 | 100% |
| 8 | h3 | 112,466 | 8.41 | 12.00 | 19.73 | 9.0 | 108 | 0 | 98% |
| 9 | hono | 111,002 | 8.53 | 12.00 | 18.21 | 9.1 | 102 | 0 | 97% |
| 10 | restify | 82,430 | 11.61 | 22.00 | 14.86 | 12.3 | 113 | 0 | 72% |
| 11 | koa | 78,224 | 12.34 | 23.00 | 13.95 | 12.9 | 114 | 0 | 69% |
| 12 | hapi | 76,366 | 12.72 | 23.00 | 17.04 | 13.4 | 123 | 0 | 67% |
| 13 | tinyhttp | 59,818 | 16.20 | 31.00 | 10.10 | 26.5 | 181 | 0 | 52% |
| 14 | express | 21,556 | 45.87 | 87.00 | 3.84 | 56.1 | 188 | 0 | 19% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 228,512 | 4.00 | 6.00 | 29.20 | 4.6 | 80 | 0 | 203% |
| 2 | uws | 194,208 | 4.63 | 7.00 | 27.97 | 4.6 | 60 | 0 | 172% |
| 3 | **kidlat** | 166,922 | 5.40 | 8.00 | 30.41 | 5.5 | 64 | 0 | 148% |
| 4 | 0http | 120,168 | 7.82 | 11.00 | 20.74 | 8.7 | 105 | 0 | 107% |
| 5 | fastify | 115,338 | 8.16 | 12.00 | 20.02 | 8.7 | 112 | 0 | 102% |
| 6 | node-http | 112,712 | 8.34 | 12.00 | 21.39 | 8.9 | 107 | 0 | 100% |
| 7 | polka | 110,965 | 8.53 | 13.00 | 19.15 | 9.1 | 103 | 0 | 98% |
| 8 | hono | 108,197 | 8.73 | 14.00 | 17.13 | 9.3 | 107 | 0 | 96% |
| 9 | h3 | 107,026 | 8.81 | 14.00 | 18.17 | 9.4 | 112 | 0 | 95% |
| 10 | restify | 80,398 | 11.93 | 23.00 | 14.03 | 12.6 | 124 | 0 | 71% |
| 11 | koa | 78,789 | 12.25 | 22.00 | 13.60 | 12.8 | 122 | 0 | 70% |
| 12 | hapi | 73,794 | 13.03 | 24.00 | 16.05 | 13.8 | 166 | 0 | 65% |
| 13 | tinyhttp | 58,116 | 16.72 | 31.00 | 9.48 | 27.3 | 181 | 0 | 52% |
| 14 | express | 21,195 | 46.68 | 88.00 | 3.66 | 57.0 | 191 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 197,136 | 4.49 | 7.00 | 98.14 | 4.9 | 68 | 0 | 316% |
| 2 | uws | 182,742 | 5.12 | 8.00 | 84.01 | 5.8 | 67 | 0 | 293% |
| 3 | hyper-express | 110,030 | 8.68 | 11.00 | 48.79 | 9.6 | 100 | 0 | 176% |
| 4 | node-http | 62,436 | 15.52 | 35.00 | 31.62 | 16.5 | 111 | 0 | 100% |
| 5 | 0http | 62,006 | 15.63 | 33.00 | 30.28 | 17.0 | 114 | 0 | 99% |
| 6 | fastify | 60,316 | 16.07 | 37.00 | 29.51 | 17.0 | 112 | 0 | 97% |
| 7 | h3 | 59,070 | 16.40 | 37.00 | 28.67 | 17.3 | 115 | 0 | 95% |
| 8 | polka | 55,521 | 17.52 | 40.00 | 27.11 | 18.6 | 112 | 0 | 89% |
| 9 | hono | 54,453 | 17.88 | 40.00 | 25.81 | 18.8 | 109 | 0 | 87% |
| 10 | restify | 41,866 | 23.39 | 51.00 | 20.52 | 24.6 | 115 | 0 | 67% |
| 11 | koa | 40,631 | 24.11 | 52.00 | 19.84 | 25.3 | 135 | 0 | 65% |
| 12 | tinyhttp | 36,473 | 26.92 | 59.00 | 20.35 | 41.0 | 191 | 0 | 58% |
| 13 | hapi | 33,849 | 29.08 | 64.00 | 17.33 | 30.1 | 167 | 0 | 54% |
| 14 | express | 14,704 | 67.45 | 87.00 | 7.18 | 82.3 | 192 | 0 | 24% |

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
