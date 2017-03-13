`run_benchmark` should be run from the `pytorch-dist/torch/lib/THD/benchmark` directory.

### Using the `tcp` backend

1. The world size must match the number of specified hosts.
2. The script is run on other nodes over `ssh` so make sure that you've configured `sshd` properly.
3. The path to files specified with `--engine` and `--venv` should be the same on every host.

```bash
./run_benchmark --world-size 2 --hosts localhost,localhost --backend tcp
```

### Troubleshooting

View currently open ports:

```bash
netstat -lunt
```

The default port is 29500 so in order to kill the processes blocking the port one can run:

```bash
ps aux | grep 29500 | grep -v grep | awk '{ print $2 }' | xargs kill -9
```

It might not work on macOS as `ps aux` might output data in different format.