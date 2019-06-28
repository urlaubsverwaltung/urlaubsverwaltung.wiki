# Before you start

The 'Urlaubsverwaltung' needs ***Java 11 or later and a MariaDB 10.4 or later.*** Java 10 and lower is no longer supported.


## Security

### application.properties

Change:  
* `auth` to `uv.security.auth`
* `uv.security.ldap.sync` to `uv.security.ldap.sync.enabled`
* `uv.security.activeDirectory.sync` to `uv.security.activeDirectory.sync.enabled`

## Test data

### New Test Users

Please take a look at the readme to get the new names and passwords.

### application.properties

Change:  
* `testdata.create` to `uv.development.testdata.create`

## Deprecations

