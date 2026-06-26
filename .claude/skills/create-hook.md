# Skill: Create Hook

Add a new hook or hooks file following the project's module-grouped convention.

## Instructions

When the user invokes `/create-hook`, ask for:
1. **Module name** (e.g. `user`, `product`, `auth`) — determines the file name
2. **Operations needed** (fetch single, fetch list, create, update, delete, infinite scroll, paginated)
3. **Endpoint path** on the Django backend (e.g. `/api/users/`)

If `apps/web/hooks/[module].hooks.ts` already exists, add the new hooks to that file instead of creating a new one.

## Template: Full CRUD hooks

```ts
// apps/web/hooks/user.hooks.ts
import { useInfiniteQuery, useMutation, useQuery, useQueryClient } from '@tanstack/react-query'
import { api } from '@/lib/api'
import type { User, CreateUserInput, UpdateUserInput } from '@/types/user'

// --- Queries ---

export function useUser(id: string) {
  return useQuery({
    queryKey: ['users', id],
    queryFn: () => api.get(`users/${id}/`).json<User>(),
  })
}

export function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: () => api.get('users/').json<User[]>(),
  })
}

export function usePaginatedUsers(page: number) {
  return useQuery({
    queryKey: ['users', 'paginated', page],
    queryFn: () => api.get(`users/?page=${page}`).json<{ results: User[]; count: number }>(),
  })
}

export function useInfiniteUsers() {
  return useInfiniteQuery({
    queryKey: ['users', 'infinite'],
    queryFn: ({ pageParam = 1 }) => api.get(`users/?page=${pageParam}`).json<{ results: User[]; next: string | null }>(),
    initialPageParam: 1,
    getNextPageParam: (lastPage, _, lastPageParam) => lastPage.next ? lastPageParam + 1 : undefined,
  })
}

// --- Mutations ---

export function useCreateUser() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: (data: CreateUserInput) => api.post('users/', { json: data }).json<User>(),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['users'] }),
  })
}

export function useUpdateUser() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: ({ id, ...data }: UpdateUserInput) => api.patch(`users/${id}/`, { json: data }).json<User>(),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['users'] }),
  })
}

export function useDeleteUser() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: (id: string) => api.delete(`users/${id}/`),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['users'] }),
  })
}
```

## Naming Rules

| Operation | Hook name |
|---|---|
| Single fetch | `use[Entity]` |
| List fetch | `use[Entity]s` |
| Paginated fetch | `usePaginated[Entity]s` |
| Infinite scroll | `useInfinite[Entity]s` |
| Create | `useCreate[Entity]` |
| Update | `useUpdate[Entity]` |
| Delete | `useDelete[Entity]` |
| Upload | `useUpload[Entity][Field]` |

## Rules

- All hooks for one module go in one file: `hooks/[module].hooks.ts`
- Never create one file per hook
- Only scaffold the hooks the user actually needs — no unused CRUD stubs
- Use `api` from `@/lib/api` (the ky instance) for all HTTP calls
- Always invalidate the relevant queryKey on mutation success
