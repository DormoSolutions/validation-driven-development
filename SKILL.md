---
name: validation-driven-development
description: Design and implement TypeScript systems from executable Zod contracts before choosing frameworks, transports, databases, or ORMs. Use when starting or reshaping a TypeScript feature, defining client-server or service boundaries, modeling domain data and invariants, replacing duplicated handwritten types with schema inference, establishing end-to-end type safety from one schema shared across frontend, backend, and ORM, planning validation and security controls, reviewing unsafe boundary handling, or evolving a data contract without coupling it to persistence.
---

# Validation-Driven Development

Treat validated meaning—not a database row, wire payload, UI model, or framework—as the durable center of the system. Establish requirements, trust boundaries, invariants, security decisions, and executable contracts before implementing adapters.

Do not equate validation with “add Zod to a handler.” Use Zod as the runtime anchor for data contracts, TypeScript as the compile-time projection of parsed data, and adapters as replaceable translations to transports and persistence.

Why this pays: TypeScript types are erased before runtime; schemas survive. Once the validation code exists, the types are free through inference — and when client, server, and ORM adapters import the same contract, one source of truth types the entire stack. The compiler catches cross-layer drift before you ship; the same schema rejects bad data in production.

## Apply the non-negotiable principles

1. Treat every value crossing a trust boundary as `unknown`.
2. Parse once at the boundary; pass only parsed values inward.
3. Derive runtime-data types from schemas. Do not maintain a parallel handwritten type for the same shape.
4. Distinguish raw input from parsed output with `z.input` and `z.output` whenever coercion, defaults, transforms, or codecs make them differ.
5. Define separate contracts for separate capabilities. Do not expose one broad entity schema for create, update, persistence, administration, and public output.
6. Validate outgoing data as deliberately as incoming data. Output contracts prevent accidental disclosure and detect producer drift.
7. Keep domain contracts independent of frameworks, protocols, databases, and ORMs. Put integration details in adapters.
8. Enforce critical invariants again where failure can still occur: authorization logic, database constraints, transactions, and external-service checks.
9. Treat schema changes as product and compatibility decisions, not local refactors.
10. Prefer explicit, small contracts over generic schema factories and elaborate type machinery.
11. Derive client, server, and — wherever the tool allows — persistence-adapter types from the same imported contract module. A contract that exists in two copies is two contracts.

## Choose the operating mode

- **Design a new capability:** run the complete workflow before feature implementation.
- **Change an existing capability:** inspect current payloads, callers, schemas, persistence mappings, and tests first; migrate contracts incrementally.
- **Make a small contract change:** extend the shared schema, let inference propagate to every importing layer, parse at the affected boundary, and re-check adapter conformance. Reserve the full workflow for new capabilities and reshaped boundaries.
- **Review or diagnose:** map boundaries and report contract gaps without changing implementation unless the user asks for fixes.
- **Prototype:** label the work disposable and record every unvalidated assumption. Do not silently promote the prototype to production.

## Run the workflow

### 1. Establish the meaning

Define the capability in domain language before defining fields:

- Identify actors, resources, actions, outcomes, and forbidden outcomes.
- Establish a small glossary for overloaded terms.
- Describe lifecycle states and valid transitions.
- Write representative examples, counterexamples, empty cases, boundary values, and adversarial cases.
- Separate structural rules from contextual business invariants.
- Surface contradictions between stated requirements and existing behavior.

Do not invent fields merely because a familiar database model usually contains them.

### 2. Inventory the boundaries

List every place data enters or leaves the trusted core, including user input, environment variables, files, caches, persistence, messages, external services, logs, and public outputs.

For each boundary, record:

- producer and consumer
- trust level
- raw representation
- parsed representation
- sensitivity and permitted fields
- identity and authorization requirements
- size, rate, replay, and idempotency constraints
- failure behavior
- compatibility expectations

Use the boundary worksheet in [artifacts.md](references/artifacts.md).

### 3. Define security decisions separately

Specify authentication, authorization, property-level access, resource limits, replay handling, redaction, auditability, and failure behavior before implementation.

Never claim that a passing Zod parse proves a request is authorized, safe to render, safe to execute as a query, free of malicious content, or valid under concurrent state. Read [security-and-evolution.md](references/security-and-evolution.md) for the security matrix and required distinctions.

### 4. Design the contract catalog

Create schemas around capabilities and boundaries:

- command/input schemas for accepted requests
- domain schemas for parsed values and invariants
- event schemas for facts that cross process or time boundaries
- public output schemas containing only permitted fields
- stable error/result schemas when errors cross a boundary
- adapter-owned schemas for untrusted persistence or external-service representations

Keep names explicit, such as `CreateWidgetInputSchema`, `WidgetSchema`, and `CreateWidgetResultSchema`. Avoid ambiguous names such as `WidgetData`.

Choose unknown-key behavior intentionally:

- Reject unexpected input fields when they indicate mistakes or mass-assignment risk.
- Strip fields when producing an intentional projection.
- Pass unknown fields through only for a documented extensibility requirement.

Read [contract-patterns.md](references/contract-patterns.md) before writing non-trivial schemas.

### 5. Implement executable contracts

Follow the repository's installed Zod version and module conventions. For current Zod 4 code, prefer:

```ts
import * as z from "zod";

export const CreateWidgetInputSchema = z.strictObject({
  name: z.string().trim().min(1).max(120),
  visibility: z.enum(["private", "shared"]),
});

export type CreateWidgetInput = z.input<
  typeof CreateWidgetInputSchema
>;
export type CreateWidgetCommand = z.output<
  typeof CreateWidgetInputSchema
>;

export const WidgetSchema = z.object({
  id: z.uuid(),
  name: z.string(),
  visibility: z.enum(["private", "shared"]),
});

export type Widget = z.infer<typeof WidgetSchema>;
```

Use `safeParse` when invalid input is an expected branch. Use `parse` when invalid data indicates a programming, configuration, or producer-contract failure that should stop the operation.

Map Zod issues into a stable boundary error shape. Do not expose secrets, raw inputs, stack traces, or internal implementation details.

### 6. Establish the trusted core and adapters

Make internal functions accept parsed domain values, not `unknown`, raw request objects, database rows, or vendor payloads.

Place translation at seams:

```text
untrusted representation
        ↓ parse/decode
validated domain value
        ↓ business rules and authorization
domain result
        ↓ project/encode/validate
outgoing representation
```

Let each persistence or transport adapter satisfy the contract without becoming the contract. Keep storage-only fields, indexes, foreign keys, transaction rules, and serialization quirks inside the relevant adapter.

Do not blindly generate a database schema from Zod. Generation may reduce duplication, but Zod cannot fully express relational integrity, indexes, isolation, concurrency, or migration safety. Preserve critical constraints in the database and verify the adapter mapping.

### 7. Specify verification before feature code

Write a contract test matrix covering:

- canonical valid examples
- malformed types and structures
- minimum, maximum, empty, null, missing, and unknown-field cases
- semantic invariant failures
- input-to-output transformations
- codec round trips where applicable
- stable error/result variants
- output field allowlists and sensitive-field absence
- authorization decisions for actors, actions, resources, and properties
- compatibility with supported contract versions
- adapter conformance using the same contract examples

Prefer behavior-level tests at boundary seams. Do not assert Zod internals.

### 8. Pass the contract gate

Begin implementation only when all applicable statements are true:

- Domain terms and capability scope are unambiguous.
- Valid, invalid, and adversarial examples exist.
- Every untrusted input and externally observable output has an owner and contract.
- Raw input and parsed output types are explicit where they differ.
- Unknown-key, nullability, optionality, defaults, and error behavior are intentional.
- Authentication and authorization rules are distinct from structural validation.
- Sensitive output fields and logging/redaction rules are explicit.
- Persistence invariants and transactional requirements are identified.
- Compatibility impact and migration strategy are known.
- The contract test matrix is reviewable.

If the gate cannot pass, state the unresolved decisions. Do not hide them behind permissive schemas, `any`, casts, or deferred validation.

### 9. Implement behind the contracts

Build the smallest adapters and domain operations that satisfy the approved contracts. Re-parse all external producer data, including database results when the storage can drift or is outside the process's exclusive control.

Avoid redundant parsing between internal functions that already accept parsed types. Avoid schema creation in hot paths. Import types with `import type` when runtime schema code is not needed; import the schema value wherever runtime parsing is required.

### 10. Evolve deliberately

Classify each schema change as compatible, conditionally compatible, or breaking for every producer and consumer. Do not assume that adding an optional field or accepting more input is harmless in every direction.

Keep old and new contracts side by side when consumers cannot move atomically. Translate at adapters, test both versions, migrate data separately, observe usage, and remove the old contract only after its support window closes.

Read [security-and-evolution.md](references/security-and-evolution.md) before changing a published or persisted contract.

## Share one contract across layers

A same-language stack is what makes end-to-end enforcement possible: frontend, backend, and ORM adapters can all import one schema module, and the compiler flags any layer that drifts from it before shipping.

- Export each contract from one importable location every layer can reach, such as a shared package or module.
- Reuse input schemas for client-side form validation and output schemas to parse responses. The server parses with the same objects. Never re-declare the shape locally.
- Keep the database schema adapter-owned; stored records may carry fields the application does not model. Where the ORM accepts a type parameter for a column or model, supply the schema-inferred type instead of a handwritten one.
- Add a compile-time conformance check between adapter row types and contract output types so ORM drift breaks the build.
- Any wiring — direct shared imports, typed RPC, or generated clients — is acceptable when every layer's types trace back to the same schema, never to a copy.

See [contract-patterns.md](references/contract-patterns.md) for the sharing and conformance patterns.

## Keep TypeScript honest

- Enable `strict`; strongly consider `exactOptionalPropertyTypes` and `noUncheckedIndexedAccess`.
- Prefer `unknown` to `any` at boundaries.
- Use discriminated unions for result and lifecycle variants.
- Use `never` exhaustiveness checks when all variants must be handled.
- Use `satisfies` to check declarations without widening their inferred literal types.
- Use assertions only after a documented proof that runtime validation cannot express.
- Keep handwritten interfaces for behavioral abstractions and adapter seams, not duplicate data shapes already defined by Zod.

## Load references progressively

- Read [contract-patterns.md](references/contract-patterns.md) for Zod and TypeScript implementation patterns.
- Read [artifacts.md](references/artifacts.md) when producing a discovery brief, boundary inventory, schema catalog, or contract test matrix.
- Read [security-and-evolution.md](references/security-and-evolution.md) for security controls, compatibility analysis, and persistence migration.
- Read [foundations.md](references/foundations.md) when checking sources, updating the skill for a new Zod or TypeScript version, or comparing this workflow with related skills.
