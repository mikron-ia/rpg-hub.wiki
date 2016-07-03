This page contains project for access control system. Issues concerning the subject: [#62](/mikron-ia/rpg-hub/issues/62).

## General concept
1. System should be RBAC
1. Very little, if anything, should be resting on log in. The fact that user exist should not give them much. All should be consciously awarded.
1. Game roles (`Player`, `GM`) are separated from administrative roles (`Admin`) and from epic-specific assignments (`Main GM`, `Epic GM`, `Player`, `Watcher`)

## Specific roles

### General
`User` - this is a very basic role without any specific `Epic` access. Generally, this will group all basic privileges for user that is logged in
`Player` - player is a person that plays in any of the epics, therefore has access to epic-specific part of the frontend, but not to the back-end
`GM` - gamemaster is a person that creates and manages teh epics, therefore has access to epic-specific parts of the frontend (for easy use in-game) and backend (for management)
`Admin` - hub-specific role; person with admin rights has rights to manage users

### Epic-specific
`Main GM` - only one for epic, mandatory for epic; this is the person responsible for the entirety of the epic
`Epic GM` - one or more for epic is mandatory; main GM is selected from those; those are people somehow connected to the epic, either assisting or co-GM-ing
`Player` - zero or more for epic; once the epic has started, less than one should generate a warning; those are people playing in the epic
`Watcher` - zero or more for epic; those are people who do not GM nor play, but have right to view some of the epic data