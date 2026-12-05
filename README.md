# solr-cluster

A single `docker-compose.yml` that defines a two-node Apache Solr 9.4 cluster and one ZooKeeper container on a shared bridge network.

## What it configures

| Service | Image | Container | Host port | Environment | Volume |
|---|---|---|---|---|---|
| `zookeeper_1` | `kiljoy001/solr_cluster:latest` | `keeper-1` | 2181 | `ZOO_MY_ID=1`, `ZOO_PORT=2181` | `zookeeper_data:/data` |
| `solr1` | `solr:9.4` | `solr1` | 8983 | `ZK_HOST=zookeeper_1:2181` | `solr_data1:/var/solr1` |
| `solr2` | `solr:9.4` | `solr2` | 8984 | `ZK_HOST=zookeeper_1:2181` | `solr_data2:/var/solr2` |

Details taken directly from the file:

- Compose file version `'3'`.
- `zookeeper_1` uses a custom image (`kiljoy001/solr_cluster:latest`), not the official `zookeeper` image, and sets the ZooKeeper server ID and port through environment variables. It uses `restart: always`.
- Both Solr services are the official `solr:9.4` image, depend on `zookeeper_1`, join `solr_network`, and run the command `solr-fg -DzkRun`. They also receive `ZK_HOST`.
- `solr1` is published on host port 8983 and `solr2` on host port 8984; both containers listen on 8983 internally.
- Persistent volumes are declared at the bottom of the file: `zookeeper_data`, `solr_data1`, `solr_data2`.
- The network `solr_network` is a bridge network with the explicit name `solr_network`.

## Requirements

- Docker Engine with Docker Compose v2 (`docker compose`).
- Network access to pull `solr:9.4` and `kiljoy001/solr_cluster:latest`.

## Build / Run

```
docker compose up -d
```

Solr's HTTP endpoints are then reachable at `http://localhost:8983/solr` (solr1) and `http://localhost:8984/solr` (solr2). Stop the stack with `docker compose down`; add `-v` to remove the named volumes.

## Status / Notes

- There is no application code, schema, Solr configset, or documentation in the repository; the compose file is the entire project.
- The Solr containers mount their data volumes at `/var/solr1` and `/var/solr2`, as written in the file.
- No Solr configset, core definition, or cluster configuration is provided.
- No license file is present.
