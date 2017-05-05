`run_benchmark` should be run from the `pytorch-dist/torch/lib/THD/benchmark` directory.

### Using the `mpi` backend

1. The path to files specified with `--engine` should be the same on every host.

Example:

```bash
./run_benchmark \
    --backend mpi \
    --env ~/u/zpp/venv/bin/activate \
    --hosts localhost,localhost \
    --world-size 2
```

### Using the `tcp` backend

1. The world size must match the number of specified hosts.
1. The script is run on other nodes over `ssh` so make sure that you've configured `sshd` properly.
1. The path to files specified with `--engine` and `--env` should be the same on every host.

Example:

```bash
./run_benchmark \
    --backend tcp \
    --env ~/u/zpp/venv/bin/activate \
    --hosts localhost,localhost \
    --max-bytes 21 \
    --output /tmp/$(date +%s.%N) \
    --world-size 2
```
---

### Troubleshooting

#### Kill processes

View currently open ports:

```bash
netstat -lunt
```

The default port is 29500 so in order to kill the processes blocking the port one can run:

```bash
ps aux | grep 29500 | grep -v grep | awk '{ print $2 }' | xargs kill -9
```

It might not work on macOS as `ps aux` might output data in different format.

---

#### ImportError: No module named torch

If you get an error like this:

> ```
> Traceback (most recent call last):
>   File "/home/mp/pytorch-dist/torch/lib/THD/benchmark/benchmark.py", line 4, in <module>
>     import torch
> Traceback (most recent call last):
>   File "/home/mp/pytorch-dist/torch/lib/THD/benchmark/benchmark.py", line 4, in <module>
>     import torch
> ImportError: No module named torch
> ImportError: No module named torch
> ```

you probably have your PyTorch installed in a virtual environment so you need to use the `--env` option to provide a path to the `bin/activate` file within you virtual environment directory.