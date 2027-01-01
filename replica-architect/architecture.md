# Architecture: {{your app}} (a rebuild of {{app}}'s core features)

## Stack

| layer | choice | why |
| --- | --- | --- |
| web | | |
| database | | |
| auth | | |
| payments | | |
| email | | |
| jobs | | |
| hosting | | |

## Schema

Tables: {{n}}. Access rules: {{RLS | data-layer checks}}.

```sql
-- or see replica/schema.sql
```

## API

| method path | does | who | input | output | flow |
| --- | --- | --- | --- | --- | --- |

Webhooks in: {{...}}  Webhooks out: {{...}}
Jobs: {{name, schedule, what it does}}

## UNIX design check

Purpose (one sentence, no "and"): {{what this clone does}}

| component | one thing it does | input | output | failure contract |
| --- | --- | --- | --- | --- |

Policy vs mechanism: {{where decisions live / where dumb execution lives}}
Authoritative data: {{one owner per fact; constraints that cannot be bypassed}}
Deliberately left out: {{what simplicity / parsimony deferred}}
Trade-offs: {{any UNIX principle broken, and why}}
Principles and anti-patterns live in the `replica-architect/references/`
folder of the skill (`unix-principles.md`, `unix-anti-patterns.md`).

## The parts that bite

- time zones:
- idempotency:
- races:

## Build order

1. Vertical slice: {{screens, tables, routes}}
2. Must-haves:
3. Should-haves:
4. Fixes from replica-entrepreneur:
