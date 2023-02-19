Local environment documentation.

## Setup

Run these commands just once to prepare your environment.

**Install go**

Go is backward compatible, so as long you have the latest go version you'll be able to run every go application.

```
brew install go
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

## Manage containers

You will run go natively from your machine, but docker compose is used to provide supporting containers:

- [Postgres database](https://hub.docker.com/_/postgres)

- [PubSub emulator](https://hub.docker.com/r/google/cloud-sdk)

- [Google Cloud Storage emulator](https://github.com/fsouza/fake-gcs-server)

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

# Database

## Database migrations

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
migrate create -ext sql -dir configs/migrations -seq create_table_foo
```

## Database connection

`Note that PSQL is bound to custom port 5430 - see .devcontainer/docker-compose.yml` - this is to avoid collisions with `uscweb` db that devs typically keep up most of the time.

Local db credentials to be used in SQL client:

```
localhost
u: postgres
p: postgres
db: postgres
port: 5430
```

### CLI psql client:

```
PGPASSWORD=postgres psql -U postgres -d postgres --port 5430 --host localhost
```

```
$ PGPASSWORD=postgres psql -U postgres -d postgres --port 5430 --host localhost
psql (10.22, server 14.6 (Debian 14.6-1.pgdg110+1))
WARNING: psql major version 10, server major version 14.
         Some psql features might not work.
Type "help" for help.

postgres=# 
```

### Check open connections

```
SELECT * FROM pg_stat_activity;
```

## Inspect DB when running integration test

Set a breakpoint in your code, run test so it stops at the point when you can check DB state.

Use `docker ps` to find port of your DB container.

```
$ PGPASSWORD=password psql -U postgres -d testdb --port 49756 --host localhost
psql (10.22, server 14.5)
WARNING: psql major version 10, server major version 14.
         Some psql features might not work.
Type "help" for help.

testdb=# select * from number_reservation;
 number | process_id |         created_at         | source | country | year 
--------+------------+----------------------------+--------+---------+------
        |            | 2022-11-14 08:40:32.189413 |        |         | 
(1 row)

testdb=# 
```

# Run locally

## Run tests

```
make test
```

Short (unit) only

```
make test-short
```