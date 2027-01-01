# UNIX Anti-Patterns - Architecture Catalogue

Symptoms to watch for while reading the recon map and drafting
`replica/architecture.md`, with the principle each one violates and the shape
of the fix. Also useful when reviewing `replica-build` or `replica-backend`
against the architecture you wrote.

## God service / God module

**Violates:** Modularity, Simplicity, Separation

**Symptoms:** One route, controller, manager or system handles validation,
persistence, notifications and logging. Its name is vague: `handle()`,
`process()`, `Manager`, `Service`. To test one behaviour you must set up all
of them.

**Fix:** Split by the distinct jobs, each with a one-sentence description and
its own input/output contract. Let the caller orchestrate them.

## Policy tangled with mechanism

**Violates:** Separation, Composition

**Symptoms:** A persistence or transport helper decides business rules
("if admin, save to this table and send email"), or a UI button is the only
place an invariant is enforced.

**Fix:** The helper saves what it is told. The caller or rule layer decides
who, where and whether. Hard invariants move into the schema or the engine's
authoritative state.

## Flag-driven behaviour

**Violates:** Modularity, Least Surprise

**Symptoms:** A boolean or mode flag changes what a component fundamentally
does (`process(x, notify=true)`, `sync(full=true)`). Each flag doubles the
test matrix and hides a second responsibility.

**Fix:** Name the two operations separately, or pass data that describes the
work instead of a switch that changes the code path.

## Hardcoded sink or source

**Violates:** Composition, Separation

**Symptoms:** A component writes its result straight to an email, a file, a
UI toast or a third-party API, so nothing else can consume it.

**Fix:** Return the value or emit an event. Let a thin outer layer decide
where it goes. This is what makes webhooks, CLI output and background jobs
composable.

## Logic that belongs in data

**Violates:** Representation, Clarity

**Symptoms:** Long `if/elif` chains mapping statuses to labels, permissions,
prices or colours; lookup tables buried inside functions; rules that require a
code change and redeploy to update.

**Fix:** Move the mapping into a table, enum, config file or schema constraint.
Leave the logic as a lookup plus a safe default or loud error.

## Implicit state

**Violates:** Transparency, Robustness

**Symptoms:** Global mutable state, hidden caches, jobs that depend on
unrecorded prior runs, or two stored copies of the same fact that can drift.

**Fix:** Name one authoritative owner per fact, pass state explicitly across
boundaries, and write derived state where it can be recomputed or is clearly
marked as a cache.

## Silent failure

**Violates:** Repair, Transparency, Robustness

**Symptoms:** Caught errors that log nothing and return `null`, empty results
on invalid input, or a job that exits 0 when it did no work.

**Fix:** Define the failure contract on the interface: return a typed error,
raise, or exit non-zero with a useful message. State what partial work may
remain and how a retry behaves.

## Chatty success

**Violates:** Silence, Composition

**Symptoms:** Banners, progress noise, verbose logs or extra prose on normal
success from a CLI, job or endpoint that other programs consume.

**Fix:** Emit clean data on success and diagnostics on stderr or structured
logging. Keep human-facing output in the presentation layer.

## Premature abstraction

**Violates:** Simplicity, Parsimony, Economy

**Symptoms:** Plugin systems, generic factories, interfaces with one
implementation, or a shared package built before the vertical slice exists.

**Fix:** Write the direct version for the first use. Introduce an abstraction
when the second real consumer makes the seam obvious.

## Leaky interface

**Violates:** Modularity, Least Surprise, Extensibility

**Symptoms:** Callers must know internal table names, file paths, cache keys
or provider quirks to use a component correctly.

**Fix:** Expose the smallest stable vocabulary the caller needs. Hide storage
and provider details behind the component's declared input and output.

## Premature optimization

**Violates:** Optimization, Economy

**Symptoms:** Caching, batching or custom infrastructure chosen before the
core flow runs once, usually at the cost of clarity.

**Fix:** Ship the vertical slice first. Optimize the part that measurement
shows is slow, and note the trade-off if it costs simplicity.
