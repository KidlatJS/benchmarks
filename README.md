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
Run on 12/17/2026, 17:30:55 (Manila Time, UTC+8) · AMD EPYC 9V45 96-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1020-azure (x64) · Node v22.23.5

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 206,566 | 203,469 | 199,856 | 203,279 | 283% |
| 2 | uws | 20.71.0 | 215,520 | 210,195 | 171,485 | 198,052 | 275% |
| 3 | hyper-express | 7.0.2 | 190,029 | 178,941 | 107,104 | 153,855 | 214% |
| 4 | fastify | 5.12.7 | 87,227 | 86,795 | 52,221 | 73,395 | 102% |
| 5 | node-http | 22.23.5 | 86,962 | 85,728 | 49,953 | 71,945 | 100% |
| 6 | polka | 0.5.2 | 86,282 | 83,970 | 47,346 | 70,001 | 97% |
| 7 | h3 | 2.0.2 | 84,586 | 81,406 | 49,756 | 69,973 | 97% |
| 8 | hono | 4.13.13 | 80,378 | 79,530 | 47,090 | 67,019 | 93% |
| 9 | 0http | 5.2.0 | 72,843 | 72,294 | 43,487 | 61,181 | 85% |
| 10 | restify | 12.0.0 | 70,327 | 70,115 | 39,002 | 57,722 | 80% |
| 11 | koa | 3.2.1 | 64,039 | 65,030 | 37,134 | 53,676 | 75% |
| 12 | hapi | 21.4.10 | 65,601 | 64,125 | 31,242 | 50,842 | 71% |
| 13 | tinyhttp | 3.0.11 | 50,891 | 50,911 | 32,912 | 44,015 | 61% |
| 14 | express | 5.3.0 | 22,668 | 22,127 | 16,138 | 20,078 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 215,520 | 4.08 | 6.00 | 32.27 | 4.5 | 58 | 0 | 248% |
| 2 | **kidlat** | 206,566 | 4.16 | 7.00 | 38.81 | 4.7 | 62 | 0 | 238% |
| 3 | hyper-express | 190,029 | 5.01 | 7.00 | 25.37 | 5.4 | 79 | 0 | 219% |
| 4 | fastify | 87,227 | 10.95 | 21.00 | 15.64 | 11.5 | 105 | 0 | 100% |
| 5 | node-http | 86,962 | 10.99 | 22.00 | 17.08 | 11.6 | 103 | 0 | 100% |
| 6 | polka | 86,282 | 11.08 | 22.00 | 15.39 | 11.6 | 102 | 0 | 99% |
| 7 | h3 | 84,586 | 11.33 | 22.00 | 14.84 | 11.9 | 109 | 0 | 97% |
| 8 | hono | 80,378 | 11.93 | 25.00 | 13.18 | 12.5 | 103 | 0 | 92% |
| 9 | 0http | 72,843 | 13.23 | 28.00 | 12.99 | 17.7 | 152 | 0 | 84% |
| 10 | restify | 70,327 | 13.69 | 27.00 | 12.68 | 14.3 | 118 | 0 | 81% |
| 11 | hapi | 65,601 | 14.74 | 29.00 | 14.64 | 15.5 | 126 | 0 | 75% |
| 12 | koa | 64,039 | 15.12 | 30.00 | 11.42 | 15.7 | 120 | 0 | 74% |
| 13 | tinyhttp | 50,891 | 19.16 | 39.00 | 8.59 | 30.5 | 197 | 0 | 59% |
| 14 | express | 22,668 | 43.60 | 81.00 | 4.04 | 51.6 | 194 | 0 | 26% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 210,195 | 4.14 | 7.00 | 30.27 | 4.6 | 60 | 0 | 245% |
| 2 | **kidlat** | 203,469 | 4.23 | 7.00 | 37.06 | 4.8 | 63 | 0 | 237% |
| 3 | hyper-express | 178,941 | 5.15 | 7.00 | 22.87 | 5.7 | 79 | 0 | 209% |
| 4 | fastify | 86,795 | 11.00 | 22.00 | 15.06 | 11.6 | 111 | 0 | 101% |
| 5 | node-http | 85,728 | 11.15 | 23.00 | 16.27 | 11.7 | 108 | 0 | 100% |
| 6 | polka | 83,970 | 11.42 | 22.00 | 14.49 | 12.0 | 108 | 0 | 98% |
| 7 | h3 | 81,406 | 11.79 | 24.00 | 13.82 | 12.3 | 113 | 0 | 95% |
| 8 | hono | 79,530 | 12.07 | 25.00 | 12.59 | 12.6 | 107 | 0 | 93% |
| 9 | 0http | 72,294 | 13.34 | 27.00 | 12.48 | 17.8 | 152 | 0 | 84% |
| 10 | restify | 70,115 | 13.73 | 26.00 | 12.24 | 14.3 | 129 | 0 | 82% |
| 11 | koa | 65,030 | 14.91 | 30.00 | 11.22 | 15.5 | 129 | 0 | 76% |
| 12 | hapi | 64,125 | 15.11 | 30.00 | 13.94 | 15.8 | 137 | 0 | 75% |
| 13 | tinyhttp | 50,911 | 19.15 | 39.00 | 8.30 | 30.6 | 197 | 0 | 59% |
| 14 | express | 22,127 | 44.67 | 82.00 | 3.82 | 52.7 | 195 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 199,856 | 4.37 | 7.00 | 99.50 | 4.9 | 68 | 0 | 400% |
| 2 | uws | 171,485 | 5.28 | 8.00 | 78.83 | 6.0 | 68 | 0 | 343% |
| 3 | hyper-express | 107,104 | 8.75 | 12.00 | 47.50 | 9.6 | 101 | 0 | 214% |
| 4 | fastify | 52,221 | 18.71 | 41.00 | 25.55 | 19.4 | 114 | 0 | 105% |
| 5 | node-http | 49,953 | 19.51 | 43.00 | 25.30 | 20.4 | 111 | 0 | 100% |
| 6 | h3 | 49,756 | 19.59 | 44.00 | 24.15 | 20.3 | 117 | 0 | 100% |
| 7 | polka | 47,346 | 20.64 | 47.00 | 23.12 | 21.6 | 110 | 0 | 95% |
| 8 | hono | 47,090 | 20.74 | 48.00 | 22.32 | 21.6 | 104 | 0 | 94% |
| 9 | 0http | 43,487 | 22.49 | 48.00 | 21.23 | 30.7 | 176 | 0 | 87% |
| 10 | restify | 39,002 | 25.11 | 57.00 | 19.12 | 26.0 | 114 | 0 | 78% |
| 11 | koa | 37,134 | 26.37 | 59.00 | 18.13 | 27.4 | 126 | 0 | 74% |
| 12 | tinyhttp | 32,912 | 29.89 | 66.00 | 18.36 | 43.8 | 206 | 0 | 66% |
| 13 | hapi | 31,242 | 31.52 | 68.00 | 16.00 | 32.5 | 138 | 0 | 63% |
| 14 | express | 16,138 | 61.43 | 87.00 | 7.88 | 72.3 | 196 | 0 | 32% |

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
