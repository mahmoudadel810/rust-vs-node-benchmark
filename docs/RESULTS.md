# Benchmark results

Measured 2026-12-11. Both services ran on the same machine in the same session, one after the other.

## Environment

- CPU: 13th Gen Intel Core i7-13700H (20 logical cores), Ubuntu, laptop on mains power
- Node.js v22.23.4 (built-in `http`, one process)
- Rust 1.100.0, `cargo build --release` (axum on the multi-threaded tokio runtime)
- Load generator: [oha](https://github.com/hatoo/oha) 1.17, 50 concurrent keep-alive connections, **10 seconds per endpoint**

## Results

| Endpoint | Service | Requests/sec | Avg | p50 | p95 | p99 |
|---|---|---:|---:|---:|---:|---:|
| GET /health | Node.js | 52,514 | 0.95 ms | 0.89 ms | 1.13 ms | 1.90 ms |
| | **Rust** | **164,925** | 0.30 ms | 0.25 ms | 0.66 ms | 0.94 ms |
| GET /json | Node.js | 50,026 | 1.00 ms | 0.96 ms | 1.20 ms | 1.92 ms |
| | **Rust** | **139,764** | 0.35 ms | 0.31 ms | 0.74 ms | 1.07 ms |
| GET /compute?n=30 | Node.js | 50,935 | 0.98 ms | 0.94 ms | 1.19 ms | 1.89 ms |
| | **Rust** | **115,664** | 0.43 ms | 0.39 ms | 0.81 ms | 1.12 ms |
| POST /echo | Node.js | 44,182 | 1.13 ms | 1.08 ms | 1.43 ms | 2.19 ms |
| | **Rust** | **148,643** | 0.33 ms | 0.28 ms | 0.72 ms | 1.06 ms |

Every response in every run was `200`. Rust served **2.3x to 3.4x** the requests at roughly a third of the latency.

## How to read this fairly

- **Cores.** The Node service is one process on one core; tokio spreads the Rust service over all 20. Part of the gap is that difference, not the language. Running Node with `node:cluster` (one worker per core) would narrow it, and would be the next experiment.
- **`/compute?n=30` is light.** Iterative Fibonacci of 30 is a few dozen additions, so this endpoint mostly measures framework overhead, not heavy CPU work.
- **The load generator matters.** The repository's own zero-dependency client (`bench/bench.js`) is a single Node.js process. With it, both services top out around 13,000 to 15,000 requests/sec on this machine, because the client saturates first:

  | `bash bench/run.sh 10000 50` | Node.js | Rust |
  |---|---:|---:|
  | GET /health | 10,086 req/s | 13,034 req/s |
  | GET /json | 13,512 req/s | 15,286 req/s |
  | GET /compute?n=30 | 13,738 req/s | 14,486 req/s |

  Use it for a quick check with no dependencies. Use a native load generator such as oha or wrk to measure the servers themselves.

## Reproduce

```bash
cargo install oha --locked
cd rust-service && cargo build --release && cd ..
(cd node-service && PORT=3000 node server.js) &
./rust-service/target/release/rust-service &
oha -z 10s -c 50 --no-tui http://localhost:3000/json
oha -z 10s -c 50 --no-tui http://localhost:3001/json
oha -z 10s -c 50 --no-tui -m POST -T application/json -d '{"hello":"world"}' http://localhost:3001/echo
```
