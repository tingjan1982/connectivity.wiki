# Welcome to the connectivity wiki!

## Manage Postgres 

### Homebrew

#### Start and stop Postgresql:
    brew services start|stop postgresql

#### Check service status:
    brew services list

#### Reference
https://stackoverflow.com/questions/7975556/how-to-start-postgresql-server-on-mac-os-x

### Docker

#### Pull Postgres docker image
    sudo docker pull postgres

#### Run the image in a container
    sudo docker run --name postgres-service -p <external port>:<internal port> -e POSTGRES_PASSWORD=<specify a password> -d postgres

#### Connect via Docker
    sudo docker run -it --rm --link postgres-service:postgres postgres psql -h postgres -U postgres

#### Connect via local postgres client
    psql -h localhost -P 5432 -U postgres

#### Reference
* Postgres Docker Hub - https://hub.docker.com/_/postgres/
* Dockerize Postgres - https://docs.docker.com/engine/examples/postgresql_service/#using-the-container-volumes

## Manage Couchbase

### Docker

#### Pull Couchbase Image
    sudo docker pull couchbase/server

#### Run
    sudo docker run -d --name couchbase -p 8091-8094:8091-8094 -p 11210:11210 couchbase

#### Reference
* Couchase Docker Hub - https://hub.docker.com/r/couchbase/server/