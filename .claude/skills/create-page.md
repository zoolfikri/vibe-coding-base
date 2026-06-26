# Skill: Create Page

Scaffold a new Next.js App Router page with proper structure.

## Instructions

When the user invokes `/create-page`, ask for:
1. **Route path** (e.g. `dashboard/users` → `app/(dashboard)/users/page.tsx`)
2. **Route group** if applicable (e.g. `(dashboard)`, `(auth)`)
3. **Data fetching needed?** (yes → async Server Component with fetch/query)
4. **Has sub-components?** (yes → create `_components/` folder alongside)

## Template: Basic Page

```tsx
// app/(dashboard)/users/page.tsx

export default function UsersPage() {
  return (
    <div>
      <h1>Users</h1>
    </div>
  )
}
```

## Template: Page with Data Fetching

```tsx
// app/(dashboard)/users/page.tsx

import { getUserList } from '@/lib/api/users'

export default async function UsersPage() {
  const users = await getUserList()

  return (
    <div>
      <h1>Users</h1>
    </div>
  )
}
```

## Template: Page with generateMetadata

```tsx
// app/(dashboard)/users/[id]/page.tsx

import type { Metadata } from 'next'

interface PageProps {
  params: Promise<{ id: string }>
}

export async function generateMetadata({ params }: PageProps): Promise<Metadata> {
  const { id } = await params
  return { title: `User ${id}` }
}

export default async function UserDetailPage({ params }: PageProps) {
  const { id } = await params

  return (
    <div>
      <h1>User {id}</h1>
    </div>
  )
}
```

## Rules

- Always async Server Component when data fetching is needed
- In Next.js 15, `params` is a Promise — always `await params`
- Route-specific components go in `_components/` next to `page.tsx`, not in global `components/`
- No `'use client'` on the page itself — push interactivity into leaf `_components/`
- Add `loading.tsx` and `error.tsx` if the page has async data fetching
- Use route groups `(group)/` to share layouts without affecting the URL
