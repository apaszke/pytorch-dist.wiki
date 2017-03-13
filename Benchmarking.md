`run_benchmark` should be run from the `pytorch-dist/torch/lib/THD/benchmark` directory.

### Using the `tcp` backend

1. The world size must match the number of specified hosts.
2. The script is run on other nodes over `ssh` so make sure that you've configured `sshd` properly.

```bash
./run_benchmark --world-size 2 --hosts localhost,localhost --backend tcp
```

### Troubleshooting

View currently opened ports:

```bash
netstat -lunt
```