# Skill: Create Feature

Scaffold a complete feature — page, private components, and hooks — in one go.

## Instructions

When the user invokes `/create-feature`, ask for:
1. **Feature name** (e.g. `users`, `products`, `orders`)
2. **Route path** (e.g. `dashboard/users`)
3. **Route group** (e.g. `(dashboard)`)
4. **What it shows** (list, detail, form, or combination)
5. **Backend endpoint** (e.g. `/api/users/`)

## Output Structure

For a list feature (e.g. "users list"):

```
apps/web/
├── app/
│   └── (dashboard)/
│       └── users/
│           ├── page.tsx              # Server Component, fetches initial data
│           ├── loading.tsx           # Suspense skeleton
│           ├── error.tsx             # Error boundary
│           └── _components/
│               ├── users-table.tsx   # Client Component — TanStack Table
│               ├── users-columns.tsx # Column definitions
│               └── users-toolbar.tsx # Filters, search, actions
├── hooks/
│   └── user.hooks.ts                 # useUsers, useDeleteUser, etc.
└── types/
    └── user.ts                       # User interface + Zod schema
```

## Template: page.tsx (list)

```tsx
// app/(dashboard)/users/page.tsx
import { UsersTable } from './_components/users-table'

export default function UsersPage() {
  return (
    <div className="p-6">
      <div className="mb-6 flex items-center justify-between">
        <h1 className="text-2xl font-semibold">Users</h1>
      </div>
      <UsersTable />
    </div>
  )
}
```

## Template: users-table.tsx (Client Component with TanStack Query + Table)

```tsx
// app/(dashboard)/users/_components/users-table.tsx
'use client'

import { useUsers } from '@/hooks/user.hooks'
import { usersColumns } from './users-columns'
import {
  useReactTable,
  getCoreRowModel,
  flexRender,
} from '@tanstack/react-table'
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table'

export function UsersTable() {
  const { data: users = [], isLoading } = useUsers()

  const table = useReactTable({
    data: users,
    columns: usersColumns,
    getCoreRowModel: getCoreRowModel(),
  })

  if (isLoading) return <div>Loading...</div>

  return (
    <Table>
      <TableHeader>
        {table.getHeaderGroups().map((headerGroup) => (
          <TableRow key={headerGroup.id}>
            {headerGroup.headers.map((header) => (
              <TableHead key={header.id}>
                {flexRender(header.column.columnDef.header, header.getContext())}
              </TableHead>
            ))}
          </TableRow>
        ))}
      </TableHeader>
      <TableBody>
        {table.getRowModel().rows.map((row) => (
          <TableRow key={row.id}>
            {row.getVisibleCells().map((cell) => (
              <TableCell key={cell.id}>
                {flexRender(cell.column.columnDef.cell, cell.getContext())}
              </TableCell>
            ))}
          </TableRow>
        ))}
      </TableBody>
    </Table>
  )
}
```

## Template: loading.tsx

```tsx
// app/(dashboard)/users/loading.tsx
import { Skeleton } from '@/components/ui/skeleton'

export default function UsersLoading() {
  return (
    <div className="p-6 space-y-4">
      <Skeleton className="h-8 w-48" />
      <Skeleton className="h-64 w-full" />
    </div>
  )
}
```

## Template: error.tsx

```tsx
// app/(dashboard)/users/error.tsx
'use client'

interface ErrorProps {
  error: Error
  reset: () => void
}

export default function UsersError({ error, reset }: ErrorProps) {
  return (
    <div className="p-6">
      <p className="text-destructive">{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```

## Template: types/user.ts

```ts
// types/user.ts
import { z } from 'zod'

export const userSchema = z.object({
  id: z.string(),
  name: z.string(),
  email: z.string().email(),
})

export type User = z.infer<typeof userSchema>

export const createUserSchema = userSchema.omit({ id: true })
export type CreateUserInput = z.infer<typeof createUserSchema>
```

## Rules

- page.tsx is always a Server Component
- Interactive parts (table, forms) go in `_components/` as Client Components
- Always create `loading.tsx` and `error.tsx` for pages with data fetching
- Always create a `types/[feature].ts` with Zod schema + inferred type
- Use nuqs for table filter state so filters persist in the URL
