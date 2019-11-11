# Running NetBricks

https://rust-unofficial.github.io/too-many-lists/fifth-layout.html

https://www.reddit.com/r/rust/comments/2muvqx/cloning_of_vectors_or_how_to_explicitly_copy_a/


## FFI safe
```sh
warning: `extern` block uses type `u128` which is not FFI-safe: 128-bit integers don't currently have a known stable ABI
    --> /home/jethros/dev/netbricks/target/release/build/e2d2-42204544dcf174cd/out/dpdk_bindings.rs:4133:18
```

### run netbricks on multi-core
```sh
Using master core 0
Name of this NF is recv
Cores we can use are: [2]
Cores for port are: {"0000:01:00.0": [2]}
Start with primary...
Failed to detect # of NUMA nodes from: /sys/devices/system/node/possible. Assuming a single-node system...
EAL: Detected 6 lcore(s)
EAL: Probing VFIO support...
Running on node 0
Devname: "0000:01:00.0"
```
### NUMA socket setup
```sh
EAL: PCI device 0000:01:00.0 on NUMA socket -1
EAL:   Invalid NUMA socket, default to 0
EAL:   probe driver: 8086:1583 net_i40e
Going to try and use port 0
Running on node 0
Receiving started
Running 1 pipelines
```
**dpdk mailing list** [warning "Invalid NUMA socket" is meaningless](http://mails.dpdk.org/archives/users/2017-December/002742.html)
### thread panic
```sh
1.00 OVERALL RX 0.00 TX 0.00 FLOWS 0
thread '<unnamed>' panicked at 'called `Option::unwrap()` on a `None` value', src/libcore/option.rs:345:21
note: Run with `RUST_BACKTRACE=1` environment variable to display a backtrace.
```

## The first byte in the payload is missing???