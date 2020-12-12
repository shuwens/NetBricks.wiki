# cargo clippy

# Use miri

cargo clean

MIRIFLAGS="-Zmiri-disable-stacked-borrows -Zmiri-track-raw-pointers" cargo miri test



# Check outdated or duplicated Rust crates

cargo outdated

cargo tree -d 