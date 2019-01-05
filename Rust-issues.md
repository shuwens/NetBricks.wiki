```bash
error[E0432]: unresolved import `std::alloc::Opaque`
 --> framework/src/allocators/cache_aligned.rs:1:47
  |
1 | use std::alloc::{self, Alloc, Global, Layout, Opaque};
  |                                               ^^^^^^ no `Opaque` in `alloc`

warning: unused import: `Global`
 --> framework/src/allocators/cache_aligned.rs:1:31
  |
1 | use std::alloc::{self, Alloc, Global, Layout, Opaque};
  |                               ^^^^^^
  |
  = note: #[warn(unused_imports)] on by default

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

error: aborting due to 2 previous errors

Some errors occurred: E0432, E0588.
For more information about an error, try `rustc --explain E0432`.
error: Could not compile `e2d2`.
```

* std::alloc is changed and Opaque no longer exists
* error[E0588]: packed type cannot transitively contain a `[repr(align)]` type
 