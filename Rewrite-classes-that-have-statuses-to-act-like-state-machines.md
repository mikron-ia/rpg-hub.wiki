This is a concept to be considered.

## Concept

The idea is simple:

- Every major class (`Story`, `Character`, `CharacterSheet`, `Recap`, etc.) has a set of *n* variables (*n > 0*) that define its state
- An existing example that is closest to the concept: `Session` status
- Variables have defined exits for each value, for example `in progress` session can move to `interrupted` or `completed` only
- Most other parameters - like `visibility` are determined by statuses **on save**, and is stored in DB; **this will result in denormalisation** (as there will be fields in DB that depend on other fields), but this seems to be the only way to use them quickly and in the way they are used now (avoiding a strong refactoring); optionally, drop it into another table not to contaminate the original
- States would be visible to GM, and in some cases to players

![Epic states](https://imgur.com/NtLCWll)

## Possible variables for classes

### Session

`todo`

### Story

#### Publicity

- hidden
- to be published
- public

#### Completness

placeholder, draft, in writing, written

#### Progress

planned, in progress, done

### Character

#### Publicity

- hidden
- to be published
- public

#### Completness

placeholder, draft, in writing, written

### Recap

`todo`

### Character sheet

`todo`

### Group

`todo`