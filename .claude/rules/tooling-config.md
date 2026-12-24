---
description: Configuration standards for biome.json, tsconfig.json, and Renovate
globs: "biome.json,biome.jsonc,tsconfig*.json,renovate.json"
alwaysApply: false
---

# Tooling Configuration Standards

## biome.json

- Reference the v2 schema (`https://biomejs.dev/schemas/2.x.x/schema.json`) and set `"root": true`.
- Exclude build output with negated `files.includes` (the v1 `files.ignore` key no longer exists):

```json
{
  "files": {
    "includes": ["**", "!!**/dist", "!!**/build", "!!**/coverage", "!!**/.next"]
  }
}
```

- Use `assist.actions.source.organizeImports`; the v1 top-level `organizeImports` key was removed.
- Enable linter domains: `"project": "recommended"`, `"test": "recommended"`, `"types": "all"` (enables `noFloatingPromises`, `noMisusedPromises`).
- Set these rules to `error` on top of `recommended`: `noUnusedVariables`, `noUnusedImports`, `noExplicitAny`, `noArrayIndexKey`, `noNonNullAssertion`, `useConst`, `noAccumulatingSpread`.

## tsconfig.json (TypeScript 6.0+)

- Set `strict`, `module` and `target` explicitly even though TS 6.0 defaults them (`true`, `esnext`, `es2025`).
- Set `types` explicitly (TS 6.0 defaults to `[]`): `["node"]` for Node.js plus test-runner types as needed. Never use `["*"]`.
- Enable: `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, `erasableSyntaxOnly`, `noImplicitOverride`, `noImplicitReturns`, `noFallthroughCasesInSwitch`, `forceConsistentCasingInFileNames`.
- Use `"lib": ["DOM"]`; `DOM.Iterable` is merged into `DOM` in 6.0.
- Type-check tests through the root tsconfig; exclude `**/*.test.ts` and `**/*.spec.ts` only in a `tsconfig.build.json` that extends it.

## renovate.json

- Extend `config:recommended`.
- Set `"minimumReleaseAge": "3 days"`.
- Group non-major updates; auto-merge minor/patch for `devDependencies`.
- Pin Biome and TypeScript to exact versions.
