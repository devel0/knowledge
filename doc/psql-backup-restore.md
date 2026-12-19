# postgres backup restore

## backup

```sh
pg_dump dbname > file.sql
```

## restore

- drop and recreate target db first

```sh
cat file.sql | psql -h host -U postgres dbname
```

## install updated postgres client

```sh
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
sudo apt install -y postgresql-client-19
```

## backup a table from a database and restore into another

```sh
pg_dump -h SOURCEHOST -U postgres -d SOURCEDBNAME -t SOURCETABLENAME -Fc -f table.dump
pg_restore -h DESTHOST -U postgres -d DESTDBNAME -t DESTTABLENAME table.dump 
```

note: use `--no-owner` to ignore alter table owner errors