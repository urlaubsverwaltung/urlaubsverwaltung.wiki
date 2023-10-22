##### Inhaltsverzeichnis  
[5.0 Milestone 1 Migration](#5.0m1)  
[5.0 Milestone 2 Migration](#5.0m2)  
[5.0 Milestone 3 Migration](#5.0m3)  

# Before you start

The 'Urlaubsverwaltung' needs ***Java 21 or later and a PostgreSQL 15.x or later***

<a name="5.0m1"/>

# 5.0.0 Milestone 1 Migration

## Important Announcement: MariaDB/MySQL

Urlaubsverwaltung is designed to provide our users a secure and stable platform. To guarantee this, the choice of the database is important. We decided to only support PostfresSQL in future releases starting with 5.x. Therefore we will provide a longer security support for the 4.x version, so that there will be enough time to move to PostgresSQL. See the [migration guide from MariaDB to PostgreSQL](https://github.com/urlaubsverwaltung/urlaubsverwaltung/wiki/Urlaubsverwaltung-5.0-Migration-Guide-To-PostgreSQL). Before you migrate your data. You need to upgrade to the latest version of 4.x.

## Deprecation's from Urlaubsverwaltung 4.x

Classes, methods and properties that were deprecated in Urlaubsverwaltung 4.x have been removed in this release. Please ensure that you aren’t calling deprecated apis before upgrading.

* Removed stackdriver (io.micrometer:micrometer-registry-stackdriver) dependency ([#1780](https://github.com/urlaubsverwaltung/urlaubsverwaltung/issues/1780))
* Removed old vacation overview api under `/api/vacationoverview` ([#1622](https://github.com/urlaubsverwaltung/urlaubsverwaltung/pull/1622))
* Removed password for local development. Just use an empty password.
* Removed `uv.account.defaultVacationDays` property. Please set this in the UI under "settings". ([#2352](https://github.com/urlaubsverwaltung/urlaubsverwaltung/issues/2352))
* Removed `uv.workingtime.defaultWorkingDays` property. Please set this in the UI under "settings". ([#2348](https://github.com/urlaubsverwaltung/urlaubsverwaltung/issues/2348))
* Removed to build a `urlaubsverwaltung.war` file. Please use the docker images or the `urlaubsverwaltung.jar` file. ([#3549](https://github.com/urlaubsverwaltung/urlaubsverwaltung/issues/3549))

## Configuration changes

Change:
* Default value of `uv.security.auth` changed from `development` to `oidc` ([#1659](https://github.com/urlaubsverwaltung/urlaubsverwaltung/issues/1659))
* Default value of gravatar was changed to `false` for new installations. ([#4006](https://github.com/urlaubsverwaltung/urlaubsverwaltung/issues/4006))
* Default value of months to apply vacation in advance was set to `18 months` for new installations. ([#3508](https://github.com/urlaubsverwaltung/urlaubsverwaltung/issues/3508))


<a name="5.0m2"/>

# 5.0.0 Milestone 2 Migration

## No support for Internet Explorer

We stop supporting Internet Explorer because JavaScript files are now included with `type=module`. Old browsers like IE11 do not support this. You can see which browsers no longer support the function at https://caniuse.com/es6-module.


<a name="5.0m3"/>

# 5.0.0 Milestone 3 Migration

## Deprecation's from Urlaubsverwaltung 4.x

* Removed LDAP and Active Directory as Security Provider ([#4147](https://github.com/urlaubsverwaltung/urlaubsverwaltung/pull/4147))

## Configuration changes

Change:
* Removed `uv.security.directory-service.*` that contains 'ldap' and 'active-directory'`
* Removed `uv.security.oidc.client-id`
* Removed `uv.security.oidc.client-secret`
* Removed `uv.security.oidc.issuer-uri`
* Removed `uv.security.oidc.logout-uri` 
* Removed `uv.security.oidc.scopes=openid,profile,email`

More information how to configure oidc the standard "spring boot way" can be found for [Spring Boot oAuth2/OIDC](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/core.html#oauth2login-boot-property-mappings) and for the [Resource Servers via JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)

* Added `uv.security.oidc.user-mappings.identifier` with the default value 'sub'
* Added `uv.security.oidc.user-mappings.email` with the default value 'email'
* Added `uv.security.oidc.user-mappings.family-name` with the default value 'family_name'
* Added `uv.security.oidc.user-mappings.given-name` with the default value 'given_name'

to manipulate how a user will be persisted in the urlaubsverwaltung based on the information from the authorization server.