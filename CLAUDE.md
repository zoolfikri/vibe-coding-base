# Project Agent Instructions

## Project Overview

Monorepo with Next.js (frontend) and Django (backend). Structure:

```
project-root/
├── frontend/    # Turborepo monorepo (pnpm workspaces)
│   ├── apps/
│   │   └── web/         # Main Next.js app
│   └── packages/
│       ├── ui/           # Shared shadcn components
│       ├── tsconfig/     # Shared TypeScript configs
│       └── config/       # Shared Biome + Tailwind configs
├── backend/     # Django app
└── CLAUDE.md
```

## Tech Stack

### Frontend (`frontend/`)
- **Monorepo**: Turborepo + pnpm workspaces
- **Framework**: Next.js (latest), App Router, TypeScript (strict mode)
- **UI**: shadcn/ui + Tailwind CSS + Lucide React
- **Server state**: TanStack Query
- **Tables**: TanStack Table
- **Global state**: Zustand
- **URL state**: nuqs
- **Forms**: React Hook Form + Zod
- **HTTP**: ky
- **Toasts**: Sonner
- **Dates**: date-fns
- **Env vars**: t3-env
- **Tooling**: Biome (linter + formatter, replaces ESLint + Prettier)
- **Testing**: Vitest + Testing Library

### Backend (`backend/`)
- **Framework**: Django + Django REST Framework
- **Auth**: djangorestframework-simplejwt
- **CORS**: django-cors-headers

## Auth Flow

JWT via username/password:

```
POST /api/auth/login { username, password }
← { access_token, refresh_token }
```

- Attach token via ky interceptor: `Authorization: Bearer <access_token>`
- Use refresh token to get new access token when expired
- No third-party auth library on the frontend

## Frontend Conventions

### Folder Structure
```
frontend/
├── apps/
│   └── web/                        # Main Next.js app
│       ├── app/                    # App Router routes
│       │   ├── layout.tsx
│       │   ├── page.tsx
│       │   ├── (auth)/             # Route group
│       │   └── (dashboard)/
│       │       └── [feature]/
│       │           ├── page.tsx
│       │           └── _components/
│       ├── components/
│       │   └── shared/             # App-specific shared components
│       ├── hooks/                  # Grouped by module
│       │   ├── auth.hooks.ts
│       │   └── [module].hooks.ts
│       ├── lib/
│       │   ├── api.ts              # ky instance
│       │   └── utils.ts
│       ├── stores/                 # Zustand stores
│       ├── types/                  # App-specific types
│       ├── constants/
│       ├── env.ts                  # t3-env config
│       └── styles/
├── packages/
│   ├── ui/                         # Shared shadcn components
│   │   ├── src/components/ui/      # shadcn primitives
│   │   └── package.json
│   ├── tsconfig/                   # Shared tsconfig bases
│   │   ├── base.json
│   │   ├── nextjs.json
│   │   └── package.json
│   └── config/                     # Shared Biome + Tailwind configs
│       ├── biome.json
│       ├── tailwind.config.ts
│       └── package.json
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

### Naming Conventions
| Item | Convention | Example |
|---|---|---|
| Folders / routes | `kebab-case` | `user-profile/` |
| Component files | `kebab-case` | `user-card.tsx` |
| Component exports | `PascalCase` | `export function UserCard()` |
| Hooks file | `[module].hooks.ts` | `user.hooks.ts` |
| Hook exports | `use` + Verb + Entity | `useCreateUser` |
| Utilities | `camelCase` | `formatDate.ts` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRIES` |
| Types / interfaces | `PascalCase` | `UserProfile` |
| Zustand stores | `use[Entity]Store` | `useAuthStore` |

### Hooks Pattern
Group all hooks for a module into one file. Never one file per hook.

```ts
// apps/web/hooks/user.hooks.ts
export function useUser(id: string) { ... }       // single fetch
export function useUsers() { ... }                 // list fetch
export function useCreateUser() { ... }            // mutation
export function useUpdateUser() { ... }            // mutation
export function useDeleteUser() { ... }            // mutation
```

### Server vs Client Components
- Default to **Server Components**
- Add `'use client'` only when needed (useState, useEffect, event handlers, browser APIs)
- Push `'use client'` as far down the tree as possible

### API Client
```ts
// lib/api.ts
import ky from 'ky'

export const api = ky.create({
  prefixUrl: process.env.NEXT_PUBLIC_API_URL,
  hooks: {
    beforeRequest: [(req) => {
      const token = getAccessToken()
      if (token) req.headers.set('Authorization', `Bearer ${token}`)
    }]
  }
})
```

### Forms
Always use React Hook Form + Zod together:
```ts
const schema = z.object({ email: z.string().email() })
const form = useForm({ resolver: zodResolver(schema) })
```

### Environment Variables
- Server-only: `DB_URL`, `SECRET_KEY`
- Client-exposed: must use `NEXT_PUBLIC_` prefix
- Always validate with t3-env in `env.ts`

## Backend Conventions

### Structure
```
backend/
├── config/
│   ├── settings/
│   │   ├── base.py
│   │   ├── local.py
│   │   └── production.py
│   ├── urls.py
│   └── wsgi.py
├── apps/
│   └── [feature]/
│       ├── models.py
│       ├── serializers.py
│       ├── views.py
│       ├── urls.py
│       └── services.py     # business logic goes here, not in views
└── manage.py
```

- Keep views thin — move business logic to `services.py`
- Use serializers for input validation (Zod equivalent on backend)
- Use `apps/` subfolder for all Django apps

## API Contract

`openapi.yaml` at the project root is the single source of truth for all API endpoints.

**Rule: update `openapi.yaml` before implementing any new or changed endpoint.**

### Form Error Contract
- Backend returns `422` for form validation errors, always as `{ field: string[] }`
- Non-field errors go under `non_field_errors` key
- Frontend uses `lib/set-form-errors.ts` to map these to RHF `setError`
- See `docs/api-contract.md` for the full contract and HTTP status code table

- Frontend generates TypeScript types from it: `pnpm generate:types` → `apps/web/types/api.ts`
- Backend validates conformance: `python manage.py spectacular --validate`
- If spec and code conflict, the spec wins

Import generated types as:
```ts
import type { components } from '@/types/api'
type User = components['schemas']['User']
```

## General Rules

- No comments unless the WHY is non-obvious
- No `any` in TypeScript — use `unknown` + type narrowing
- Biome handles formatting — do not manually format, do not use Prettier
- Do not add features beyond what is asked
- Do not add error handling for scenarios that cannot happen
- Prefer editing existing files over creating new ones

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
