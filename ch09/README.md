# Chapter 9 — Asynchronous I/O

## Differences from the printed book

The code in this directory differs from the listings in the book in three
files: `proxyAsync.zig`, `tcpProxy.zig` and `proxyBench.zig`. The change fixes
a hang reported in [issue #3](https://github.com/mactsouk/zigSP/issues/3).

The fix is applied on the `main` branch (Zig 0.17).

### The problem

Running the benchmark through the proxy could block forever with no output:

```bash
zig run proxyBench.zig -- --server 9000 --latency 50
zig run proxyAsync.zig -- 8080 127.0.0.1 9000
zig run proxyBench.zig -- --bench 127.0.0.1 8080 --conns 10 --bytes 4096
```

### The cause

The printed version starts both directions of the relay with `io.async()`:

```zig
var task_c2r = io.async(transferOneWay, .{ io, client, remote });
defer task_c2r.cancel(io);
var task_r2c = io.async(transferOneWay, .{ io, remote, client });
defer task_r2c.cancel(io);
```

`io.async()` only says that the result is not needed until `await()`. It is
allowed to call the function immediately, on the calling thread, and the
threaded `Io` implementation does exactly that once all its workers are busy
(the limit is the number of CPU cores minus one).

When that happens, the client-to-remote copy runs inline and blocks in its
read until the client closes the connection. The client never closes it,
because it is waiting for a reply, and the reply can only arrive through the
remote-to-client copy, which has not been started yet. The session is
deadlocked.

The fewer cores a machine has, the fewer connections it takes to trigger the
hang. `tcpProxy.zig` handles one session at a time, so it only hangs on
machines with one or two cores.

### The fix

A bidirectional relay needs both directions to really run at the same time, so
it must ask for that guarantee with `io.concurrent()`:

```zig
var task_c2r = try io.concurrent(transferOneWay, .{ io, client, remote });
defer task_c2r.cancel(io);
var task_r2c = try io.concurrent(transferOneWay, .{ io, remote, client });
defer task_r2c.cancel(io);
```

Unlike `io.async()`, `io.concurrent()` can fail with
`error.ConcurrencyUnavailable`, so the error has to be handled. `handleClient()`
in `proxyAsync.zig` returns `void`, so it logs the error and returns instead of
using `try`.

The same reasoning applies to `Io.Group`:

| File | Printed version | This repository |
|---|---|---|
| `proxyAsync.zig` | `io.async()` for both relay directions | `io.concurrent()` |
| `proxyAsync.zig` | `group.async()` for each session | `group.concurrent()` |
| `tcpProxy.zig` | `io.async()` for both relay directions | `io.concurrent()` |
| `proxyBench.zig` | `group.async()` for echo sessions and benchmark connections | `group.concurrent()` |

The `proxyBench.zig` change is not about a hang. With `group.async()` some of
the "concurrent" connections could run one after the other, which distorted
the measurements.

### Rule of thumb

- Use `io.async()` when the tasks are independent and the program is still
  correct if they run one after the other.
- Use `io.concurrent()` when one task cannot finish unless another one is
  running at the same time.
