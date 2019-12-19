##### Table of Contents  
[3.0 RC1 Migration](#3.0rc1)  
[3.0 RC2 Migration](#3.0rc2)  
[3.0 RC5 Migration](#3.0rc5)  
[3.0 RC8 Migration](#3.0rc8)  
[3.0 Migration](#3.0)

# Before you start

The 'Urlaubsverwaltung' needs ***Java 11 or later and a MariaDB 10.4 or later.*** Java 10 and lower is no longer supported.

<a name="3.0rc1"/>

# 3.0 RC1 Migration

## Security

### application.properties

Change:  
* `auth` to `uv.security.auth`
* `uv.security.*` to `uv.security.directory-service.*`
* `uv.security.ldap.*` to `uv.security.directory-service.ldap.*`
* `uv.security.ldap.sync` to `uv.security.directory-service.ldap.sync.enabled`
* `uv.security.activeDirectory.*` to `uv.security.directory-service.active-directory.*`
* `uv.security.activeDirectory.sync` to `uv.security.directory-service.active-directory.sync.enabled`

## Test data

### New Test Users

Please take a look at the [readme](https://github.com/synyx/urlaubsverwaltung#testbetrieb) to get the new names and passwords.

### application.properties

Change:  
* `testdata.create` to `uv.development.testdata.create`

## Deprecations

* [org.synyx.urlaubsverwaltung.security.PersonSyncService](https://github.com/synyx/urlaubsverwaltung/blob/master/src/main/java/org/synyx/urlaubsverwaltung/security/PersonSyncService.java)

<a name="3.0rc2"/>

# 3.0 RC2 Migration

## Docker
* Removed default `spring.profiles.active=dev` from docker image.

<a name="3.0rc5"/>

# 3.0 RC5 Migration

## Breaking Changes

### API-Change

* `api/availability` now uses `personId` instead of `loginName`. The id of a person can be discovered via `api/person`

### Permissions

* `/api/vacationoverview` is accessible with the Office/Department Head/Boss/Second Stage Authority roles
* `/api/workdays` only accessible with the Office role
* `/api/holidays` only accessible with the Office role
* `/api/persons` only accessible with the Office role
* `/api/departments` only accessible with the Office role
* `/api/sicknotes` only accessible with the Office role
* `/api/vacations` only accessible with the Office role
* `/api/absences` only accessible with the Office role


<a name="3.0rc8"/>

# 3.0 RC8 Migration

## Breaking Changes

### application.properties

Change:  
* `uv.workingtime` default parameters are the working days (Monday to Friday)
* `uv.cron.updateHolidaysAccounts` to `uv.account.update.cron`
* `uv.cron.endOfSickPayNotification` to `uv.sick-note.end-of-pay-notification.cron`
* `uv.cron.daysBeforeWaitingApplicationsReminderNotification` to `uv.application.reminder-notification.cron`
* `uv.cron.ldapSync` to `uv.security.directory-service.sync.cron`

<a name="3.0"/>

# 3.0 Migration

## Breaking Changes

### application.properties

Change:
* `uv.person.canBeManipulated` is now `false` by default
* `uv.security.auth` is now `default` by default



# New Properties Structure with 3.0

This is the yaml representation if you use the properties representation you need to convert e.g.

```
uv:
  application:
    reminder-notification:
      cron:
```
into
`uv.application.reminder-notification.cron`


```
uv:
  account:
    default-vacation-days:
    update:
      cron:
  application:
    reminder-notification:
      cron:
  development:
    testdata:
      create:
  mail:
    administrator:
    application-url:
    sender:
  security:
    auth:
    directory-service:
      identifier:
      last-name:
      first-name:
      mail-address:
      sync:
        cron:
      filter:
        member-of:
        object-class:
      active-directory:
        url:
        domain:
        sync:
          enabled:
          password:
          user-dn:
          user-search-base:
      ldap:
        url:
        base:
        manager-dn:
        manager-password:
        user-search-filter:
        user-search-base:
        sync:
          enabled:
          password:
          user-dn:
          user-search-base:
    oidc:
      client-id:
      client-secret:
      issuer-uri:
      logout-path:
  person:
    can-be-manipulated:
  sick-note:
    end-of-pay-notification:
      cron:
  workingtime:
    default-working-days:
```