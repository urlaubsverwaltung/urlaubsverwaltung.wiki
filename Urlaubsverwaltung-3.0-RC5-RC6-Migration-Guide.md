# Breaking Changes

## API-Change

* `api/availability` now uses `personId` instead of `loginName`. The id of a person can be discovered via `api/person`

## Permissions

* `/api/vacationoverview` is accessible with the Office/Department Head/Boss/Second Stage Authority roles
* `/api/workdays` only accessible with the Office role
* `/api/holidays` only accessible with the Office role
* `/api/persons` only accessible with the Office role
* `/api/departments` only accessible with the Office role
* `/api/sicknotes` only accessible with the Office role
* `/api/vacations` only accessible with the Office role
* `/api/absences` only accessible with the Office role



