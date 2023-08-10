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

WITH data only

MATERIALIZE VIEWS
  'department_member_view' AS $$ select department_id, members_id, accession_date from department_member; $$

INCLUDING ONLY TABLE NAMES MATCHING ~/.*/
EXCLUDING TABLE NAMES MATCHING 'DATABASECHANGELOG','DATABASECHANGELOGLOCK','department_member','shedlock','SPRING_SESSION','SPRING_SESSION_ATTRIBUTES'

ALTER TABLE NAMES MATCHING 'department_member_view' RENAME TO 'department_member'

ALTER SCHEMA 'urlaubsverwaltung' RENAME TO 'public'

BEFORE LOAD DO
  $$ truncate table public.vacation_type cascade; $$,
  $$ truncate table public.sick_note_type cascade; $$,
  $$ truncate table public.special_leave_settings cascade; $$,
  $$ truncate table public.settings cascade; $$;
```

Please replace everything in the `${...}` with your values.

### Generate Schema in PostgreSQL

Update and configure the Urlaubsverwaltung 5.x to use the PostgreSQL and start the application for the first time. The database schema with its tables will be generated.

### Migrating data

if you want to check your configuration by running

```bash
$ pgloader --dry-run /tmp/pgloader-command
```

and if everything seems good you can migrate the data with

```bash
$ pgloader --verbose /tmp/pgloader-command
```

Now your data was moved from the MariaDB into the PostgreSQL. Have fun!