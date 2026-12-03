# create pgsql container

```sh
docker volume create pgdata
docker run -e POSTGRES_PASSWORD=`cat ~/security/postgrespwdfile` --name postgres --mount source=pgdata,target=/var/lib/postgresql/data -d -p 5432:5432/tcp postgres:11.5
```

( optionally you would to specify `--network=[specific-network]` on docker run arguments )

data will persist between through volume ( locally mapped to `/var/lib/docker/volumes/pgdata/_data` )

setup your `~/.pgpass` to quick access

```
*:*:*:postgres:secret
```

the format is `hostname:port:database:username:password`

```sh
chmod 600 ~/.pgpass
```

and test

```sh
psql -h localhost -U postgres
```

## create user granting createdb

```sh
echo "CREATE USER dbuser WITH PASSWORD '$(cat ~/security/psql-user)' CREATEDB" | psql -h localhost -U postgres
```

## upgrade postgres

```sh
docker volume create pgdata-new
docker run -e POSTGRES_PASSWORD=`cat ~/security/postgrespwdfile` --name postgres-new --mount source=pgdata-new,target=/var/lib/postgresql -d postgres

docker exec postgres pg_dumpall -U postgres | docker exec -i postgres-new psql -U postgres
```

then remove `postgres` and `postgres-new` container and recreate new one

```sh
docker run -e POSTGRES_PASSWORD=`cat ~/security/postgrespwdfile` --name postgres --mount source=pgdata-new,target=/var/lib/postgresql -d -p 5432:5432/tcp postgres
```