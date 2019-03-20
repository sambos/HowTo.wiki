### Docker Commands

``` sh
container commands:
docker container ls
docker container prune

docker exec -it <mycontainer> bash

docker build -t bitnami/cassandra:latest https://github.com/bitnami/bitnami-docker-cassandra.git

docker-compose run cqlsh
docker-compose run --entrypoint bash cassandra

docker-compose run cqlsh
Volume commands:
```