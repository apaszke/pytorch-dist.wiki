`run_benchmark` should be run from the `pytorch-dist/torch/lib/THD/benchmark` directory.

### Using the `tcp` backend


```bash
# 1. The world size must match the number of specified hosts.
./run_benchmark --world-size 2 --hosts localhost,localhost --backend tcp
```