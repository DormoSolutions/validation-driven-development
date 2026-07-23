# Contract patterns

Use these patterns selectively. Match the repository's installed Zod version instead of copying syntax blindly.

## Contents

- [Use one-way parsing for untrusted input](#use-one-way-parsing-for-untrusted-input)
- [Separate wire, domain, and public output](#separate-wire-domain-and-public-output)
- [Use input and output types deliberately](#use-input-and-output-types-deliberately)
- [Model results and states as discriminated unions](#model-results-and-states-as-discriminated-unions)
- [Use codecs for reversible representations](#use-codecs-for-reversible-representations)
- [Compose capability schemas](#compose-capability-schemas)
- [Choose unknown-key behavior](#choose-unknown-key-behavior)
- [Use brands only when confusion is costly](#use-brands-only-when-confusion-is-costly)
- [Validate outputs](#validate-outputs)
- [Derive every layer from one contract](#derive-every-layer-from-one-contract)
- [Map validation failures](#map-validation-failures)
- [Keep compiler guarantees strong](#keep-compiler-guarantees-strong)
- [Avoid common failure patterns](#avoid-common-failure-patterns)

## Use one-way parsing for untrusted input

Accept `unknown` at the edge and return only parsed output:

```ts
import * as z from "zod";

export const MoneyInputSchema = z.strictObject({
  currency: z.enum(["USD", "EUR"]),
  amount: z.number().finite().nonnegative(),
});

export type Money = z.output<typeof MoneyInputSchema>;

export function parseMoney(value: unknown): Money {
  return MoneyInputSchema.parse(value);
}
```

Do not cast raw data to `Money`. Do not type raw JSON as `Money` before parsing it.

Use `safeParse` when the caller needs a normal failure branch:

```ts
const result = MoneyInputSchema.safeParse(raw);

if (!result.success) {
  return { kind: "invalid-input" as const, issues: result.error.issues };
}

return processMoney(result.data);
```

Parse once. Pass `result.data`, not the original `raw` value.

## Separate wire, domain, and public output

Do not force one schema to represent incompatible responsibilities:

```ts
import * as z from "zod";

export const CreateMemberInputSchema = z.strictObject({
  email: z.email(),
  displayName: z.string().trim().min(1).max(80),
});

export const MemberSchema = z.object({
  id: z.uuid(),
  email: z.email(),
  displayName: z.string(),
  createdAt: z.date(),
});

export const PublicMemberSchema = MemberSchema.pick({
  id: true,
  displayName: true,
});

export type CreateMemberInput = z.input<
  typeof CreateMemberInputSchema
>;
export type CreateMemberCommand = z.output<
  typeof CreateMemberInputSchema
>;
export type Member = z.output<typeof MemberSchema>;
export type PublicMember = z.output<typeof PublicMemberSchema>;
```

Let an adapter map a persistence record or vendor response into `Member`. Do not expose the record directly.

## Use input and output types deliberately

Use `z.input` for the representation accepted by a parser and `z.output` for the representation trusted afterward:

```ts
const PortSchema = z.coerce.number().int().min(1).max(65_535);

type PortSource = z.input<typeof PortSchema>;   // unknown by default
type Port = z.output<typeof PortSchema>;        // number
```

Use `z.infer` as an alias for `z.output` when input and output do not need separate names.

Do not hide a representation change behind `z.infer`. Naming both sides makes adapter responsibilities visible.

## Model results and states as discriminated unions

Represent mutually exclusive outcomes explicitly:

```ts
export const ReserveResultSchema = z.discriminatedUnion("kind", [
  z.object({
    kind: z.literal("reserved"),
    reservationId: z.uuid(),
  }),
  z.object({
    kind: z.literal("unavailable"),
    reason: z.enum(["missing", "already-reserved", "outside-window"]),
  }),
]);

export type ReserveResult = z.output<typeof ReserveResultSchema>;
```

Require exhaustive handling:

```ts
function describe(result: ReserveResult): string {
  switch (result.kind) {
    case "reserved":
      return result.reservationId;
    case "unavailable":
      return result.reason;
    default: {
      const unreachable: never = result;
      return unreachable;
    }
  }
}
```

Avoid optional-field bags such as `{ success: boolean; data?: T; error?: E }` when invalid combinations are possible.

## Use codecs for reversible representations

Use a codec when the same contract must decode a transport-friendly value and encode a richer runtime value:

```ts
import * as z from "zod";

export const InstantCodec = z.codec(
  z.iso.datetime(),
  z.date(),
  {
    decode: (value) => new Date(value),
    encode: (value) => value.toISOString(),
  },
);

type InstantWire = z.input<typeof InstantCodec>;
type Instant = z.output<typeof InstantCodec>;
```

Test both directions and the round trip. Prefer a codec over an irreversible transform when callers must serialize the value again.

Confirm codec support in the installed Zod version.

## Compose capability schemas

Build small reusable value schemas, then assemble capability-specific objects:

```ts
const MemberIdSchema = z.uuid();
const DisplayNameSchema = z.string().trim().min(1).max(80);

const RenameMemberInputSchema = z.strictObject({
  memberId: MemberIdSchema,
  displayName: DisplayNameSchema,
});
```

Use `pick`, `omit`, object spread, or `safeExtend` only when the derived capability genuinely shares semantics with the source schema. Similar field names do not prove identical meaning.

Avoid long chains of schema factories that obscure required fields, refinements, or unknown-key behavior.

## Choose unknown-key behavior

Use current Zod 4 object modes intentionally:

- `z.strictObject(...)`: reject unknown keys. Prefer for commands and security-sensitive input.
- `z.object(...)`: strip unknown keys. Prefer for explicit projections when stripping is acceptable.
- `z.looseObject(...)`: preserve unknown keys. Use only for documented extension data.
- `.catchall(schema)`: validate extension keys to a known value contract.

Test the selected behavior. Never rely on memory of a previous Zod major version.

## Use brands only when confusion is costly

Use a brand to prevent structurally identical validated values from being mixed:

```ts
const MemberIdSchema = z.uuid().brand<"MemberId">();
const ProjectIdSchema = z.uuid().brand<"ProjectId">();

type MemberId = z.output<typeof MemberIdSchema>;
type ProjectId = z.output<typeof ProjectIdSchema>;
```

Brands are compile-time only. They do not add runtime data and do not replace authorization checks.

Avoid branding every primitive. Use it for identifiers, validated units, or states where accidental substitution has meaningful consequences.

## Validate outputs

Project outgoing data through a dedicated schema:

```ts
const PublicAccountSchema = z.object({
  id: z.uuid(),
  displayName: z.string(),
});

function toPublicAccount(source: unknown) {
  return PublicAccountSchema.parse(source);
}
```

Prefer explicit object construction when it makes sensitive-field exclusion clearer:

```ts
function toPublicAccount(account: Account) {
  return PublicAccountSchema.parse({
    id: account.id,
    displayName: account.displayName,
  });
}
```

Never serialize an entire persistence or domain object and rely on a consumer to hide fields.

## Derive every layer from one contract

Export each contract from a single module that client, server, and persistence adapters import:

```ts
// contracts/widget.ts
import * as z from "zod";

export const WidgetSchema = z.object({
  id: z.uuid(),
  name: z.string(),
  visibility: z.enum(["private", "shared"]),
});

export type Widget = z.output<typeof WidgetSchema>;
```

The client validates forms with the input schema and parses responses with the output schema. The server parses requests with the same objects. Do not re-declare the shape in any layer.

Do not generate the database schema from the contract, but where the ORM accepts a type parameter for a column or model, plug in the inferred type instead of a handwritten one (syntax varies by ORM):

```ts
visibility: text("visibility").$type<Widget["visibility"]>(),
```

Add a conformance check so the build breaks when an adapter row type drifts from the contract:

```ts
type AssertAssignable<T extends U, U> = T;
type _WidgetRowMatches = AssertAssignable<WidgetRow, Widget>;
```

The check catches drift at compile time. Keep re-parsing external reads: the compiler cannot see drift that happens outside the type system, such as another writer or a manual migration.

## Map validation failures

Keep Zod errors internal and expose a stable error contract:

```ts
type FieldIssue = {
  path: string;
  code: string;
  message: string;
};

function toFieldIssues(error: z.ZodError): FieldIssue[] {
  return error.issues.map((issue) => ({
    path: issue.path.join("."),
    code: issue.code,
    message: issue.message,
  }));
}
```

Adapt messages to the audience. Do not return raw values, secrets, stack traces, storage identifiers, or internal refinement details.

Keep machine-readable codes stable even when human messages change.

## Keep compiler guarantees strong

Use at least:

```json
{
  "compilerOptions": {
    "strict": true,
    "exactOptionalPropertyTypes": true,
    "noUncheckedIndexedAccess": true
  }
}
```

Adopt stricter flags incrementally in an existing project. Do not disable them merely to accommodate a schema mismatch.

Use type-only imports when the runtime schema is unnecessary:

```ts
import type { Member } from "./member-contract.js";
```

Import the value when parsing:

```ts
import { MemberSchema } from "./member-contract.js";
```

Use `satisfies` for declarations that must meet a type without losing literal inference:

```ts
const supportedVersions = {
  current: "v2",
  legacy: "v1",
} satisfies Record<string, string>;
```

## Avoid common failure patterns

- Do not use `any` at a boundary.
- Do not cast after `JSON.parse`, a fetch, a message read, or a database query.
- Do not duplicate a schema with an interface carrying the same fields.
- Do not make every field optional to accommodate multiple operations.
- Do not mutate raw input before validating its structure.
- Do not perform network or persistence lookups inside structural schemas by default; keep contextual checks visible in application logic.
- Do not treat coercion as proof of semantic validity.
- Do not validate only requests while trusting responses and external producers.
- Do not expose a broad entity schema where a narrow capability schema is required.
- Do not generate persistence, protocol, or security guarantees from JSON Schema without checking representational gaps.
