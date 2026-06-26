# API Contract

## Overview

We use an **API-first** approach. The `openapi.yaml` at the project root is the single source of truth for all API endpoints. Both sides build against it:

- **Backend** implements the spec and uses `drf-spectacular` to validate conformance
- **Frontend** generates TypeScript types from the spec using `openapi-typescript`

If there is ever a conflict between the spec and the code, **the spec wins**.

---

## Workflow

### Adding a New Endpoint

1. **Design** — Add the endpoint to `openapi.yaml` first (paths + schemas)
2. **Generate types** — Run `pnpm generate:types` in `frontend/`
3. **Build frontend** — Use the generated types in hooks and components
4. **Build backend** — Implement the endpoint in Django to match the spec
5. **Validate** — Run `python manage.py spectacular --validate` to confirm the backend matches

### Changing an Existing Endpoint

1. Update `openapi.yaml`
2. Run `pnpm generate:types` — TypeScript compiler will surface any frontend breakage
3. Fix frontend code where types changed
4. Update the Django implementation

### Never

- Never change a Django serializer without updating `openapi.yaml` first
- Never add a field to an API response without documenting it in the spec
- Never let the frontend call an undocumented endpoint

---

## Generating Frontend Types

```bash
# From frontend/
pnpm generate:types
```

This runs `openapi-typescript` against `../../openapi.yaml` and outputs to `apps/web/types/api.ts`.

Import types like:

```ts
import type { components } from '@/types/api'

type TokenPair = components['schemas']['TokenPair']
type LoginRequest = components['schemas']['LoginRequest']
```

---

## Validating Backend Conformance

```bash
# From backend/
python manage.py spectacular --validate
```

This checks that the live Django API matches `openapi.yaml`. Run it in CI.

To view the interactive Swagger UI locally:

```
http://localhost:8000/api/docs/
```

---

## Form Error Contract

### Error Shape

When a form submission fails validation, the backend always returns `422` with this shape:

```json
{
  "username": ["This field is required."],
  "email": ["Enter a valid email address.", "This field may not be blank."],
  "non_field_errors": ["Unable to log in with provided credentials."]
}
```

Rules Django must follow:
- Each key maps to an array of strings (never a plain string)
- Field keys match the serializer field names exactly
- Non-field errors (wrong password, duplicate record, business logic failures) go under `non_field_errors`
- Never return a generic `{ "detail": "..." }` for form validation failures — that shape is for auth errors only

### Mapping to React Hook Form

The utility `lib/set-form-errors.ts` maps DRF errors to RHF's `setError`:

```ts
// apps/web/lib/set-form-errors.ts
import type { FieldValues, Path, UseFormSetError } from 'react-hook-form'

type DRFValidationError = Record<string, string[]>

export function setFormErrors<T extends FieldValues>(
  errors: DRFValidationError,
  setError: UseFormSetError<T>,
) {
  Object.entries(errors).forEach(([field, messages]) => {
    const message = messages[0]
    if (field === 'non_field_errors') {
      setError('root', { message })
    } else {
      setError(field as Path<T>, { message })
    }
  })
}
```

### Usage in a mutation hook

```ts
// hooks/user.hooks.ts
import { HTTPError } from 'ky'
import { setFormErrors } from '@/lib/set-form-errors'

export function useCreateUser() {
  return useMutation({
    mutationFn: (data: CreateUserInput) =>
      api.post('users/', { json: data }).json<User>(),
    onError: async (error, _, __, { form }) => {
      if (error instanceof HTTPError && error.response.status === 422) {
        const errors = await error.response.json<DRFValidationError>()
        setFormErrors(errors, form.setError)
      }
    },
  })
}
```

Or more commonly, inline in the component:

```ts
const mutation = useCreateUser()

async function onSubmit(data: FormValues) {
  try {
    await mutation.mutateAsync(data)
  } catch (error) {
    if (error instanceof HTTPError && error.response.status === 422) {
      const errors = await error.response.json<DRFValidationError>()
      setFormErrors(errors, form.setError)
    }
  }
}
```

### Displaying errors in the form

```tsx
<FormField
  control={form.control}
  name="email"
  render={({ field }) => (
    <FormItem>
      <FormLabel>Email</FormLabel>
      <FormControl>
        <Input {...field} />
      </FormControl>
      <FormMessage />  {/* ← automatically shows setError message */}
    </FormItem>
  )}
/>

{/* Non-field errors */}
{form.formState.errors.root && (
  <p className="text-sm text-destructive">
    {form.formState.errors.root.message}
  </p>
)}
```

### Nested field errors

DRF can return nested errors for nested serializers:

```json
{
  "address": {
    "street": ["This field is required."]
  }
}
```

RHF supports dot notation for nested fields. Extend `setFormErrors` to flatten them if needed:

```ts
// For nested errors, use dot notation:
setError('address.street', { message: 'This field is required.' })
```

### HTTP Status Codes for errors

| Status | Shape | When |
|---|---|---|
| `401` | `{ detail: string }` | Not authenticated |
| `403` | `{ detail: string }` | Not authorized |
| `404` | `{ detail: string }` | Resource not found |
| `422` | `{ field: string[] }` | Form validation failed |
| `500` | `{ detail: string }` | Server error |

---

## Standard Query Parameters

All list endpoints must use these exact parameter names. The frontend uses `nuqs` to sync them with the URL — the names must match Django exactly.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `page` | integer | `1` | Page number (1-based) |
| `page_size` | integer | `10` | Items per page (max 100) |
| `search` | string | — | Full-text search across searchable fields |
| `ordering` | string | — | Field name to sort by. Prefix `-` for descending (e.g. `-created_at`) |
| filters | varies | — | Entity-specific filters defined per endpoint (e.g. `is_active`, `status`) |

### Backend setup (DRF)

```python
# config/settings/base.py
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'config.pagination.StandardPagination',
    'DEFAULT_FILTER_BACKENDS': [
        'django_filters.rest_framework.DjangoFilterBackend',
        'rest_framework.filters.SearchFilter',
        'rest_framework.filters.OrderingFilter',
    ],
}
```

```python
# config/pagination.py
from rest_framework.pagination import PageNumberPagination

class StandardPagination(PageNumberPagination):
    page_size = 10
    page_size_query_param = 'page_size'
    max_page_size = 100

    def get_paginated_response_schema(self, schema):
        return {
            'count': self.page.paginator.count,
            'page': self.page.number,
            'page_size': self.get_page_size(self.request),
            'total_pages': self.page.paginator.num_pages,
            'next': self.get_next_link(),
            'previous': self.get_previous_link(),
            'results': schema,
        }
```

### Frontend setup (nuqs)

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

Usage in a table component:

```ts
const [params, setParams] = useListParams()
const { data } = useUsers(params)

// Change page
setParams({ page: 2 })

// Search
setParams({ search: 'john', page: 1 })

// Sort by name descending
setParams({ ordering: '-name', page: 1 })
```

### Passing params to ky

```ts
// hooks/user.hooks.ts
export function useUsers(params: ListParams) {
  return useQuery({
    queryKey: ['users', params],
    queryFn: () =>
      api.get('users/', { searchParams: params }).json<PaginatedUsers>(),
  })
}
```

### Ordering values

Each endpoint documents which fields are orderable. Convention:
- `created_at` / `-created_at`
- `updated_at` / `-updated_at`
- Entity-specific fields listed per endpoint in the spec

### Entity-specific filters

Filters beyond `search` and `ordering` are defined per endpoint in the spec:

```yaml
- name: is_active
  in: query
  schema:
    type: boolean
- name: status
  in: query
  schema:
    type: string
    enum: [pending, active, archived]
```

On the frontend, extend `listParamsParsers` per feature:

```ts
import { parseAsBoolean, parseAsStringEnum } from 'nuqs'

const userParamsParsers = {
  ...listParamsParsers,
  is_active: parseAsBoolean,
  status: parseAsStringEnum(['pending', 'active', 'archived']),
}
```

---

## Spec Conventions

### Tags
Group related endpoints under a tag. Each tag maps to one Django app.

```yaml
tags: [Auth]     # apps/auth/
tags: [Users]    # apps/users/
tags: [Orders]   # apps/orders/
```

### Naming
- Path params: `camelCase` in spec → Django handles the routing
- Schema names: `PascalCase` (e.g. `UserProfile`, `CreateUserRequest`)
- Request schemas: `[Entity]Request` or `Create[Entity]Request`, `Update[Entity]Request`
- Response schemas: just `[Entity]` (e.g. `User`, `Order`)

### Reusable Schemas
Put shared primitives in `components/schemas/`:
- `UUID` — for all `id` fields
- `Timestamp` — for `created_at` / `updated_at`
- `PaginatedResponse` — base for all paginated list responses
- `ErrorResponse` — standard error shape
- `ValidationErrorResponse` — DRF field-level errors

### Pagination
All list endpoints that may return more than one page must use `PaginatedResponse`:

```yaml
responses:
  '200':
    content:
      application/json:
        schema:
          allOf:
            - $ref: '#/components/schemas/PaginatedResponse'
            - type: object
              properties:
                results:
                  type: array
                  items:
                    $ref: '#/components/schemas/User'
```

### Auth
- Endpoints that require authentication: no `security` override (inherits global `BearerAuth`)
- Public endpoints: set `security: []` explicitly

---

## File Location

```
project-root/
└── openapi.yaml    ← edit this when APIs change
```

Generated files (do not edit manually):
```
frontend/apps/web/types/api.ts    ← auto-generated from openapi.yaml
```
