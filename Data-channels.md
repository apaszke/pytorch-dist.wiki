# TCP data channel

## Master

Before we start master we have to set up some of environment variables:
* `RANK` (needs to be set to 0)
* `WORLD_SIZE` (number of processes in network: 1 + #workers)
* `MASTER_PORT` (port on which master will listen to incoming connections)


## Worker

Worker needs little different set of environment variables:
* `RANK`
* `MASTER_ADDR` ("ip:port" or "host:port")

# MPI data channel

Does not require any environment variable configuration.