# Contract-design artifacts

Use these templates as working artifacts. Adapt names and storage locations to repository conventions. Keep implementation details out until the contract gate passes.

## Contents

- [Capability brief](#capability-brief)
- [Boundary inventory](#boundary-inventory)
- [Invariant catalog](#invariant-catalog)
- [Schema catalog](#schema-catalog)
- [Security decision matrix](#security-decision-matrix)
- [Contract test matrix](#contract-test-matrix)
- [Contract gate report](#contract-gate-report)

## Capability brief

```markdown
# <Capability>

## Outcome
<Observable outcome from the actor's perspective>

## Actors
- <Actor>: <allowed objectives>

## Domain terms
- <Term>: <precise, implementation-neutral definition>

## Scenarios
1. Given <state>, when <action>, then <outcome>.

## Forbidden outcomes
- <Outcome that must never occur>

## Out of scope
- <Explicit exclusion>

## Open decisions
- <Decision that changes the contract>
```

Prefer concrete scenarios over abstract adjectives such as “flexible,” “secure,” or “scalable.”

## Boundary inventory

```markdown
| Boundary | Producer → Consumer | Trust | Raw form | Parsed form | Sensitive fields | Authorization | Limits/replay | Failure | Compatibility |
|---|---|---|---|---|---|---|---|---|---|
| <name> | <A → B> | <untrusted/partial/trusted> | <shape/encoding> | <domain value> | <fields> | <decision> | <constraints> | <behavior> | <policy> |
```

Include database reads and third-party responses when they can drift. Include public outputs because they cross a confidentiality and compatibility boundary.

## Invariant catalog

Classify each rule so it is enforced at the right layer:

```markdown
| Invariant | Example violation | Structural | Semantic | Authorization | Transactional | Persistence constraint | Owner |
|---|---|---:|---:|---:|---:|---:|---|
| <rule> | <counterexample> | yes/no | yes/no | yes/no | yes/no | yes/no | <module> |
```

- **Structural:** type, format, range, required field, discriminant.
- **Semantic:** meaning in the current business context.
- **Authorization:** actor may perform action on resource/property.
- **Transactional:** must remain true under concurrency and partial failure.
- **Persistence constraint:** must remain true regardless of writer.

One invariant may require more than one enforcement point.

## Schema catalog

```markdown
| Schema | Boundary/capability | Input type | Output type | Unknown keys | Owner | Consumers | Version |
|---|---|---|---|---|---|---|---|
| <NameSchema> | <purpose> | <wire/raw> | <parsed/domain> | <reject/strip/preserve> | <module> | <callers> | <policy> |
```

Record why schemas are separate when their fields look similar.

## Security decision matrix

```markdown
| Actor | Action | Resource | Property scope | Preconditions | Decision | Audit event |
|---|---|---|---|---|---|---|
| <actor> | <action> | <resource> | <allowed fields> | <context> | allow/deny | <event/redaction> |
```

Add size/rate budgets, idempotency, replay rules, secret handling, and logging restrictions below the matrix.

## Contract test matrix

```markdown
| Case | Boundary/schema | Input | Expected result | Security/compatibility reason |
|---|---|---|---|---|
| canonical success | <schema> | <example> | parsed value | baseline |
| missing required field | <schema> | <example> | stable validation failure | structural |
| unknown property | <schema> | <example> | reject/strip/preserve | mass assignment/compatibility |
| unauthorized property | <operation> | <example> | deny | property authorization |
| sensitive output source | <output schema> | <example> | secret absent | confidentiality |
| prior version | <schema> | <example> | accept/translate/reject | compatibility |
```

Add boundary values, malformed encodings, duplicate/replayed operations, concurrency cases, and external-producer drift as applicable.

## Contract gate report

Return a compact report before implementation:

```markdown
## Contract gate

Status: PASS | BLOCKED

Resolved:
- <decision>

Contracts:
- <schema and responsibility>

Security:
- <control and owner>

Compatibility:
- <classification and migration>

Verification:
- <test seam and cases>

Unresolved:
- <decision required before implementation>
```

Do not mark the gate as passed while a missing decision is hidden in a permissive type or schema.
