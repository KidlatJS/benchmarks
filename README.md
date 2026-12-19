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
Run on 12/19/2026, 18:35:08 (Manila Time, UTC+8) · AMD EPYC 7763 64-Core Processor (4 threads, 16 GB) · Linux 7.0.0-1024-azure (x64) · Node v22.24.0

autocannon: 100 connections, pipelining 10, 40 s per test after a 5 s warm-up, 1 round(s) in random order (median reported).

### Summary (requests/second, higher is better)

| # | Framework | Version | GET / → JSON | GET /user/:id → route parameter | POST /echo → parse and echo JSON body | Geo. mean | vs node:http |
| --: | :-- | :-- | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 2.6.0 | 98,371 | 93,624 | 104,611 | 98,767 | 312% |
| 2 | uws | 20.71.0 | 98,250 | 95,648 | 84,995 | 92,783 | 293% |
| 3 | hyper-express | 7.0.2 | 109,904 | 103,374 | 44,643 | 79,749 | 252% |
| 4 | 0http | 5.2.0 | 43,574 | 43,754 | 19,762 | 33,524 | 106% |
| 5 | node-http | 22.24.0 | 41,418 | 42,304 | 18,057 | 31,628 | 100% |
| 6 | fastify | 5.12.7 | 41,388 | 41,171 | 16,920 | 30,663 | 97% |
| 7 | h3 | 2.0.2 | 42,488 | 39,546 | 16,798 | 30,447 | 96% |
| 8 | polka | 0.5.2 | 44,766 | 40,994 | 15,031 | 30,215 | 96% |
| 9 | hono | 4.13.13 | 41,814 | 38,883 | 16,097 | 29,690 | 94% |
| 10 | restify | 12.0.0 | 30,950 | 30,645 | 11,935 | 22,453 | 71% |
| 11 | koa | 3.2.1 | 29,378 | 29,508 | 10,517 | 20,891 | 66% |
| 12 | hapi | 21.4.10 | 31,242 | 29,234 | 9,099 | 20,255 | 64% |
| 13 | tinyhttp | 3.0.11 | 22,768 | 21,921 | 11,410 | 17,858 | 56% |
| 14 | express | 5.3.0 | 10,980 | 10,938 | 6,002 | 8,966 | 28% |

### GET / → JSON

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 109,904 | 8.48 | 15.00 | 14.67 | 9.3 | 70 | 0 | 265% |
| 2 | **kidlat** | 98,371 | 9.75 | 14.00 | 18.48 | 9.6 | 63 | 0 | 238% |
| 3 | uws | 98,250 | 9.67 | 17.00 | 14.71 | 9.1 | 57 | 0 | 237% |
| 4 | polka | 44,766 | 21.86 | 38.00 | 7.98 | 22.5 | 98 | 0 | 108% |
| 5 | 0http | 43,574 | 22.45 | 53.00 | 7.77 | 29.1 | 144 | 0 | 105% |
| 6 | h3 | 42,488 | 23.03 | 43.00 | 7.46 | 23.7 | 107 | 0 | 103% |
| 7 | hono | 41,814 | 23.41 | 50.00 | 6.86 | 24.1 | 107 | 0 | 101% |
| 8 | node-http | 41,418 | 23.64 | 43.00 | 8.14 | 24.3 | 102 | 0 | 100% |
| 9 | fastify | 41,388 | 23.66 | 54.00 | 7.42 | 24.3 | 106 | 0 | 100% |
| 10 | hapi | 31,242 | 31.50 | 61.00 | 6.97 | 32.4 | 120 | 0 | 75% |
| 11 | restify | 30,950 | 31.81 | 63.00 | 5.58 | 32.6 | 112 | 0 | 75% |
| 12 | koa | 29,378 | 33.53 | 64.00 | 5.24 | 34.3 | 118 | 0 | 71% |
| 13 | tinyhttp | 22,768 | 43.41 | 88.00 | 3.84 | 60.8 | 175 | 0 | 55% |
| 14 | express | 10,980 | 90.49 | 125.00 | 1.96 | 103.9 | 139 | 0 | 27% |

### GET /user/:id → route parameter

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | hyper-express | 103,374 | 9.30 | 16.00 | 13.21 | 9.8 | 78 | 0 | 244% |
| 2 | uws | 95,648 | 9.95 | 15.00 | 13.77 | 9.3 | 57 | 0 | 226% |
| 3 | **kidlat** | 93,624 | 10.19 | 14.00 | 17.05 | 9.9 | 63 | 0 | 221% |
| 4 | 0http | 43,754 | 22.36 | 55.00 | 7.55 | 28.7 | 145 | 0 | 103% |
| 5 | node-http | 42,304 | 23.13 | 40.00 | 8.03 | 23.7 | 107 | 0 | 100% |
| 6 | fastify | 41,171 | 23.78 | 43.00 | 7.15 | 24.4 | 111 | 0 | 97% |
| 7 | polka | 40,994 | 23.89 | 47.00 | 7.08 | 24.5 | 104 | 0 | 97% |
| 8 | h3 | 39,546 | 24.78 | 48.00 | 6.71 | 25.4 | 112 | 0 | 93% |
| 9 | hono | 38,883 | 25.22 | 53.00 | 6.16 | 25.8 | 111 | 0 | 92% |
| 10 | restify | 30,645 | 32.13 | 71.00 | 5.35 | 32.8 | 123 | 0 | 72% |
| 11 | koa | 29,508 | 33.38 | 62.00 | 5.09 | 34.1 | 127 | 0 | 70% |
| 12 | hapi | 29,234 | 33.70 | 63.00 | 6.36 | 34.6 | 141 | 0 | 69% |
| 13 | tinyhttp | 21,921 | 45.11 | 88.00 | 3.57 | 63.1 | 174 | 0 | 52% |
| 14 | express | 10,938 | 90.84 | 123.00 | 1.89 | 103.1 | 155 | 0 | 26% |

### POST /echo → parse and echo JSON body

| # | Framework | Req/s | Latency avg (ms) | Latency p99 (ms) | Throughput (MB/s) | CPU / req (µs) | RSS (MB) | Errors | vs node:http |
| --: | :-- | --: | --: | --: | --: | --: | --: | --: | --: |
| 1 | **kidlat** | 104,611 | 9.08 | 16.00 | 52.08 | 9.4 | 69 | 0 | 579% |
| 2 | uws | 84,995 | 11.31 | 21.00 | 39.07 | 12.1 | 67 | 0 | 471% |
| 3 | hyper-express | 44,643 | 21.87 | 36.00 | 19.80 | 22.9 | 99 | 0 | 247% |
| 4 | 0http | 19,762 | 50.08 | 105.00 | 9.65 | 61.8 | 166 | 0 | 109% |
| 5 | node-http | 18,057 | 54.85 | 80.00 | 9.14 | 56.1 | 108 | 0 | 100% |
| 6 | fastify | 16,920 | 58.57 | 85.00 | 8.28 | 60.0 | 109 | 0 | 94% |
| 7 | h3 | 16,798 | 59.00 | 87.00 | 8.15 | 60.4 | 110 | 0 | 93% |
| 8 | hono | 16,097 | 61.59 | 93.00 | 7.63 | 63.0 | 112 | 0 | 89% |
| 9 | polka | 15,031 | 65.99 | 103.00 | 7.34 | 67.6 | 97 | 0 | 83% |
| 10 | restify | 11,935 | 83.22 | 162.00 | 5.85 | 85.1 | 112 | 0 | 66% |
| 11 | tinyhttp | 11,410 | 87.03 | 123.00 | 6.37 | 109.0 | 178 | 0 | 63% |
| 12 | koa | 10,517 | 94.49 | 133.00 | 5.14 | 96.7 | 119 | 0 | 58% |
| 13 | hapi | 9,099 | 109.28 | 148.00 | 4.66 | 111.0 | 146 | 0 | 50% |
| 14 | express | 6,002 | 165.80 | 212.00 | 2.93 | 184.0 | 157 | 0 | 33% |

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
