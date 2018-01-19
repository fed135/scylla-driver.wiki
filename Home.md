## Getting started

### Setting a local Scylla cluster for testing

1- Install `docker`

2- Pull the ScyllaDB image `docker pull scylladb/scylla`

3- Start the first node, which will be your seed `docker run --name scylla-test -d scylladb/scylla`

4- Get the host of your seed `docker exec -it scylla-test nodetool status`

5- Spawn two more nodes `docker run --name scylla-test% -d scylladb/scylla --seeds="<seed ip>"`, make sure to give it a number and put the ip of the seed node in the parameters


