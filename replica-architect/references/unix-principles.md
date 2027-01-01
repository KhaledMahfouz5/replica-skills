# UNIX Principles - Architecture Reference

Distilled from Eric Raymond, *The Art of Unix Programming* (2003), and adapted
for planning a clean-room rebuild of an existing piece of software. Read this
when you need depth on a specific principle while writing
`replica/architecture.md`.

## The 17 principles

| # | Principle | One-line rule |
| --- | --- | --- |
| 1 | Modularity | Simple parts joined by clean interfaces. |
| 2 | Clarity | Prefer obvious code over clever code. |
| 3 | Composition | Make parts connectable to other parts. |
| 4 | Separation | Keep policy away from mechanism, interface away from engine. |
| 5 | Simplicity | Add complexity only when the problem demands it. |
| 6 | Parsimony | Do not build a large program when a small one suffices. |
| 7 | Transparency | Make state and behaviour visible for inspection and debugging. |
| 8 | Robustness | Follows from simplicity and visibility, not from defensive bloat. |
| 9 | Representation | Put knowledge in data so the logic can stay dumb and reliable. |
| 10 | Least Surprise | Interfaces should behave the way a reasonable caller expects. |
| 11 | Silence | Say nothing on ordinary success. |
| 12 | Repair | Fix what you can; when you cannot, fail loudly. |
| 13 | Economy | Spend programmer time carefully; machine time is cheaper. |
| 14 | Generation | Generate repetitive work instead of hand-editing it. |
| 15 | Optimization | Get it working first, then polish the bottleneck. |
| 16 | Diversity | Distrust any claim that one way is the only way. |
| 17 | Extensibility | Leave seams for the future without building for it today. |

## What they mean for a clone architecture

A clone does not have to inherit the original's architecture. It only has to
deliver the original's features. These principles are the lens for drawing
boundaries that are easy to build, test and change.

### 1. Boundaries: Modularity, Simplicity, Parsimony

- State each component's job in one sentence with no "and", "or" or "also".
  If you cannot, the boundary is wrong.
- You should be able to test or reuse one part without dragging in the rest.
- Prefer boring, well-documented libraries that do one job over a framework
  that owns the whole lifecycle.
- Resist abstraction layers before the second real use. The vertical slice is
  allowed to be ugly; the interfaces still have to be clean.
- Ask of every stack row in `architecture.md`: what breaks if we remove this?
  If nothing breaks, remove it.

### 2. Connections: Composition, Separation, Least Surprise

- Keep *what* (policy: who may do what, which status wins, what to send) up at
  the caller or the rule layer. Keep *how* (mechanism: persist, fetch, charge,
  notify) in a component that does not know the business rules.
- Define every route, API, system and job by input, output, caller and failure
  contract. Return values or streams rather than writing to a hardcoded sink
  so the caller decides what happens next.
- Avoid flag arguments that switch a component between unrelated behaviours.
  They hide two responsibilities behind one name.
- Keep the common case obvious: predictable paths, names, status codes and
  error shapes. Put the rare case behind an explicit, named operation.

### 3. Data and visibility: Representation, Clarity, Transparency, Silence

- When you see a long chain of conditionals dispatching on a value, that value
  belongs in data: a table, an enum with a check constraint, a config record.
- Name one authoritative source of truth for each fact, and say which layer
  owns it in `architecture.md`. Derived state should be derivable, not stored
  twice.
- Put hard invariants in the database or the engine's authority layer, not in
  the UI. A rule enforced only by a button can be bypassed.
- Make state inspectable: structured logs, explicit status fields, traceable
  job runs. Do not swallow errors into generic messages.
- Successful background jobs and normal responses should be quiet. Noise on
  success makes pipelines and integrations harder to compose.

### 4. Failure: Repair, Robustness

- Write the failure contract for every interface before implementing it:
  what error is returned, what state is left behind, and whether the operation
  can be retried safely.
- Fail loudly at boundaries: invalid input, denied permission, missing key,
  corrupt save. A silent wrong answer is worse than a visible error.
- Where retries happen (webhooks, payments, sync, network calls), define
  idempotency up front rather than patching duplicates later.

### 5. Time and change: Economy, Generation, Optimization, Diversity, Extensibility

- Prototype the core loop end to end before optimizing anything. Measure
  before tuning.
- Let code generation, migrations, scripts and templates handle repetitive
  work instead of hand-maintaining parallel lists.
- Design seams (interfaces, schemas with version fields, event names) that
  admit future change, but do not build speculative features today.
- Principle 16 applies to this document too. If the original's domain or the
  chosen platform has a good reason to break a rule, record the trade-off in
  `architecture.md` and move on. The principles are tools, not a checklist to
  obey blindly.

## Platform notes

- **browser**: composition shows up as small routes and server actions with
  clear input/output contracts; representation as a normalized schema with
  constraints; separation as business rules outside React components.
- **os**: composition shows up as focused services and repositories; silence
  and least surprise as predictable permission prompts and clean file/CLI
  output; transparency as visible local state and explicit sync conflicts.
- **game**: composition shows up as data-driven components and systems that
  read and write declared state; representation as resources/config rather
  than branching logic; repair as save validation, migration and rollback.
