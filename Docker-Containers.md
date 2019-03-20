## Useful Contianer setup

* [netflix docker-compose example](https://github.com/Netflix/osstracker/blob/master/docker-compose.yml)

### Cassandra Container
* [more details here](https://medium.com/@michaeljpr/five-minute-guide-getting-started-with-cassandra-on-docker-4ef69c710d84)   
* [bitnami image](https://hub.docker.com/r/bitnami/cassandra/)
* [more example yaml](https://github.com/datastax/docker-images/tree/master/example_compose_yamls)

when using docker command
``` shell
# pull images for server and studio
docker pull datastax/dse-server:latest
docker pull datastax/dse-studio:latest

# Cassandra Server
docker run -e DS_LICENSE=accept --memory 4g --name my-dse -d datastax/dse-server -g -s -k

* The -g flag starts a Node with Graph Model enabled
* The -s flag starts a Node with Search Engine enabled
* The -k flag starts a Node with Spark Analytics enabled

# Datastax Studio for Cassandra
docker run -e DS_LICENSE=accept --link my-dse -p 9091:9091 --memory 1g --name my-studio -d datastax/dse-studio

* http://localhost:9091 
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
       - POSTGRES_USER=test
       - POSTGRES_PASSWORD=admin
       - POSTGRES_DB=testdb
        
   pgadmin4:
     container_name: pgadmin4
     image: dpage/pgadmin4
     links:
       - postgresdb
     ports:
        - 5050:80
     environment:
       - PGADMIN_DEFAULT_EMAIL=email@domain.com
       - PGADMIN_DEFAULT_PASSWORD=postgres
        
volumes:
  pg-data:
     driver: local  
```
* Login http://localhost:5050 with email@domain.com/postgres
* Add New Server
* under connection tab:
  * enter name of connection
  * host as 'my-postgres' name of postgres container
  * maintenance db : testdb
  * user: test
  * pass: admin

### MySQL Container
when using docker command
``` shell
```
using docker-compose.yml
```yml

version: '3'
services:
  mysql:
    image: mysql
    volumes:
       - db-data:/var/lib/mysql/data
    networks:
       - overlay
    deploy:
      mode: replicated
      replicas: 2
      endpoint_mode: dnsrr

volumes:
  db-data:

networks:
  overlay:

```
### RabbitMQ Container
example: http://www.andyfrench.info/2017/08/quick-rabbitmq-using-docker.html

when using docker command
``` shell
# just rabbitmq
docker run -d --hostname my-rabbit --name some-rabbit -p 5672:5672 -p 15672:15672 rabbitmq:3

# If you’d like to use the RabbitMQ management tool, then run this instead (which runs RabbitMQ and the management tool)
docker run -d --hostname my-rabbit --name some-rabbit -p 5672:5672 -p 15672:15672 rabbitmq:3-management

```
using docker-compose.yml
```yml

version: '3'
services:
  rabbitmq:
    container_name: rabbitmq-management
    image: rabbitmq:3-management
    ports:
      - 5672:5672
      - 15672:15672
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq

volumes:
    rabbitmq-data:
        driver: local

```




