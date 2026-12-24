---
description: TypeScript code patterns and anti-patterns with concrete examples
globs: "**/*.ts,**/*.tsx,**/*.vue,**/*.svelte"
alwaysApply: false
---

# TypeScript Patterns

## Function Signatures

- Declare explicit return types on all exported functions. Where the framework supplies a function type, annotate the constant with it; `satisfies` alone does not declare a return type:
  - React: `export function TaskList({ tasks }: Props): React.JSX.Element`
  - Vue: `export function useTasks(): { tasks: Ref<ReadonlyArray<Task>> }`
  - Angular: `export const authGuard: CanActivateFn = (route) => ...`
  - Svelte: `export const load: PageServerLoad = async ({ params }) => ...`
- Return a `Result` for expected failures instead of throwing:

```typescript
type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };
```

## Type Narrowing (never `as`)

```typescript
// BAD — unchecked cast
const user = data as User;

// GOOD — validated at the boundary
const user = UserSchema.parse(data);

// GOOD — type predicate for domain logic
function isUser(value: unknown): value is User {
  return typeof value === "object" && value !== null && "id" in value;
}
```

## Async Error Handling

```typescript
// BAD — swallowed error
try {
  await fetchData();
} catch (e) {}

// GOOD — logged, rethrown with cause chain
try {
  await fetchData();
} catch (error) {
  logger.error("Data fetch failed", { error });
  throw new AppError("Data fetch failed", { cause: error });
}
```

## Imports (NodeNext)

- With `module: "NodeNext"`, relative imports must use `.js` extensions, even from `.ts` files:

```typescript
import { helper } from "./utils.js"; // not "./utils"
import type { User } from "./types.js"; // type-only imports use `import type`
import config from "./config.json" with { type: "json" };
```

## Boundaries and Environment

- Define each Zod schema once and derive its type; never hand-write a duplicate type:

```typescript
const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  role: z.enum(["admin", "user"]),
});
type User = z.infer<typeof UserSchema>;
```

- Parse `process.env` once at startup into a typed `env` object; never read `process.env` elsewhere:

```typescript
const EnvSchema = z.object({
  DATABASE_URL: z.string().url(),
  PORT: z.coerce.number().default(3000),
  NODE_ENV: z.enum(["development", "production", "test"]),
});
export const env = EnvSchema.parse(process.env);
```

## Naming

- Name every file in kebab-case, including components and their tests: `task-list.ts`, `task-list.test.ts`; React `task-list.tsx`; Vue `task-list.vue`; Angular `task-list.ts`, `task-list.html`, `task-list.spec.ts`; Svelte `task-list.svelte`. Component identifiers stay PascalCase in code (`export function TaskList`). Framework-reserved names are exempt: Next.js `page.tsx` and `_app.tsx`, SvelteKit `+page.svelte`, route segments such as `[id].vue`.
- Name Zod schemas in `PascalCaseSchema`.
- Prefix every boolean you name with `is`, `has` or `should`: variables, component state, props and inputs, parameters, option fields, and flags for a request in progress. Names fixed by the framework or the DOM (`disabled`, `checked`, SvelteKit's `ssr`) are exempt.
  - React: `const [isSubmitting, setIsSubmitting] = useState(false)`; props `{ isDisabled: boolean }`
  - Vue: `const isSubmitting = ref(false)`; `defineProps<{ isDisabled: boolean }>()`
  - Angular: `readonly isSubmitting = signal(false)`; `readonly isDisabled = input(false)`
  - Svelte: `let isSubmitting = $state(false)`; `let { isDisabled }: { isDisabled: boolean } = $props()`
