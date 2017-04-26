# Channels

To be able to use distributed package you need to set up some env variables required to establish connections between master and workers.

### Master

Before we start master we have to set up some of environment variables:

* `RANK` (needs to be set to 0)
* `WORLD_SIZE` (number of processes in network: 1 + #workers)
* `MASTER_PORT` (port on which master will listen to incoming connections)


### Worker

Worker needs little different set of environment variables:

* `RANK`
* `MASTER_ADDR` ("ip:port" or "host:port")


***

## Data Channels

### Gloo

To use `DataChannelGloo`:
```
$ cd pytorch-dist/torch/lib
$ git clone https://github.com/facebookincubator/gloo.git
```

then just recompile `PyTorch`. Gloo should be found automatically.