## Makefile

```
$ make
target                         help
------                         ----
help                           Show this help
start                          Start containers (docker compose up)
stop                           Stop containers (docker compose down)
ps                             Show running containers
restart                        Stop and start containers
destroy                        Stop containers and remove volumes
migrate                        Run db migrations (migrate up)
migrate-down                   Revert db migrations (migrate down)
migrate-drop                   Drop db without confirmation (migrate drop)
seed                           Seed the database with some example data
reseed                         Destroy, recreate and seed the database (no confirmation)
db                             Db CLI client connection
build                          Build client and server
run                            Build and run locally
test                           Test all
test-short                     Test short (unit)
dev                            Prepare dev environment (stop + start + migrate + seed)
dd-deploy                      Docker-desktop k8s deploy
dd-rollout                     Docker-desktop k8s rollout
dd-delete                      Docker-desktop k8s delete
dd-logs                        Docker-desktop k8s logs
dd-sh                          Docker-desktop k8s shell
dd-db                          Docker-desktop k8s db cli
dd-seed                        Docker-desktop k8s db seed
```

## Docker

[https://hub.docker.com/repository/docker/rtrzebinski/sm4/general](https://hub.docker.com/repository/docker/rtrzebinski/sm4/general)

```
// on x86
docker build --tag rtrzebinski/sm4:latest .

// on ARM machine build x86 image
docker buildx build --platform linux/amd64 --tag rtrzebinski/sm4:latest .

docker push rtrzebinski/sm4:latest

docker run -p 8000:8000 rtrzebinski/sm4:latest

docker run -it rtrzebinski/sm4:latest /bin/sh
```

## Run locally on a Mac

Run these commands just once to prepare your environment.

Install go

```
brew install go
```

Install [migrate](https://github.com/golang-migrate/migrate/).

```
brew install golang-migrate
```

**Add GOPATH to your path**

For bash:

```
echo 'export PATH='`go env GOPATH`'/bin:$PATH' >> ~/.bash_profile && source ~/.bash_profile
```

For Zsh:

```
echo 'export PATH='`go env GOPATH`'/bin:$PATH' >> ~/.zshrc && source ~/.zshrc
```

### Dependencies

You will run go natively from your machine, but **docker compose** is used to provide supporting containers:

- [Postgres database](https://hub.docker.com/_/postgres)

Bring containers up:

```
make start
```

Bring containers down:

```
make stop
```

Bring containers down and remove volumes:

```
make destroy
```

Check containers status:

```
make ps
```

### Run

```
make run
```

Open [http://localhost:8000](http://localhost:8000)

### Build only

```
make build
```

### Run tests

```
make test
```

### Short (unit) only

```
make test-short
```

### DB Credentials

Note that PSQL is bound to custom port 5430 - see ./docker-compose.yml.

Local db credentials to be used in SQL client:

```
localhost
u: postgres
p: postgres
db: postgres
port: 5430
```

### DB Connection

```
make db
```

```
PGPASSWORD=postgres psql -U postgres -d postgres --port 5430 --host localhost
```

### DB Migrations

Install [migrate](https://github.com/golang-migrate/migrate/) - run this (one off) before running your first migration:

```
go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@v4.15.2
```

Alternatively you can do that with brew:

```
brew install golang-migrate
```

Run migrations:

```
make migrate
```

Rollback:

```
make migrate-down
```

Create new migration:

```
migrate create -ext sql -dir migrations -seq create_table_foo
```

### DB Seeders

Seed db

```
make seed
```

Re-seed db

```
make reseed
```

### DB Check open connections

```
SELECT * FROM pg_stat_activity;
```

### DB inspect when running integration test

Set a `time.Sleep(1000 * time.Second)`, run test so it stops at the point when you can check DB state.

Use `docker ps` to find port of your DB container.

```
$ PGPASSWORD=password psql -U postgres -d testdb --port 49756 --host localhost
psql (10.22, server 14.5)
WARNING: psql major version 10, server major version 14.
         Some psql features might not work.
Type "help" for help.

testdb=# select * from exercise;
 id | lesson_id |               question               |                answer                
----+-----------+--------------------------------------+--------------------------------------
  1 |         1 | e6ac4b4f-a07e-48b6-9a6b-595426fe35a6 | fc38a6f8-ab33-4fb6-96da-46a27e53344b
  2 |         2 | another                              | b89fa3da-1a91-4a4f-b4e6-a2ea43410d3c
(2 rows)
```

## Run locally in docker-desktop k8s cluster

```
$ make
(...)
dd-deploy                      Docker-desktop k8s deploy
dd-rollout                     Docker-desktop k8s rollout
dd-delete                      Docker-desktop k8s delete
dd-logs                        Docker-desktop k8s logs
dd-sh                          Docker-desktop k8s shell
dd-db                          Docker-desktop k8s db cli
dd-seed                        Docker-desktop k8s db seed
```

### Deploy

Will deploy the app and run DB migrations

```
$ make dd-deploy
kubectl apply -f k8s/docker-desktop.yaml
deployment.apps/sm4-web-deployment created
service/sm4-lb created
persistentvolume/postgresdb-persistent-volume created
persistentvolumeclaim/db-persistent-volume-claim created
configmap/db-secret-credentials created
deployment.apps/postgresdb created
service/postgresdb created
job.batch/sm4-migration-job created
==> Running on http://localhost:9000 
```

Open [http://localhost:9000/lessons](http://localhost:9000/lessons)

### Rollout

```
$ make dd-rollout
kubectl rollout restart deployment.apps/sm4-web-deployment
deployment.apps/sm4-web-deployment restarted
==> Running on http://localhost:9000 
```

### DB Seeders

```
$ make dd-seed
\033[32;01m==> Seeding the db for sm... \033[0m
```