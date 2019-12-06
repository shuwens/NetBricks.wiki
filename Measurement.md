## Instrumentation and measurement

### for measuring latency

#### m-better-w-groupby
[src/nf.rs](https://github.com/jethrosun/NetBricks/blob/m-better-w-groupby/test/tls-validator/src/nf.rs)

```
pkt count 1100
# of start ts: 12791, # of stop ts: 1000
start to reset: avg processing time is 3.562315ms

Pkt counters

1
1
pkt counter 1: 12791
pkt counter 2: 0
pkt counter 6: 1000
30.01 OVERALL RX 3413135.87 TX 3412570.66
```

#### m-verify-order-1
[src/nf.rs](https://github.com/jethrosun/NetBricks/blob/m-verify-order-1/test/tls-validator/src/nf.rs)

#### m-verify-order-1-w-pc
[src/nf.rs](https://github.com/jethrosun/NetBricks/blob/m-verify-order-1-w-pc/test/tls-validator/src/nf.rs)

```sh

After meta: Measurement started
NUM_TO_IGNORE: 10000000, pkt_count: 10000000

After tcph Measurement started
NUM_TO_IGNORE: 10000000, pkt_count: 10000000

Actual processing Measurement started
NUM_TO_IGNORE: 10000000, pkt_count: 10000000
pkt count 11000000
# of start ts: 1000019, # of stop ts: 999999
start to transform after meta: avg processing time is 1.461µs
pkt count 11000000
# of start ts: 1000019, # of stop ts: 999999
start t0 after tcph: avg processing time is 2.79µs
pkt count 11000000
# of start ts: 1000019, # of stop ts: 999999
start to after actural processing: avg processing time is 7.48µs

Pkt counters

pkt counter 1: 1001824
pkt counter 2: 1001824
pkt counter 3: 1000019
pkt counter 4: 1000019
pkt counter 5: 1000019
pkt counter 6: 1000000
```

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
