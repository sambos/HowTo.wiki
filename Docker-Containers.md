## Useful Contianer setup

#### Cassandra
https://medium.com/@michaeljpr/five-minute-guide-getting-started-with-cassandra-on-docker-4ef69c710d84

#### Mongodb Container
when using docker command
``` shell
docker volume create mongo-data
docker run --name mongodb -p 28017:27017 -v mongo-data:/data/db -d mongo
```
using docker-compose.yml
```yml
version: '3'
services:
  mongodb:
    container_name: mongodb
    image: mongo
    ports:
      - 28017:27017
    volumes:
      - mongo-data:/data/db

volumes:
        mongo-data:

```
#### MySQL Container
#### RabbitMQ Container

### Docker Commands

``` sh
container commands:
docker container ls
docker container prune

docker exec -it <mycontainer> bash


Volume commands:
```


