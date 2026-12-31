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
Run on 12/31/2026, 08:57:36 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 102,496 | 98,261 | 113,054 | 104,422 | 317% |
| 2 | uws | 20.71.0 | 105,221 | 113,114 | 90,042 | 102,334 | 311% |
| 3 | hyper-express | 7.0.2 | 107,286 | 100,221 | 47,699 | 80,046 | 243% |
| 4 | 0http | 5.2.0 | 44,989 | 44,269 | 19,668 | 33,961 | 103% |
| 5 | node-http | 22.24.0 | 44,483 | 43,839 | 18,334 | 32,944 | 100% |
| 6 | fastify | 5.12.7 | 42,827 | 42,985 | 17,014 | 31,522 | 96% |
| 7 | h3 | 2.0.2 | 42,745 | 40,383 | 16,741 | 30,687 | 93% |
| 8 | hono | 4.13.13 | 42,599 | 41,502 | 16,127 | 30,550 | 93% |
| 9 | polka | 0.5.2 | 44,357 | 41,922 | 15,004 | 30,330 | 92% |
| 10 | restify | 12.0.0 | 31,767 | 31,368 | 11,900 | 22,804 | 69% |
| 11 | koa | 3.2.1 | 30,257 | 29,768 | 10,757 | 21,318 | 65% |
| 12 | hapi | 21.4.10 | 30,269 | 29,843 | 9,173 | 20,235 | 61% |
| 13 | tinyhttp | 3.0.11 | 23,658 | 23,305 | 12,154 | 18,853 | 57% |
| 14 | express | 5.3.0 | 11,282 | 11,041 | 6,002 | 9,076 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 107,286 | 8.73 | 18.00 | 14.32 | 9.5 | 70 | 0 | 241% |
| 2 | uws | 105,221 | 9.06 | 15.00 | 15.75 | 8.7 | 57 | 0 | 237% |
| 3 | **kidlat** | 102,496 | 9.31 | 15.00 | 19.26 | 9.4 | 63 | 0 | 230% |
| 4 | 0http | 44,989 | 21.73 | 51.00 | 8.02 | 28.1 | 146 | 0 | 101% |
| 5 | node-http | 44,483 | 21.99 | 38.00 | 8.74 | 22.6 | 105 | 0 | 100% |
| 6 | polka | 44,357 | 22.06 | 49.00 | 7.91 | 22.7 | 100 | 0 | 100% |
| 7 | fastify | 42,827 | 22.85 | 49.00 | 7.68 | 23.5 | 107 | 0 | 96% |
| 8 | h3 | 42,745 | 22.88 | 49.00 | 7.50 | 23.5 | 105 | 0 | 96% |
| 9 | hono | 42,599 | 22.97 | 38.00 | 6.99 | 23.6 | 108 | 0 | 96% |
| 10 | restify | 31,767 | 30.98 | 61.00 | 5.73 | 31.7 | 112 | 0 | 71% |
| 11 | hapi | 30,269 | 32.53 | 67.00 | 6.75 | 33.5 | 119 | 0 | 68% |
| 12 | koa | 30,257 | 32.55 | 61.00 | 5.40 | 33.3 | 116 | 0 | 68% |
| 13 | tinyhttp | 23,658 | 41.76 | 86.00 | 3.99 | 57.7 | 169 | 0 | 53% |
| 14 | express | 11,282 | 88.04 | 117.00 | 2.01 | 99.3 | 161 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 113,114 | 8.40 | 15.00 | 16.29 | 8.4 | 59 | 0 | 258% |
| 2 | hyper-express | 100,221 | 9.43 | 19.00 | 12.81 | 10.1 | 78 | 0 | 229% |
| 3 | **kidlat** | 98,261 | 9.72 | 17.00 | 17.90 | 9.3 | 64 | 0 | 224% |
| 4 | 0http | 44,269 | 22.10 | 56.00 | 7.64 | 28.5 | 146 | 0 | 101% |
| 5 | node-http | 43,839 | 22.31 | 43.00 | 8.32 | 22.9 | 110 | 0 | 100% |
| 6 | fastify | 42,985 | 22.75 | 42.00 | 7.46 | 23.4 | 112 | 0 | 98% |
| 7 | polka | 41,922 | 23.36 | 44.00 | 7.24 | 23.9 | 106 | 0 | 96% |
| 8 | hono | 41,502 | 23.60 | 41.00 | 6.57 | 24.2 | 112 | 0 | 95% |
| 9 | h3 | 40,383 | 24.25 | 47.00 | 6.86 | 24.8 | 110 | 0 | 92% |
| 10 | restify | 31,368 | 31.37 | 62.00 | 5.47 | 32.1 | 123 | 0 | 72% |
| 11 | hapi | 29,843 | 33.00 | 62.00 | 6.49 | 33.9 | 119 | 0 | 68% |
| 12 | koa | 29,768 | 33.09 | 62.00 | 5.14 | 33.7 | 126 | 0 | 68% |
| 13 | tinyhttp | 23,305 | 42.39 | 83.00 | 3.80 | 58.3 | 169 | 0 | 53% |
| 14 | express | 11,041 | 90.00 | 131.00 | 1.91 | 101.2 | 168 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 113,054 | 8.35 | 14.00 | 56.28 | 8.7 | 65 | 0 | 617% |
| 2 | uws | 90,042 | 10.52 | 20.00 | 41.39 | 11.4 | 67 | 0 | 491% |
| 3 | hyper-express | 47,699 | 20.45 | 34.00 | 21.15 | 21.4 | 101 | 0 | 260% |
| 4 | 0http | 19,668 | 50.33 | 107.00 | 9.60 | 61.9 | 166 | 0 | 107% |
| 5 | node-http | 18,334 | 54.02 | 76.00 | 9.28 | 55.2 | 107 | 0 | 100% |
| 6 | fastify | 17,014 | 58.25 | 84.00 | 8.32 | 59.4 | 109 | 0 | 93% |
| 7 | h3 | 16,741 | 59.19 | 86.00 | 8.13 | 60.4 | 104 | 0 | 91% |
| 8 | hono | 16,127 | 61.47 | 91.00 | 7.64 | 62.8 | 110 | 0 | 88% |
| 9 | polka | 15,004 | 66.11 | 95.00 | 7.33 | 67.7 | 103 | 0 | 82% |
| 10 | tinyhttp | 12,154 | 81.71 | 109.00 | 6.78 | 100.8 | 173 | 0 | 66% |
| 11 | restify | 11,900 | 83.46 | 121.00 | 5.83 | 85.2 | 111 | 0 | 65% |
| 12 | koa | 10,757 | 92.36 | 128.00 | 5.25 | 94.3 | 114 | 0 | 59% |
| 13 | hapi | 9,173 | 108.38 | 147.00 | 4.70 | 110.0 | 121 | 0 | 50% |
| 14 | express | 6,002 | 165.84 | 207.00 | 2.93 | 181.5 | 169 | 0 | 33% |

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
