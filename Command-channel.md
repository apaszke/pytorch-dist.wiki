To use command channels you have to set the following environmental variables:

In worker:

- `RANK`
- `MASTER_IP_ADDR` (for example equal to `127.0.0.1`)
- `MASTER_PORT` (for example equal to `55555`)

In master:

- `RANK` equal to `0`
- `MASTER_PORT` (for example equal to `55555`)
- `WORLD_SIZE`