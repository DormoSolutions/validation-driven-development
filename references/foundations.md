# Foundations and maintenance sources

Use this file to verify the skill against current primary documentation. Do not treat examples as timeless; inspect the repository's installed versions before editing code.

## Primary documentation

### Zod

- [Basic usage](https://zod.dev/basics): parsing, `safeParse`, `z.infer`, `z.input`, and `z.output`
- [Schema API](https://zod.dev/api): objects, strict/loose behavior, composition, discriminated unions, brands, and readonly schemas
- [Codecs](https://zod.dev/codecs): bidirectional boundary representations
- [Error customization](https://zod.dev/error-customization) and [error formatting](https://zod.dev/error-formatting)
- [Metadata and registries](https://zod.dev/metadata): contract descriptions and schema-associated metadata
- [JSON Schema](https://zod.dev/json-schema): generation and its unrepresentable constructs
- [Zod 4 release notes](https://zod.dev/v4)

### TypeScript

- [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html): discriminated unions, `never`, and exhaustive handling
- [Everyday types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html): unions, aliases, interfaces, and assertions
- [Modules](https://www.typescriptlang.org/docs/handbook/2/modules.html): type-only imports and exports
- [`satisfies`](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html): constraint checking without widening
- [TSConfig reference](https://www.typescriptlang.org/tsconfig/): `strict`, `exactOptionalPropertyTypes`, and `noUncheckedIndexedAccess`

### Security

- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html): early validation, syntactic and semantic checks, allowlists, and server-side enforcement
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html): least privilege, deny by default, and permission checks on every request
- [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/): object-level and property-level authorization, resource consumption, inventory, and unsafe producer trust
- [OWASP excessive data exposure testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/12-API_Testing/03-Testing_for_Excessive_Data_Exposure): narrow output projections

## Related skill influences

These skills informed the workflow without defining it:

- [pedronauck/skills — Zod](https://github.com/pedronauck/skills/tree/main/skills/curated/zod): validate early, infer types, separate input/output types, compose schemas, and choose unknown-key behavior
- [bobmatnyc/claude-mpm-skills — TypeScript core](https://github.com/bobmatnyc/claude-mpm-skills/tree/main/toolchains/typescript/typescript-core): strict TypeScript, `unknown`, `satisfies`, and exhaustiveness
- [secondsky/claude-skills — API contract testing](https://github.com/secondsky/claude-skills/tree/main/plugins/api-contract-testing/skills/api-contract-testing): explicit compatibility and consumer/provider verification
- [Matt Pocock's domain-modeling skill](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling): precise vocabulary, concrete scenarios, and contradiction discovery
- [Matt Pocock's codebase-design skill](https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design): small interfaces, explicit seams, and replaceable adapters

## Distinguishing decisions

Preserve these choices when updating the skill:

- Remain framework-, protocol-, database-, and ORM-neutral.
- Make Zod the executable TypeScript contract tool, not a universal storage or security specification.
- Require requirements, domain language, boundary inventory, and security decisions before schema implementation.
- Treat outgoing data and external producer data as validation boundaries.
- Separate structural, semantic, authorization, transactional, and persistence enforcement.
- Prefer capability contracts over one shared entity representation.
- Permit code generation only as an aid whose gaps are explicitly verified.
- Require client, server, and ORM adapter types to derive from one imported contract module, never a copy.
- Motivate schema-first work through type erasure: inferred types are free once validation exists, and the schema keeps enforcing at runtime.
