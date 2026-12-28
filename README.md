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
Run on 12/29/2026, 00:06:31 (Manila Time, UTC+8) · INTEL(R) XEON(R) PLATINUM 8573C (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 151,187 | 154,118 | 127,207 | 143,646 | 233% |
| 2 | **kidlat** | 2.6.0 | 134,384 | 134,558 | 153,801 | 140,628 | 228% |
| 3 | hyper-express | 7.0.2 | 165,066 | 147,716 | 74,712 | 122,131 | 198% |
| 4 | 0http | 5.2.0 | 84,214 | 84,222 | 44,234 | 67,950 | 110% |
| 5 | node-http | 22.24.0 | 75,912 | 76,077 | 40,550 | 61,638 | 100% |
| 6 | fastify | 5.12.7 | 77,390 | 75,827 | 37,778 | 60,523 | 98% |
| 7 | polka | 0.5.2 | 78,434 | 73,861 | 33,813 | 58,077 | 94% |
| 8 | hono | 4.13.13 | 74,526 | 73,314 | 35,377 | 57,819 | 94% |
| 9 | h3 | 2.0.2 | 74,558 | 70,518 | 35,822 | 57,321 | 93% |
| 10 | restify | 12.0.0 | 53,950 | 53,742 | 26,266 | 42,387 | 69% |
| 11 | koa | 3.2.1 | 53,237 | 52,698 | 24,668 | 41,056 | 67% |
| 12 | tinyhttp | 3.0.11 | 39,425 | 38,853 | 23,133 | 32,845 | 53% |
| 13 | hapi | 21.4.10 | 38,206 | 37,262 | 18,393 | 29,695 | 48% |
| 14 | express | 5.3.0 | 15,828 | 15,593 | 10,235 | 13,619 | 22% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 165,066 | 5.55 | 9.00 | 22.04 | 6.3 | 78 | 0 | 217% |
| 2 | uws | 151,187 | 6.17 | 10.00 | 22.64 | 5.7 | 57 | 0 | 199% |
| 3 | **kidlat** | 134,384 | 7.04 | 11.00 | 25.25 | 6.2 | 62 | 0 | 177% |
| 4 | 0http | 84,214 | 11.39 | 19.00 | 15.02 | 12.3 | 100 | 0 | 111% |
| 5 | polka | 78,434 | 12.26 | 21.00 | 13.99 | 12.9 | 100 | 0 | 103% |
| 6 | fastify | 77,390 | 12.43 | 22.00 | 13.88 | 13.0 | 106 | 0 | 102% |
| 7 | node-http | 75,912 | 12.67 | 20.00 | 14.91 | 13.3 | 105 | 0 | 100% |
| 8 | h3 | 74,558 | 12.91 | 21.00 | 13.08 | 13.5 | 104 | 0 | 98% |
| 9 | hono | 74,526 | 12.92 | 22.00 | 12.23 | 13.5 | 108 | 0 | 98% |
| 10 | restify | 53,950 | 18.03 | 35.00 | 9.72 | 18.7 | 113 | 0 | 71% |
| 11 | koa | 53,237 | 18.29 | 37.00 | 9.49 | 19.0 | 117 | 0 | 70% |
| 12 | tinyhttp | 39,425 | 24.87 | 48.00 | 6.65 | 40.2 | 180 | 0 | 52% |
| 13 | hapi | 38,206 | 25.67 | 54.00 | 8.53 | 26.7 | 116 | 0 | 50% |
| 14 | express | 15,828 | 62.65 | 83.00 | 2.82 | 74.3 | 173 | 0 | 21% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 154,118 | 6.10 | 10.00 | 22.19 | 5.7 | 59 | 0 | 203% |
| 2 | hyper-express | 147,716 | 6.37 | 10.00 | 18.88 | 7.1 | 78 | 0 | 194% |
| 3 | **kidlat** | 134,558 | 7.04 | 11.00 | 24.51 | 6.2 | 64 | 0 | 177% |
| 4 | 0http | 84,222 | 11.37 | 18.00 | 14.54 | 12.3 | 104 | 0 | 111% |
| 5 | node-http | 76,077 | 12.64 | 22.00 | 14.44 | 13.2 | 110 | 0 | 100% |
| 6 | fastify | 75,827 | 12.70 | 23.00 | 13.16 | 13.3 | 111 | 0 | 100% |
| 7 | polka | 73,861 | 13.03 | 23.00 | 12.75 | 13.6 | 105 | 0 | 97% |
| 8 | hono | 73,314 | 13.13 | 24.00 | 11.61 | 13.7 | 112 | 0 | 96% |
| 9 | h3 | 70,518 | 13.69 | 24.00 | 11.97 | 14.3 | 109 | 0 | 93% |
| 10 | restify | 53,742 | 18.11 | 35.00 | 9.38 | 18.7 | 124 | 0 | 71% |
| 11 | koa | 52,698 | 18.48 | 37.00 | 9.10 | 19.1 | 126 | 0 | 69% |
| 12 | tinyhttp | 38,853 | 25.24 | 48.00 | 6.34 | 40.7 | 180 | 0 | 51% |
| 13 | hapi | 37,262 | 26.33 | 54.00 | 8.10 | 27.3 | 159 | 0 | 49% |
| 14 | express | 15,593 | 63.59 | 83.00 | 2.69 | 74.7 | 174 | 0 | 20% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 153,801 | 6.14 | 10.00 | 76.57 | 6.3 | 67 | 0 | 379% |
| 2 | uws | 127,207 | 7.42 | 12.00 | 58.47 | 8.3 | 67 | 0 | 314% |
| 3 | hyper-express | 74,712 | 12.90 | 19.00 | 33.13 | 14.1 | 100 | 0 | 184% |
| 4 | 0http | 44,234 | 22.11 | 47.00 | 21.60 | 23.9 | 105 | 0 | 109% |
| 5 | node-http | 40,550 | 24.16 | 48.00 | 20.53 | 25.3 | 115 | 0 | 100% |
| 6 | fastify | 37,778 | 25.97 | 56.00 | 18.48 | 27.1 | 111 | 0 | 93% |
| 7 | h3 | 35,822 | 27.40 | 58.00 | 17.39 | 28.6 | 112 | 0 | 88% |
| 8 | hono | 35,377 | 27.76 | 58.00 | 16.77 | 29.0 | 108 | 0 | 87% |
| 9 | polka | 33,813 | 29.06 | 60.00 | 16.51 | 30.6 | 105 | 0 | 83% |
| 10 | restify | 26,266 | 37.56 | 73.00 | 12.88 | 39.0 | 125 | 0 | 65% |
| 11 | koa | 24,668 | 40.02 | 76.00 | 12.04 | 41.7 | 115 | 0 | 61% |
| 12 | tinyhttp | 23,133 | 42.72 | 84.00 | 12.91 | 64.8 | 189 | 0 | 57% |
| 13 | hapi | 18,393 | 53.84 | 83.00 | 9.42 | 55.4 | 160 | 0 | 45% |
| 14 | express | 10,235 | 97.12 | 129.00 | 5.00 | 113.7 | 174 | 0 | 25% |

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
