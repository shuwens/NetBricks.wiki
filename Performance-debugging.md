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