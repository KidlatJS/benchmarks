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
Run on 12/14/2026, 01:18:48 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 209,478 | 209,878 | 169,235 | 195,224 | 270% |
| 2 | **kidlat** | 2.6.0 | 185,920 | 199,078 | 198,291 | 194,335 | 268% |
| 3 | hyper-express | 7.0.2 | 179,402 | 167,283 | 97,688 | 143,122 | 198% |
| 4 | node-http | 22.23.5 | 86,664 | 86,461 | 50,614 | 72,384 | 100% |
| 5 | polka | 0.5.2 | 86,614 | 83,635 | 47,618 | 70,132 | 97% |
| 6 | fastify | 5.12.7 | 79,974 | 79,320 | 47,698 | 67,134 | 93% |
| 7 | h3 | 2.0.2 | 80,194 | 78,627 | 47,652 | 66,978 | 93% |
| 8 | hono | 4.13.13 | 75,651 | 72,277 | 42,631 | 61,543 | 85% |
| 9 | 0http | 5.2.0 | 71,868 | 68,973 | 42,681 | 59,587 | 82% |
| 10 | restify | 12.0.0 | 68,599 | 68,218 | 37,017 | 55,745 | 77% |
| 11 | koa | 3.2.1 | 61,412 | 61,031 | 34,295 | 50,468 | 70% |
| 12 | hapi | 21.4.10 | 57,408 | 55,733 | 28,374 | 44,944 | 62% |
| 13 | tinyhttp | 3.0.11 | 45,495 | 44,292 | 29,624 | 39,082 | 54% |
| 14 | express | 5.3.0 | 21,758 | 21,842 | 16,161 | 19,730 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 209,478 | 4.14 | 6.00 | 31.37 | 4.6 | 58 | 0 | 242% |
| 2 | **kidlat** | 185,920 | 4.87 | 8.00 | 34.93 | 5.2 | 64 | 0 | 215% |
| 3 | hyper-express | 179,402 | 5.12 | 7.00 | 23.95 | 5.7 | 79 | 0 | 207% |
| 4 | node-http | 86,664 | 11.03 | 22.00 | 17.03 | 11.6 | 106 | 0 | 100% |
| 5 | polka | 86,614 | 11.00 | 21.00 | 15.44 | 11.6 | 100 | 0 | 100% |
| 6 | h3 | 80,194 | 11.97 | 23.00 | 14.07 | 12.6 | 105 | 0 | 93% |
| 7 | fastify | 79,974 | 12.00 | 22.00 | 14.34 | 12.6 | 104 | 0 | 92% |
| 8 | hono | 75,651 | 12.72 | 24.00 | 12.41 | 13.3 | 108 | 0 | 87% |
| 9 | 0http | 71,868 | 13.42 | 25.00 | 12.82 | 14.2 | 100 | 0 | 83% |
| 10 | restify | 68,599 | 14.07 | 28.00 | 12.36 | 14.6 | 117 | 0 | 79% |
| 11 | koa | 61,412 | 15.81 | 31.00 | 10.95 | 16.4 | 116 | 0 | 71% |
| 12 | hapi | 57,408 | 16.94 | 33.00 | 12.81 | 17.8 | 140 | 0 | 66% |
| 13 | tinyhttp | 45,495 | 21.49 | 44.00 | 7.68 | 33.6 | 191 | 0 | 52% |
| 14 | express | 21,758 | 45.44 | 83.00 | 3.88 | 53.8 | 189 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 209,878 | 4.13 | 6.00 | 30.22 | 4.7 | 60 | 0 | 243% |
| 2 | **kidlat** | 199,078 | 4.41 | 7.00 | 36.26 | 4.9 | 65 | 0 | 230% |
| 3 | hyper-express | 167,283 | 5.40 | 8.00 | 21.38 | 6.1 | 79 | 0 | 193% |
| 4 | node-http | 86,461 | 11.05 | 22.00 | 16.41 | 11.6 | 111 | 0 | 100% |
| 5 | polka | 83,635 | 11.45 | 24.00 | 14.44 | 12.0 | 106 | 0 | 97% |
| 6 | fastify | 79,320 | 12.11 | 23.00 | 13.77 | 12.7 | 109 | 0 | 92% |
| 7 | h3 | 78,627 | 12.22 | 25.00 | 13.35 | 12.8 | 110 | 0 | 91% |
| 8 | hono | 72,277 | 13.33 | 27.00 | 11.44 | 13.9 | 112 | 0 | 84% |
| 9 | 0http | 68,973 | 14.00 | 28.00 | 11.91 | 14.8 | 105 | 0 | 80% |
| 10 | restify | 68,218 | 14.15 | 28.00 | 11.90 | 14.7 | 128 | 0 | 79% |
| 11 | koa | 61,031 | 15.91 | 31.00 | 10.53 | 16.5 | 125 | 0 | 71% |
| 12 | hapi | 55,733 | 17.46 | 34.00 | 12.12 | 18.3 | 140 | 0 | 64% |
| 13 | tinyhttp | 44,292 | 22.07 | 45.00 | 7.22 | 35.0 | 191 | 0 | 51% |
| 14 | express | 21,842 | 45.27 | 82.00 | 3.77 | 53.3 | 194 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 198,291 | 4.42 | 7.00 | 98.71 | 4.9 | 69 | 0 | 392% |
| 2 | uws | 169,235 | 5.25 | 8.00 | 77.78 | 6.1 | 67 | 0 | 334% |
| 3 | hyper-express | 97,688 | 9.72 | 15.00 | 43.32 | 10.9 | 100 | 0 | 193% |
| 4 | node-http | 50,614 | 19.29 | 44.00 | 25.63 | 20.0 | 109 | 0 | 100% |
| 5 | fastify | 47,698 | 20.46 | 44.00 | 23.34 | 21.4 | 111 | 0 | 94% |
| 6 | h3 | 47,652 | 20.48 | 47.00 | 23.13 | 21.3 | 116 | 0 | 94% |
| 7 | polka | 47,618 | 20.51 | 48.00 | 23.25 | 21.5 | 110 | 0 | 94% |
| 8 | 0http | 42,681 | 22.93 | 49.00 | 20.84 | 24.4 | 113 | 0 | 84% |
| 9 | hono | 42,631 | 22.95 | 52.00 | 20.21 | 24.1 | 112 | 0 | 84% |
| 10 | restify | 37,017 | 26.51 | 61.00 | 18.15 | 27.4 | 117 | 0 | 73% |
| 11 | koa | 34,295 | 28.65 | 64.00 | 16.75 | 29.8 | 115 | 0 | 68% |
| 12 | tinyhttp | 29,624 | 33.25 | 71.00 | 16.53 | 50.2 | 196 | 0 | 59% |
| 13 | hapi | 28,374 | 34.73 | 71.00 | 14.53 | 38.3 | 186 | 0 | 56% |
| 14 | express | 16,161 | 61.34 | 88.00 | 7.89 | 72.4 | 195 | 0 | 32% |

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
