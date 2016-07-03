This page contains project for access control system. Issues concerning the subject: [#62](/mikron-ia/rpg-hub/issues/62).

## General concept
1. System should be RBAC
1. Very little, if anything, should be resting on 'logged in' logic. The fact that user exist should not give them much. All rights should be consciously awarded.
1. Main carrier of rights on the part of objects protected will be `Epic` object; user will have access to a given epic to the extent of their role in it (`MG` or `Player`) or they will have no access to any of its parts; it is not possible, for example, to have access to one `Story` only.
1. Game roles (`Player`, `GM`) are separated from administrative roles (`Admin`, `Manager`) and from epic-specific assignments (`Main GM`, `Epic GM`, `Player`, `Watcher`)
1. A person may hold several roles and they may differ between epics; for instance, they may be GM for story A & B, and player for stories C, D, and E. In such case, they will have both `GM` and `Player` role in RBAC, and specifics will be assigned to given epics. This makes being both a player and GM in one epic possible; while this makes little sense, there is no reason to block this, as someone might find it useful, and if not, it will not be used.

## Specific roles

### Area access
* `User` - this is a very basic role without any specific access. Generally, this will group all basic privileges for user that is logged in, and should be inherited by all remaining roles
* `Player` - player is a person that plays in any of the epics, therefore has access to epic-specific part of the frontend, but not to the back-end
* `GM` - gamemaster is a person that creates and manages teh epics, therefore has access to epic-specific parts of the frontend (for easy use in-game) and backend (for management)
* `Admin` - hub-specific role; person with admin rights has rights to manage users

### Epic-specific
* `Main GM` - only one for epic, mandatory for epic; this is the person responsible for the entirety of the epic; done via field in `epic` table
* `Epic GM` - one or more for epic is mandatory; main GM is selected from those; those are people somehow connected to the epic, either assisting or co-GM-ing; done via `epic_gms` table
* `Player` - zero or more for epic; once the epic has started, less than one should generate a warning; those are people playing in the epic; done via `epic_players` table
* `Watcher` - zero or more for epic; those are people who do not GM nor play, but have right to view some of the epic data; done via `epic_watchers` table
