##### Inhaltsverzeichnis  
[5.0 Milestone 1 Migration](#5.0m1)  

# Before you start

The 'Urlaubsverwaltung' needs ***Java 17 or later and a PostgreSQL 15.x or later***

<a name="5.0m1"/>

# 5.0.0 Milestone 1 Migration

## Deprecation's from Urlaubsverwaltung 4.x

Classes, methods and properties that were deprecated in Urlaubsverwaltung 4.x have been removed in this release. Please ensure that you aren’t calling deprecated apis before upgrading.

## Important Announcement: MariaDB/MySQL

Urlaubsverwaltung is designed to provide our users a secure and stable platform. To guarantee this, the choice of the database is important. We decided to only support PostfresSQL in future releases starting with 5.x. Therefore we will provide a longer security support for the 4.x version, so that there will be enough time to move to PostgresSQL. See the [migration guide from MariaDB to PostgreSQL](https://github.com/synyx/urlaubsverwaltung/wiki/Urlaubsverwaltung-5.0-Migration-Guide-To-PostgreSQL). Before you migrate your data. You need to upgrade to the latest version of 4.x.