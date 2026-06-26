# Frontend Stack

| Category | Package | Version |
|---|---|---|
| Monorepo | Turborepo + pnpm workspaces | latest |
| Framework | Next.js (App Router) | latest |
| Language | TypeScript | latest (strict) |
| UI components | shadcn/ui | latest |
| Styling | Tailwind CSS | 4.x |
| Icons | Lucide React | latest |
| Server state | TanStack Query | 5.x |
| Tables | TanStack Table | 8.x |
| Global state | Zustand | 5.x |
| URL state | nuqs | 2.x |
| Forms | React Hook Form | 7.x |
| Validation | Zod | 3.x |
| HTTP client | ky | latest |
| Toasts | Sonner | latest |
| Dates | date-fns | 4.x |
| Env validation | t3-env | latest |
| Linter/Formatter | Biome | 1.x |
| Testing | Vitest + Testing Library | latest |
| API types | openapi-typescript | latest |

## Key Decisions

**Turborepo + pnpm workspaces**: caches build/lint/test outputs across packages so only changed packages re-run. Shared configs (`@repo/ui`, `@repo/config`, `@repo/tsconfig`) live once in `packages/` and are extended by each app.

**ky over axios**: native fetch-based, smaller bundle, first-class TypeScript. Works seamlessly with Next.js fetch extensions.

**Biome over ESLint + Prettier**: single tool, much faster, zero config conflicts between linter and formatter.

**nuqs for URL state**: table filters and pagination state live in the URL — survives page refresh, shareable links.

**Zustand over Redux/Context**: minimal boilerplate, no provider wrapping, TypeScript-first.

**t3-env**: validates all environment variables at build time using Zod — prevents runtime crashes from missing env vars.

**openapi-typescript**: generates TypeScript types from `openapi.yaml`. Run `pnpm generate:types` to regenerate after the spec changes. Types live in `apps/web/types/api.ts` — never edit this file manually.
