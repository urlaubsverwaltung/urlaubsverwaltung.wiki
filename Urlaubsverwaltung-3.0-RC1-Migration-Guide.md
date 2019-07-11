# Before you start

The 'Urlaubsverwaltung' needs ***Java 11 or later and a MariaDB 10.4 or later.*** Java 10 and lower is no longer supported.


## Security

### application.properties

Change:  
* `auth` to `uv.security.auth`
* `uv.security.ldap` to `uv.security.directory-service.ldap`
* `uv.security.ldap.sync` to `uv.security.directory-service.ldap.sync.enabled`
* `uv.security.activeDirectory` to `uv.security.directory-service.activeDirectory`
* `uv.security.activeDirectory.sync` to `uv.security.directory-service.activeDirectory.sync.enabled`

## Test data

### New Test Users

Please take a look at the [readme](https://github.com/synyx/urlaubsverwaltung#testbetrieb) to get the new names and passwords.

### application.properties

Change:  
* `testdata.create` to `uv.development.testdata.create`

## Deprecations

* [org.synyx.urlaubsverwaltung.security.PersonSyncService](https://github.com/synyx/urlaubsverwaltung/blob/master/src/main/java/org/synyx/urlaubsverwaltung/security/PersonSyncService.java)
