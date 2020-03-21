

### FFI safe
```sh
warning: `extern` block uses type `u128` which is not FFI-safe: 128-bit integers don't currently have a known stable ABI
    --> /home/jethros/dev/netbricks/target/release/build/e2d2-42204544dcf174cd/out/dpdk_bindings.rs:4133:18
```

## Running NetBricks

https://rust-unofficial.github.io/too-many-lists/fifth-layout.html

https://www.reddit.com/r/rust/comments/2muvqx/cloning_of_vectors_or_how_to_explicitly_copy_a/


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

## Issue 1: alloc::Opaque issue
**Description:** `std::alloc` has changed and `alloc::Opaque` no longer exists
```bash
error[E0432]: unresolved import `std::alloc::Opaque`
 --> framework/src/allocators/cache_aligned.rs:1:47
  |
1 | use std::alloc::{self, Alloc, Global, Layout, Opaque};
  |                                               ^^^^^^ no `Opaque` in `alloc`

```

The `Opaque` was firstly discussed ([here](https://github.com/rust-lang/rust/issues/32838#issuecomment-392935110))in Allocator trait, but was later removed during a GlobalAllocator discussion ([here](https://github.com/rust-lang/rust/issues/49668#issuecomment-393263510))

**Solution:** use `u8` instead.

## Issue 2: packed type
**Description:** struct DirectoryHeader are defined as packed type, however the struct contains align type implicitly which is causing the Rust compiler to throw out an error.([rust referece](https://doc.rust-lang.org/reference/type-layout.html#the-align-representation))


```bash
error[E0588]: packed type cannot transitively contain a `[repr(align)]` type
  --> framework/src/shared_state/directory.rs:13:1
   |
13 | / pub struct DirectoryHeader {
14 | |     entries: AtomicUsize,
15 | |     // Used to signal that snapshotting is in progress.
16 | |     current_version: AtomicUsize,
17 | |     committed_version: AtomicUsize,
18 | |     length: usize,
19 | | }
   | |_^

```

Issue [here](https://github.com/rust-lang/rfcs/pull/1358#issuecomment-217736851)

**Current Solution:** Since packed is used to strip out padding, we can use align(N) here to enforce the rule.

**Alternative Solution:** Getting rid of `packed`. As from the Advanced Rust Book ([packed can cause performance penalty](https://doc.rust-lang.org/nightly/nomicon/other-reprs.html#reprpacked))

### However
* LLVM issue with Rust alignment? [issue](https://github.com/rust-lang/rust/issues/33626#issuecomment-275591288)

### packed and align

* [Implementation of `#[repr(packed(n))]` RFC 1399. #48528](https://github.com/rust-lang/rust/pull/48528)
* [`#[repr(packed(N))]` (tracking issue for RFC 1399) #33158](https://github.com/rust-lang/rust/issues/33158)
* [rfcs/text/1358-repr-align.md](https://github.com/rust-lang/rfcs/blob/master/text/1358-repr-align.md)
* [repr(packed) allows invalid unaligned loads #27060](https://github.com/rust-lang/rust/issues/27060)

## Issue 3: features

**Description:** the `heap_api` and `unique` features in `framework/src/lib.rs` are causing compiling errors.

**Solutions**: get rid of `unique` -- it is now `ptr_internals`, getting rid of `heap_api` -- deprecated gracefully?

## Issue 4: LLVM/Clang
clang 5.0 is fine
but clang 6.0 and 7.0 will complain:

## ToFix--Issue 5: xxx package update breaks Travis because of too many error messages. 
**Description:** TBA

**TODO:** We need to figure out the tradeoff here, i.e., should I update the internal impl etc because of the performance gain from the upgrade, or that we should skip it. 

## ToFix--Issue 6: Deprecating FnBox
**Description:** This will break the NetBricks build starting 2019/06/29 ([issue](https://github.com/rust-lang/rust/issues/28796)).

**TODO:** Need to figure out if I want to change the impl.

https://stackoverflow.com/questions/53355265/how-can-i-only-show-warnings-if-there-are-no-errors


# Features

## Can we do dynamic loading in Rust (i.e., can we change crates at runtime)

[Dynamic Loading & Plugins](https://michael-f-bryan.github.io/rust-ffi-guide/dynamic_loading.html#dynamic-loading--plugins)

[how to write a plugin in rust](https://users.rust-lang.org/t/how-to-write-plugins-in-rust/6325)

[blog: rust dynamic loading](https://damienradtke.com/post/rusty-dynamic-loading)

[reddit: rust dynamic loading](https://www.reddit.com/r/rust/comments/54lrfh/rusty_dynamic_loading/)

[SO: does rust have a dlopen equal](https://stackoverflow.com/questions/22461457/does-rust-have-a-dlopen-equivalent)

[rust github: make runtime lib loading safer](https://github.com/rust-lang/rust/issues/15040)

[rust github: get dynamic loading working](https://github.com/rust-lang/rust/issues/458)

## Valgrind

[valgrind guide from Peloton](https://github.com/cmu-db/peloton/wiki/Valgrind)

### Using massif with valgrind

```
sudo valgrind --tool=massif  env PATH="$PATH" LD_LIBRARY_PATH="$LD_LIBRARY_PATH" LD_PRELOAD="$LD_PRELOAD" \
    $executable "$@"
```

### Using valgrind

```
sudo valgrind --tool=callgrind --trace-children=yes env PATH="$PATH" LD_LIBRARY_PATH="$LD_LIBRARY_PATH" LD_PRELOAD="$LD_PRELOAD" \
    $executable "$@"
```
