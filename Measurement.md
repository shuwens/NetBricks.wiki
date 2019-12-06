## Instrumentation and measurement

### for measuring latency

#### m-better-w-groupby
[src/nf.rs](https://github.com/jethrosun/NetBricks/blob/m-better-w-groupby/test/tls-validator/src/nf.rs)


#### m-verify-order-1
[src/nf.rs](https://github.com/jethrosun/NetBricks/blob/m-verify-order-1/test/tls-validator/src/nf.rs)

#### m-verify-order-1-w-pc
[src/nf.rs](https://github.com/jethrosun/NetBricks/blob/m-verify-order-1-w-pc/test/tls-validator/src/nf.rs)


#### m-verify-order-2
[src/nf.rs](https://github.com/jethrosun/NetBricks/blob/m-verify-order-2/test/tls-validator/src/nf.rs)

#### m-verify-order-excessive
[src/nf.rs](https://github.com/jethrosun/NetBricks/blob/m-verify-order-excessive/test/tls-validator/src/nf.rs)

## Using eBPF to measure disk io and network latency

### Disk

**tools/biotop**: Top for disks: Summarize block device I/O by process. Examples.

### Network IO

**tools/tcptop**: Summarize TCP send/recv throughput by host. Top for TCP. Examples.

tools/tcpdrop: Trace kernel-based TCP packet drops with details. Examples.

tools/tcplife: Trace TCP sessions and summarize lifespan. Examples.

tools/tcpstates: Trace TCP session state changes with durations. Examples.

tools/tcpsubnet: Summarize and aggregate TCP send by subnet. Examples.

tools/tcptracer: Trace TCP established connections (connect(), accept(), close()). Examples.


## Measuring elapsed time

[std::time](https://doc.rust-lang.org/std/time/struct.SystemTime.html)

https://docs.rs/chrono/0.4.9/chrono/

https://doc.rust-lang.org/beta/std/time/struct.Instant.html

https://docs.rs/time/0.1.42/time/
