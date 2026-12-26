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
Run on 12/26/2026, 10:51:04 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 104,822 | 101,190 | 111,022 | 105,601 | 321% |
| 2 | uws | 20.71.0 | 105,232 | 110,014 | 90,680 | 101,633 | 309% |
| 3 | hyper-express | 7.0.2 | 105,390 | 99,099 | 43,886 | 77,102 | 234% |
| 4 | 0http | 5.2.0 | 44,550 | 43,051 | 19,414 | 33,392 | 101% |
| 5 | node-http | 22.24.0 | 44,146 | 44,481 | 18,174 | 32,924 | 100% |
| 6 | fastify | 5.12.7 | 42,119 | 42,173 | 17,615 | 31,511 | 96% |
| 7 | polka | 0.5.2 | 43,397 | 41,634 | 15,361 | 30,276 | 92% |
| 8 | hono | 4.13.13 | 41,890 | 40,832 | 15,952 | 30,105 | 91% |
| 9 | h3 | 2.0.2 | 41,577 | 38,726 | 16,679 | 29,946 | 91% |
| 10 | restify | 12.0.0 | 30,950 | 30,586 | 11,652 | 22,260 | 68% |
| 11 | koa | 3.2.1 | 30,448 | 30,237 | 10,825 | 21,520 | 65% |
| 12 | hapi | 21.4.10 | 31,291 | 30,074 | 9,341 | 20,638 | 63% |
| 13 | tinyhttp | 3.0.11 | 23,699 | 23,346 | 12,066 | 18,829 | 57% |
| 14 | express | 5.3.0 | 11,235 | 11,040 | 5,936 | 9,030 | 27% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 105,390 | 9.01 | 17.00 | 14.07 | 9.6 | 70 | 0 | 239% |
| 2 | uws | 105,232 | 9.16 | 15.00 | 15.76 | 8.7 | 57 | 0 | 238% |
| 3 | **kidlat** | 104,822 | 9.11 | 13.00 | 19.69 | 9.3 | 63 | 0 | 237% |
| 4 | 0http | 44,550 | 21.95 | 53.00 | 7.94 | 28.2 | 145 | 0 | 101% |
| 5 | node-http | 44,146 | 22.14 | 37.00 | 8.67 | 22.8 | 105 | 0 | 100% |
| 6 | polka | 43,397 | 22.55 | 49.00 | 7.74 | 23.2 | 97 | 0 | 98% |
| 7 | fastify | 42,119 | 23.24 | 42.00 | 7.55 | 23.9 | 107 | 0 | 95% |
| 8 | hono | 41,890 | 23.38 | 47.00 | 6.87 | 24.0 | 105 | 0 | 95% |
| 9 | h3 | 41,577 | 23.57 | 44.00 | 7.30 | 24.2 | 107 | 0 | 94% |
| 10 | hapi | 31,291 | 31.45 | 61.00 | 6.98 | 32.4 | 121 | 0 | 71% |
| 11 | restify | 30,950 | 31.80 | 62.00 | 5.58 | 32.5 | 113 | 0 | 70% |
| 12 | koa | 30,448 | 32.34 | 65.00 | 5.43 | 33.0 | 116 | 0 | 69% |
| 13 | tinyhttp | 23,699 | 41.68 | 86.00 | 4.00 | 56.0 | 171 | 0 | 54% |
| 14 | express | 11,235 | 88.39 | 133.00 | 2.00 | 100.4 | 154 | 0 | 25% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | uws | 110,014 | 8.63 | 15.00 | 15.84 | 8.5 | 57 | 0 | 247% |
| 2 | **kidlat** | 101,190 | 9.38 | 16.00 | 18.43 | 9.5 | 63 | 0 | 227% |
| 3 | hyper-express | 99,099 | 9.51 | 18.00 | 12.66 | 10.3 | 78 | 0 | 223% |
| 4 | node-http | 44,481 | 21.97 | 34.00 | 8.44 | 22.5 | 109 | 0 | 100% |
| 5 | 0http | 43,051 | 22.73 | 52.00 | 7.43 | 29.2 | 145 | 0 | 97% |
| 6 | fastify | 42,173 | 23.20 | 43.00 | 7.32 | 23.8 | 112 | 0 | 95% |
| 7 | polka | 41,634 | 23.53 | 43.00 | 7.19 | 24.1 | 103 | 0 | 94% |
| 8 | hono | 40,832 | 23.98 | 42.00 | 6.46 | 24.6 | 110 | 0 | 92% |
| 9 | h3 | 38,726 | 25.32 | 46.00 | 6.57 | 25.9 | 112 | 0 | 87% |
| 10 | restify | 30,586 | 32.19 | 62.00 | 5.34 | 32.9 | 124 | 0 | 69% |
| 11 | koa | 30,237 | 32.58 | 63.00 | 5.22 | 33.2 | 125 | 0 | 68% |
| 12 | hapi | 30,074 | 32.74 | 63.00 | 6.54 | 33.5 | 144 | 0 | 68% |
| 13 | tinyhttp | 23,346 | 42.31 | 82.00 | 3.81 | 56.7 | 173 | 0 | 52% |
| 14 | express | 11,040 | 89.97 | 130.00 | 1.91 | 100.6 | 160 | 0 | 25% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 111,022 | 8.45 | 13.00 | 55.27 | 8.9 | 68 | 0 | 611% |
| 2 | uws | 90,680 | 10.41 | 19.00 | 41.69 | 11.3 | 67 | 0 | 499% |
| 3 | hyper-express | 43,886 | 22.28 | 36.00 | 19.46 | 23.2 | 99 | 0 | 241% |
| 4 | 0http | 19,414 | 50.98 | 105.00 | 9.48 | 62.1 | 165 | 0 | 107% |
| 5 | node-http | 18,174 | 54.50 | 77.00 | 9.20 | 55.6 | 107 | 0 | 100% |
| 6 | fastify | 17,615 | 56.24 | 80.00 | 8.62 | 57.4 | 109 | 0 | 97% |
| 7 | h3 | 16,679 | 59.42 | 91.00 | 8.10 | 60.6 | 105 | 0 | 92% |
| 8 | hono | 15,952 | 62.16 | 99.00 | 7.56 | 63.5 | 111 | 0 | 88% |
| 9 | polka | 15,361 | 64.55 | 91.00 | 7.50 | 66.0 | 100 | 0 | 85% |
| 10 | tinyhttp | 12,066 | 82.31 | 115.00 | 6.73 | 100.2 | 177 | 0 | 66% |
| 11 | restify | 11,652 | 85.22 | 122.00 | 5.71 | 87.1 | 112 | 0 | 64% |
| 12 | koa | 10,825 | 91.79 | 130.00 | 5.29 | 93.7 | 118 | 0 | 60% |
| 13 | hapi | 9,341 | 106.41 | 145.00 | 4.78 | 107.9 | 150 | 0 | 51% |
| 14 | express | 5,936 | 167.59 | 211.00 | 2.90 | 184.2 | 161 | 0 | 33% |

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
