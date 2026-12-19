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
Run on 12/20/2026, 03:40:38 (Manila Time, UTC+8) · Intel(R) Xeon(R) 6975P-C (4 threads, 15 GB) · Linux 7.0.0-1021-aws (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | uws | 20.71.0 | 202,851 | 198,515 | 192,637 | 197,957 | 212% |
| 2 | **kidlat** | 2.6.0 | 173,462 | 172,352 | 211,805 | 185,006 | 198% |
| 3 | hyper-express | 7.0.2 | 240,003 | 225,082 | 107,506 | 179,747 | 192% |
| 4 | fastify | 5.12.7 | 117,275 | 116,109 | 61,997 | 94,511 | 101% |
| 5 | node-http | 22.24.0 | 113,611 | 114,355 | 62,798 | 93,442 | 100% |
| 6 | h3 | 2.0.2 | 113,539 | 108,118 | 61,616 | 91,113 | 98% |
| 7 | polka | 0.5.2 | 118,949 | 112,802 | 55,995 | 90,909 | 97% |
| 8 | hono | 4.13.13 | 115,744 | 111,798 | 56,484 | 90,078 | 96% |
| 9 | 0http | 5.2.0 | 99,370 | 99,488 | 55,011 | 81,625 | 87% |
| 10 | restify | 12.0.0 | 84,480 | 84,374 | 43,130 | 67,492 | 72% |
| 11 | koa | 3.2.1 | 81,544 | 79,717 | 39,900 | 63,773 | 68% |
| 12 | hapi | 21.4.10 | 76,106 | 74,013 | 32,884 | 57,003 | 61% |
| 13 | tinyhttp | 3.0.11 | 60,435 | 58,431 | 36,246 | 50,396 | 54% |
| 14 | express | 5.3.0 | 22,353 | 22,166 | 15,223 | 19,611 | 21% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 240,003 | 3.65 | 6.00 | 32.04 | 4.4 | 78 | 0 | 211% |
| 2 | uws | 202,851 | 4.38 | 7.00 | 30.37 | 4.5 | 57 | 0 | 179% |
| 3 | **kidlat** | 173,462 | 5.23 | 8.00 | 32.59 | 5.3 | 63 | 0 | 153% |
| 4 | polka | 118,949 | 7.96 | 12.00 | 21.21 | 8.5 | 99 | 0 | 105% |
| 5 | fastify | 117,275 | 8.02 | 13.00 | 21.03 | 8.6 | 108 | 0 | 103% |
| 6 | hono | 115,744 | 8.09 | 12.00 | 18.99 | 8.7 | 104 | 0 | 102% |
| 7 | node-http | 113,611 | 8.30 | 12.00 | 22.32 | 8.9 | 104 | 0 | 100% |
| 8 | h3 | 113,539 | 8.28 | 12.00 | 19.92 | 8.9 | 107 | 0 | 100% |
| 9 | 0http | 99,370 | 9.59 | 20.00 | 17.72 | 14.1 | 151 | 0 | 87% |
| 10 | restify | 84,480 | 11.31 | 22.00 | 15.23 | 11.9 | 114 | 0 | 74% |
| 11 | koa | 81,544 | 11.81 | 23.00 | 14.54 | 12.4 | 117 | 0 | 72% |
| 12 | hapi | 76,106 | 12.74 | 23.00 | 16.98 | 13.4 | 117 | 0 | 67% |
| 13 | tinyhttp | 60,435 | 16.04 | 30.00 | 10.20 | 26.3 | 168 | 0 | 53% |
| 14 | express | 22,353 | 44.22 | 84.00 | 3.99 | 52.1 | 188 | 0 | 20% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 225,082 | 4.04 | 6.00 | 28.77 | 4.7 | 78 | 0 | 197% |
| 2 | uws | 198,515 | 4.49 | 7.00 | 28.59 | 4.5 | 59 | 0 | 174% |
| 3 | **kidlat** | 172,352 | 5.25 | 8.00 | 31.40 | 5.3 | 64 | 0 | 151% |
| 4 | fastify | 116,109 | 8.08 | 12.00 | 20.15 | 8.7 | 113 | 0 | 102% |
| 5 | node-http | 114,355 | 8.26 | 13.00 | 21.70 | 8.8 | 110 | 0 | 100% |
| 6 | polka | 112,802 | 8.35 | 13.00 | 19.47 | 8.9 | 104 | 0 | 99% |
| 7 | hono | 111,798 | 8.47 | 13.00 | 17.70 | 9.0 | 109 | 0 | 98% |
| 8 | h3 | 108,118 | 8.78 | 15.00 | 18.35 | 9.3 | 111 | 0 | 95% |
| 9 | 0http | 99,488 | 9.56 | 20.00 | 17.17 | 13.7 | 152 | 0 | 87% |
| 10 | restify | 84,374 | 11.35 | 19.00 | 14.72 | 11.9 | 124 | 0 | 74% |
| 11 | koa | 79,717 | 12.12 | 23.00 | 13.76 | 12.6 | 126 | 0 | 70% |
| 12 | hapi | 74,013 | 13.01 | 24.00 | 16.09 | 13.7 | 155 | 0 | 65% |
| 13 | tinyhttp | 58,431 | 16.62 | 31.00 | 9.53 | 27.5 | 174 | 0 | 51% |
| 14 | express | 22,166 | 44.59 | 85.00 | 3.83 | 52.2 | 188 | 0 | 19% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 211,805 | 4.17 | 7.00 | 105.44 | 4.6 | 67 | 0 | 337% |
| 2 | uws | 192,637 | 4.70 | 7.00 | 88.55 | 5.5 | 67 | 0 | 307% |
| 3 | hyper-express | 107,506 | 8.88 | 12.00 | 47.67 | 9.8 | 99 | 0 | 171% |
| 4 | node-http | 62,798 | 15.39 | 36.00 | 31.80 | 16.3 | 111 | 0 | 100% |
| 5 | fastify | 61,997 | 15.64 | 37.00 | 30.33 | 16.5 | 113 | 0 | 99% |
| 6 | h3 | 61,616 | 15.76 | 36.00 | 29.91 | 16.6 | 114 | 0 | 98% |
| 7 | hono | 56,484 | 17.18 | 40.00 | 26.77 | 18.1 | 115 | 0 | 90% |
| 8 | polka | 55,995 | 17.37 | 40.00 | 27.34 | 18.5 | 99 | 0 | 89% |
| 9 | 0http | 55,011 | 17.69 | 37.00 | 26.86 | 25.0 | 168 | 0 | 88% |
| 10 | restify | 43,130 | 22.71 | 49.00 | 21.14 | 23.7 | 116 | 0 | 69% |
| 11 | koa | 39,900 | 24.55 | 54.00 | 19.48 | 25.8 | 123 | 0 | 64% |
| 12 | tinyhttp | 36,246 | 27.09 | 59.00 | 20.22 | 42.5 | 192 | 0 | 58% |
| 13 | hapi | 32,884 | 29.90 | 63.00 | 16.84 | 31.0 | 155 | 0 | 52% |
| 14 | express | 15,223 | 65.14 | 84.00 | 7.43 | 75.7 | 190 | 0 | 24% |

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
