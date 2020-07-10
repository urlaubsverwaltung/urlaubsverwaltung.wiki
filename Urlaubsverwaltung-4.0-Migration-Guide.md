##### Table of Contents  
[4.0 Milestone 1 Migration](#4.0m1)  

# Before you start

The 'Urlaubsverwaltung' needs ***Java 11 or later and a MariaDB 10.4 or later.***

<a name="4.0m1"/>

# 4.0 Milestone 1 Migration

## Test Data

TestData will be renamed to DemoData, because this profile should only be used to easily create a demo application with demo data in it.

Change:  
* `uv.development.testdata.create` to `uv.development.demodata.create`