# rust-vs-node-benchmark

Head-to-head speed benchmark: the same simple REST API service implemented
twice — in **Rust (axum)** and in **Node.js (built-in `http`, zero
dependencies)** — measured with a small zero-dependency benchmark client.

## What the service does

Both implementations expose the same four endpoints on their own port
(Node: 3000, Rust: 3001):

| Method | Path            | Description                          |
| ------ | --------------- | ------------------------------------ |
| GET    | `/health`       | Returns `{ "status": "ok" }`         |
| GET    | `/json`         | Returns a fixed ~1 KB JSON payload   |
| GET    | `/compute?n=30` | Returns `fib(n)` (CPU-bound work)    |
| POST   | `/echo`         | Returns the request body unchanged   |

## Layout

```
node-service/   The Node.js service (plain http, no dependencies, tested)
rust-service/   The Rust service (axum + tokio, tested)
bench/          The benchmark client and runner script
docs/           Measured results
```

## Run it

Node service:

```bash
cd node-service
npm test          # runs the test suite (node:test)
npm start         # serves on http://localhost:3000
```

Rust service:

```bash
cd rust-service
cargo test
cargo run --release   # serves on http://localhost:3001
```

Benchmark both, back to back (builds the Rust release binary, starts both
services, measures every endpoint, and prints JSON reports):

```bash
bash bench/run.sh            # defaults: 20000 requests, 50 workers
bash bench/run.sh 50000 100  # custom load
```

Or measure one target by hand:

```bash
node bench/bench.js --url http://localhost:3000/json --requests 20000 --workers 50
```

## Results

Measured with [oha](https://github.com/hatoo/oha), 50 connections, 10 s per endpoint, on an i7-13700H ([full numbers and caveats](docs/RESULTS.md)):

| Endpoint | Node.js req/s | Rust req/s | Rust p99 vs Node p99 |
|---|---:|---:|---:|
| GET /health | 52,514 | **164,925** | 0.94 ms vs 1.90 ms |
| GET /json | 50,026 | **139,764** | 1.07 ms vs 1.92 ms |
| GET /compute?n=30 | 50,935 | **115,664** | 1.12 ms vs 1.89 ms |
| POST /echo | 44,182 | **148,643** | 1.06 ms vs 2.19 ms |

Rust serves 2.3x to 3.4x the requests. Part of that gap is cores: Node runs as one process, and tokio uses every core. The bundled JS client saturates around 15k req/s, so use a native load generator to measure the servers; [RESULTS.md](docs/RESULTS.md) explains this.

## Notes

- The Node service deliberately uses the built-in `http` module so the
  comparison has no framework-versus-framework noise.
- Both Fibonacci implementations are iterative and capped at n = 90 (the
  largest result that fits in a u64 / a safe JS integer range for the
  tested values).
- The benchmark client uses keep-alive connections, so it measures server
  throughput rather than connection setup cost.
