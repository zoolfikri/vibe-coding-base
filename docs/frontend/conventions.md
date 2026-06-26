# Frontend Conventions

## Naming

| Item | Convention | Example |
|---|---|---|
| Folders / routes | `kebab-case` | `user-profile/` |
| Component files | `kebab-case` | `user-card.tsx` |
| Component exports | `PascalCase` | `export function UserCard()` |
| Hooks file | `[module].hooks.ts` | `user.hooks.ts` |
| Hook exports | `use` + Verb + Entity | `useCreateUser`, `useInfiniteUsers` |
| Zustand store | `use[Entity]Store` | `useAuthStore` |
| Utilities | `camelCase` | `formatDate.ts` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRIES` |
| Types / interfaces | `PascalCase` | `UserProfile` |

## TypeScript

- Strict mode always on
- No `any` — use `unknown` + type narrowing
- Prefer `interface` for extendable objects, `type` for unions/intersections
- Always infer types from Zod schemas: `type User = z.infer<typeof userSchema>`
- Named exports only — no default exports for components

## Components

- Default to Server Components
- Add `'use client'` only when you need: `useState`, `useEffect`, event handlers, browser APIs
- Push `'use client'` as far down the tree as possible (leaf components)
- Props interface: `[ComponentName]Props`
- No inline styles — Tailwind only
- Use shadcn/ui primitives from `@repo/ui`
- Use Lucide React for all icons

## Forms

Always pair React Hook Form with Zod:

```ts
const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
})
type FormValues = z.infer<typeof schema>

const form = useForm<FormValues>({ resolver: zodResolver(schema) })
```

## Form Error Handling

Use `lib/set-form-errors.ts` to map DRF validation errors to RHF field errors:

```ts
import { HTTPError } from 'ky'
import { setFormErrors } from '@/lib/set-form-errors'

async function onSubmit(data: FormValues) {
  try {
    await mutation.mutateAsync(data)
  } catch (error) {
    if (error instanceof HTTPError && error.response.status === 422) {
      const errors = await error.response.json()
      setFormErrors(errors, form.setError)
    }
  }
}
```

- Field errors → automatically shown via `<FormMessage />` in shadcn form
- `non_field_errors` → mapped to `form.formState.errors.root`, display manually above the submit button
- Always check `error.response.status === 422` before calling `setFormErrors` — other status codes use a different error shape

## Data Fetching

- Server Components: `async/await` directly — no `useEffect`
- Client Components: TanStack Query hooks from `hooks/[module].hooks.ts`
- Mutations: `useMutation` + invalidate on success
- Never fetch in Client Components with raw `useEffect`

## State Management

| Type | Tool |
|---|---|
| Server / async data | TanStack Query |
| URL / filter state | nuqs |
| Global client state | Zustand |
| Local UI state | `useState` |
| Form state | React Hook Form |

## API Calls

All HTTP goes through the `api` ky instance in `lib/api.ts`:

```ts
// GET
api.get('users/').json<User[]>()

// POST
api.post('users/', { json: data }).json<User>()

// PATCH
api.patch(`users/${id}/`, { json: data }).json<User>()

// DELETE
api.delete(`users/${id}/`)
```

## Auth Flow

```
1. POST /api/auth/login { username, password }
   ← { access_token, refresh_token }

2. Store tokens in Zustand (+ persist to cookie or localStorage)

3. ky interceptor attaches: Authorization: Bearer <access_token>

4. On 401: refresh via POST /api/auth/refresh { refresh_token }
   ← { access_token }
```

## List Params (Pagination, Search, Filter, Ordering)

Use `nuqs` to keep list state in the URL. Param names must match Django exactly.

```ts
// apps/web/hooks/use-list-params.ts
import { parseAsInteger, parseAsString, useQueryStates } from 'nuqs'

export const listParamsParsers = {
  page:      parseAsInteger.withDefault(1),
  page_size: parseAsInteger.withDefault(10),
  search:    parseAsString.withDefault(''),
  ordering:  parseAsString.withDefault(''),
}

export function useListParams() {
  return useQueryStates(listParamsParsers)
}
```

For entity-specific filters, extend `listParamsParsers` per feature:

```ts
import { parseAsBoolean, parseAsStringEnum } from 'nuqs'

const userParamsParsers = {
  ...listParamsParsers,
  is_active: parseAsBoolean,
  status: parseAsStringEnum(['pending', 'active', 'archived']),
}
```

Pass params directly to ky via `searchParams`:

```ts
export function useUsers(params: ListParams) {
  return useQuery({
    queryKey: ['users', params],
    queryFn: () =>
      api.get('users/', { searchParams: params }).json<PaginatedUsers>(),
  })
}
```

Rules:
- Always reset `page` to `1` when search, filter, or ordering changes
- Never hardcode pagination params — always read from `useListParams()`
- Ordering value format: `field_name` (asc) or `-field_name` (desc)

## Environment Variables

- Server-only: no prefix (e.g. `SECRET_KEY`)
- Client-exposed: must use `NEXT_PUBLIC_` prefix
- Always validate with t3-env in `env.ts` — never use `process.env` directly
