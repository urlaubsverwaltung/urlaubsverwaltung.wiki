# Migration Guide to PostgreSQL

!!! This migration guide is work in progress !!!

Support for MySQL/MariaDB will be starting from Urlaubsverwaltung 5.0 and upwards. Make sure you migrated to PostgreSQL before updating to 5.0

**Proof of concept ahead** As the technical details may differ from system to system, this guide comes without any warranty.  
Please proceed at your own risk. In doubt please refer to the documentation of the tools used.

## Preparation

1. Stop Urlaubsverwaltung
2. Create a backup of your instance.

## Install PostgreSQL

see more on [postgresql.org](https://www.postgresql.org/download/)

## Migrate data to PostgreSQL

### Install pgloader

see how to install pgloader on [pgloader.readthedocs.io](https://pgloader.readthedocs.io/en/latest/install.html)

### Create pgloader command file

Create the file `/tmp/pgloader-command` with the following content

```
LOAD DATABASE
    FROM mysql://${mariadb_username}:${mariadb_password}@localhost:${mariadb_port}/${database_name}
    INTO pgsql://${pqsql_username}:${pgsql_password}@localhost:${pgsql_port}/${database_name}
  ALTER SCHEMA 'urlaubsverwaltung' RENAME TO 'public';
```

Please replace everything in the `${...}` with your values.

### Create empty database in PostgreSQL

Now you need to [create an empty database](https://www.postgresql.org/docs/current/sql-createdatabase.html)  in PostgreSQL.  
If you want to use our default configuration than you should name it `urlaubsverwaltung`


### Migrating data

if you want to check your configuration by running

```bash
$ pgloader --dry-run /tmp/pgloader-command
```

and if everything seems good you can migrate the data with

```bash
$ pgloader --verbose /tmp/pgloader-command
```

Now your data was moved from the MariaDB into the PostgreSQL and you can update to Urlaubsverwaltung 5.0 and start the application.