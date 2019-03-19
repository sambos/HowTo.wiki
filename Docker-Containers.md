## Useful Contianer setup

### Cassandra
https://medium.com/@michaeljpr/five-minute-guide-getting-started-with-cassandra-on-docker-4ef69c710d84
when using docker command
``` shell
```
using docker-compose.yml
```yml
```
### Mongodb Container
when using docker command    
read more here .. https://hub.docker.com/_/mongo#docker-secrets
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
    environment:
      MONGO_INITDB_ROOT_USERNAME: {{USERNAME}}
      MONGO_INITDB_ROOT_PASSWORD: {{PWD}}
      MONGO_INITDB_DATABASE: {{DBNAME}}

volumes:
        mongo-data:

```
### Postgres DB Container

when using docker command
``` shell
# postgres container
docker run -p 5432:5432 --name my-postgres -e POSTGRES_PASSWORD=admin -d postgres

# pgadmin container
docker run -p 5050:80 --name my-postgres-pgadmin4 \
                      --link my-postgres \
                      -e "PGADMIN_DEFAULT_EMAIL=email@domain.com" \
                      -e "PGADMIN_DEFAULT_PASSWORD=postgres" \
                      -d dpage/pgadmin4

```
using docker-compose.yml
```yml
version: '3'
services:
   postgresdb:
     container_name: postgresdb
     image: postgres
     volumes:
        - pg-data:/var/lib/postgresql/data
     ports:
        - 5432:5432
     environment:
       - POSTGRES_PASSWORD=admin
        
   pgadmin4:
     container_name: pgadmin4
     image: dpage/pgadmin4
     links:
       - postgresdb
     ports:
        - 5050:80
     environment:
       - PGADMIN_DEFAULT_EMAIL="email@domain.com"
       - PGADMIN_DEFAULT_PASSWORD=postgres
        
volumes:
  pg-data:
     driver: local  
```
### MySQL Container
when using docker command
``` shell
```
using docker-compose.yml
```yml
```
### RabbitMQ Container
when using docker command
``` shell
```
using docker-compose.yml
```yml
```

### Docker Commands

``` sh
container commands:
docker container ls
docker container prune

docker exec -it <mycontainer> bash


Volume commands:
```


