# Security, compatibility, and persistence

Treat these concerns as contract design, not cleanup after implementation.

## Contents

- [Separate validation from other controls](#separate-validation-from-other-controls)
- [Design security before adapters](#design-security-before-adapters)
- [Protect object properties and outputs](#protect-object-properties-and-outputs)
- [Bound resource use](#bound-resource-use)
- [Handle errors and observability safely](#handle-errors-and-observability-safely)
- [Classify contract changes](#classify-contract-changes)
- [Migrate contracts safely](#migrate-contracts-safely)
- [Keep persistence replaceable](#keep-persistence-replaceable)

## Separate validation from other controls

Keep each responsibility explicit:

| Concern | Question | Zod's role |
|---|---|---|
| Structural validation | Does the value have the expected representation? | Primary runtime parser |
| Semantic validation | Is the value meaningful in the current context? | Simple local invariants only; application logic for stateful rules |
| Authentication | Who is the caller? | None |
| Authorization | May this actor perform this action on this resource/property? | May shape identifiers; never decides permission |
| Sanitization | Should accepted content be rewritten or reduced? | Only explicit normalization; use context-specific tools for dangerous content |
| Output encoding | Is data safe in its destination context? | None |
| Query safety | Can data alter a command/query? | None; use parameterization and safe APIs |
| Transactional integrity | Does the invariant survive concurrency or partial failure? | None |
| Resource protection | Can valid input exhaust time, memory, money, or downstream quotas? | Enforce size/count bounds; add rate, timeout, and budget controls elsewhere |

Do not describe a system as secure merely because inputs parse.

## Design security before adapters

For every capability:

1. Identify assets and sensitive properties.
2. Identify actors, credentials, and trust assumptions.
3. Define allowed actions and relationships.
4. Deny by default.
5. Validate authorization for every request or operation.
6. Check object-level and property-level access, not only endpoint access.
7. Define behavior for replay, duplicate delivery, cancellation, timeout, and partial failure.
8. Define logs and audit events without recording secrets or unnecessary personal data.
9. Test denied paths as carefully as successful paths.

Keep authentication and authorization inputs outside user-controlled payloads. Derive caller identity from the trusted execution context.

## Protect object properties and outputs

Use narrow command schemas to prevent mass assignment:

```ts
const UpdateProfileInputSchema = z.strictObject({
  displayName: z.string().trim().min(1).max(80),
});
```

Do not derive a client update schema by making a complete internal entity partial if the entity contains roles, ownership, billing state, moderation flags, or secrets.

Use narrow output schemas to prevent excessive data exposure. Validate or explicitly construct the outgoing projection. Test that sensitive fields are absent even when the source object contains them.

Treat property visibility and editability as authorization decisions, not only schema decisions. Two actors may require distinct input or output contracts.

## Bound resource use

Add explicit limits where untrusted input can multiply work:

- string and collection lengths
- nesting depth
- uploaded or decoded size
- pagination/window size
- regex complexity
- fan-out count
- retry count and timeout
- monetary or third-party quota
- rate and concurrency

A structurally valid request can still be an abuse case. Record budgets independently from field schemas when enforcement belongs to infrastructure or application logic.

## Handle errors and observability safely

Define stable external error variants and keep diagnostic detail internal.

- Redact credentials, tokens, secrets, raw personal data, and entire rejected payloads.
- Avoid revealing record existence when authorization policy forbids it.
- Distinguish client-correctable validation errors from authorization failures, conflicts, transient failures, and internal contract violations.
- Record schema or contract versions in telemetry when useful.
- Alert on repeated impossible enum values, unknown fields, signature failures, or producer drift.
- Do not make logs another unvalidated public boundary.

## Classify contract changes

Analyze compatibility from each producer and consumer direction:

| Change | Typical risk |
|---|---|
| Add required input field | Breaking for existing producers |
| Add optional input field | Often compatible, but can alter behavior or strict consumers |
| Remove accepted input field | Breaking for producers still sending it |
| Tighten input validation | Breaking for previously accepted values |
| Loosen input validation | May be compatible for producers but unsafe for downstream assumptions |
| Add output field | Often compatible, but breaks strict consumers or confidentiality assumptions |
| Remove/rename output field | Breaking for consumers |
| Widen output union | Breaking for exhaustive consumers |
| Narrow output union | May break producers or documented behavior |
| Change default/coercion/transform | Behavioral breaking change even if static shape is unchanged |
| Change error code or discriminant | Breaking for consumers |

Verify actual consumers. “Optional” and “additive” are not universal synonyms for safe.

## Migrate contracts safely

When a change is not atomic:

1. Introduce the new schema beside the old schema.
2. Parse or identify versions at the boundary.
3. Translate both versions into one current domain model.
4. Keep version-specific behavior in adapters.
5. Test old and new contract examples against the shared behavior.
6. Add observability for old-version use and parse failures.
7. Migrate stored representations independently.
8. Remove the old contract only after its support policy is satisfied.

Prefer explicit version fields or separately owned entry points over heuristic shape detection when ambiguity is possible.

## Keep persistence replaceable

Treat persistence as an adapter with its own representation and constraints:

```text
stored record
    ↓ record parser and mapper
domain value
    ↓ domain operation
domain result
    ↓ mapper and write constraints
stored mutation
```

Keep these persistence concerns outside the domain contract:

- table/collection names
- column names and storage encodings
- indexes and query plans
- foreign keys and uniqueness mechanisms
- optimistic/pessimistic concurrency
- transaction and isolation semantics
- migration bookkeeping
- vendor error codes

Repeat critical invariants in persistence constraints where another writer, race, or partial failure could violate them.

For zero-downtime representation changes, prefer an expand-migrate-contract sequence:

1. Expand storage to support both representations.
2. deploy adapters that read old and new and write the compatible form
3. backfill and verify data
4. switch reads/writes to the new representation
5. contract storage only after old code and data are gone

Do not confuse a generated database declaration with a completed migration plan.
