* [Cassandra](#cassandra-container)
* [Mongodb](#mongodb-container)
* [Postgres](#postgres-container)
* [MySQL](#mysql-container)
* [Oracle](#oracle-container)
* [RabbitMQ](#rabbitmq-container)
* [KafKA](#kafka-container)
* [KAFKA with Kafka Manager UI](#kafka-container-with-spotify-kafkamanager-ui)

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

when using mysql:5.7 you will need --ignore-db-dir=lost+found
``` shell
```
using docker-compose.yml
```yml

version: '3'
services:
  mysql:
    image: mysql:5.6
    restart: always
    volumes:
       - db-data:/var/lib/mysql/data
    ports:
       - 3306:3306
    environment:
       - MYSQL_ROOT_PASSWORD=guest
       - MYSQL_USER=guest
       - MYSQL_PASSWORD=guest
       - MYSQL_DATABASE=guest
    command: ["mysqld", "--ignore-db-dir=lost+found"]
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

### Oracle Container
Oracle Database 12c Enterprise Edition Release 12.2.0.1.0

when using docker command
``` shell
docker exec -it OracleDB bash -c "source /home/oracle/.bashrc; sqlplus /nolog"

# connection details:
https://dzone.com/articles/oracle-12c-image-installation-in-docker
https://blog.purestorage.com/docker-oracle-12c-and-persistent-storage/

HostName: localhost (hostname will be System IP address if you installed in any Linux VM)
Port: 1521
UserName and Password: dummy
Service Name: ORCLCDB.localdomain 

#commands in sqlplus
connect sys as sysdba;
-- Here enter the password as 'Oradoc_db1'
alter session set "_ORACLE_SCRIPT"=true;
create user dummy identified by dummy;
GRANT CONNECT, RESOURCE, DBA TO dummy;
--Now create a sample table.
create table Docker (id int,name varchar2(20));
--Start inserting values in to the table.

```
using docker-compose.yml
```yml
version: '3'
services:
  database:
    image: store/oracle/database-enterprise:12.2.0.1-slim
    container_name: OracleDB
    volumes:
      - oracle-data:/opt/oracle/oradata #/u01/app/oracle - persistent oracle database data.
      - SPMG-u01:/u01
      - SPMG-u02:/u02
      - SPMG-u03:/u03
      - SPMG-u04:/u04
    ports:
      - 1521:1521
      - 8080:8080
      - 5500:5500
    environment:
      - DB_DOMAIN:localdomain
      - DB_SID:SMPG
      - DB_PASSWD:Oracle

volumes:
    oracle-data:
        driver: local
    SPMG-u01:
    SPMG-u02:
    SPMG-u03:
    SPMG-u04:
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

### KAFKA Container

when using docker command
``` shell
```
using docker-compose.yml
```yml

version: '2'
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    ports:
      - 2181:2181    
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000

  kafka:
    # "`-._,-'"`-._,-'"`-._,-'"`-._,-'"`-._,-'"`-._,-'"`-._,-'"`-._,-'"`-._,-
    # An important note about accessing Kafka from clients on other machines: 
    # -----------------------------------------------------------------------
    #
    # The config used here exposes port 9092 for _external_ connections to the broker
    # i.e. those from _outside_ the docker network. This could be from the host machine
    # running docker, or maybe further afield if you've got a more complicated setup. 
    # If the latter is true, you will need to change the value 'localhost' in 
    # KAFKA_ADVERTISED_LISTENERS to one that is resolvable to the docker host from those 
    # remote clients
    #
    # For connections _internal_ to the docker network, such as from other services
    # and components, use kafka:29092.
    #
    # See https://rmoff.net/2018/08/02/kafka-listeners-explained/ for details
    # "`-._,-'"`-._,-'"`-._,-'"`-._,-'"`-._,-'"`-._,-'"`-._,-'"`-._,-'"`-._,-
    # https://docs.confluent.io/4.0.0/installation/docker/docs/quickstart.html
    #
    image: confluentinc/cp-kafka:latest
    depends_on:
      - zookeeper
    ports:
      - 9092:9092
      - 29092:29092
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:29092,PLAINTEXT_HOST://localhost:9092
      #KAFKA_LISTENERS: PLAINTEXT://:29092,PLAINTEXT_HOST://:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

```

### kafka Commands:
for windows (located under bin/windows) get url : http://archive.apache.org/dist/kafka/0.10.2.0/kafka_2.11-0.10.2.0.tgz
```
Create kafka topic 
kafka-topics --create --topic foo --partitions 1 --replication-factor 1 --if-not-exists --zookeeper localhost:2181
kafka-topics --describe --topic foo --zookeeper localhost:2181
kafka-topics --list --zookeeper localhost:2181
```
Producer:
```
kafka-console-producer --broker-list localhost:9092 --topic test
kafka-console-producer --request-required-acks 1 --broker-list localhost:9092 --topic foo
```
Consumer:
```
kafka-console-consumer --bootstrap-server localhost:9092 --topic test --from-beginning
```

Checking logs:
```
Docker-compose logs kafka
Docker-compose logs zookeeper
Docker logs kafka_kafka_1 (docker container name)
```
Ways to execute command inside docker:
1) using docker exec
```
docker exec kafka_kafka_1 kafka-topics --create --topic foo2 --partitions 1 --replication-factor 1 --if-not-exists --zookeeper zookeeper:2181
```
2) You can also run above commands by ssh into docker first
```
* run : docker exec -it kafka_kafka_1 bash
* then run: kafka-topics --create --topic foo2 --partitions 1 --replication-factor 1 --if-not-exists --zookeeper zookeeper:2181
```

### KAFKA Container with spotify kafkamanager UI

Kafaka manager UI 
* http://localhost:9000

docker-compose:
```
version: "2"

services:
  kafkaserver:
    image: "spotify/kafka:latest"
    container_name: kafka
    hostname: kafkaserver
    networks:
      - kafkanet
    ports:
      - 2181:2181
      - 9092:9092
    environment:
      ADVERTISED_HOST: kafkaserver
      ADVERTISED_PORT: 9092
  kafka_manager:
    image: "mzagar/kafka-manager-docker:1.3.3.4"
    container_name: kafkamanager
    networks:
      - kafkanet
    ports:
      - 9000:9000
    links:
      - kafkaserver
    environment:
      ZK_HOSTS: "kafkaserver:2181"

networks:
  kafkanet:
    driver: bridge
```
