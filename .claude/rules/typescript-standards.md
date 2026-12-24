---
description: Synechron TypeScript coding standards — core tooling, type safety, and architecture conventions
alwaysApply: true
---

# TypeScript Standards — Synechron

## Tooling (non-negotiable)

- **TypeScript:** v6.0+, ESM-first. Compiler flags are defined in `tooling-config.md`.
- **Linter/Formatter:** Biome v2+. Never generate ESLint or Prettier configs.
- **Package Manager:** pnpm. Put pnpm settings in `pnpm-workspace.yaml`, never `.npmrc` (pnpm 11 reads only auth and registry settings from `.npmrc`):

```yaml
strictPeerDependencies: true
minimumReleaseAge: 4320 # minutes (3 days)
```

- **Dependency Updates:** Renovate (config in `tooling-config.md`).

## Type Safety

- Install `@total-typescript/ts-reset` so `JSON.parse`, `.json()` and `.catch(e)` return `unknown`, not `any`.
- Never use `as` type assertions (except `as const`). Use type predicates or schema validation.
- Use `import ... with { type: "json" }` for JSON imports; `assert` syntax is deprecated.

## Architecture

- Use `type` over `interface` for object shapes and unions.
- Use `readonly` properties and `ReadonlyArray<T>` parameters; return new data instead of mutating inputs.
- Use `undefined` for absent values. Use `null` only where an external API or platform type returns it (e.g. `FormData.get()`).

## Error Handling

- Never leave a `catch` block empty; log and rethrow with `cause` (see `typescript-patterns.md`).
- Throw typed `Error` subclasses:

```typescript
class AppError extends Error {
  constructor(message: string, options?: ErrorOptions) {
    super(message, options);
    this.name = this.constructor.name;
  }
}
```

- Await every Promise or handle it with `.catch()`; no floating promises.
