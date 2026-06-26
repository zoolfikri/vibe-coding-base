# Skill: Create Component

Create a new reusable React component following project conventions.

## Instructions

When the user invokes `/create-component`, ask for:
1. **Component name** (PascalCase, e.g. `UserCard`)
2. **Location**:
   - `packages/ui/src/components/ui/` — shared shadcn primitives (used across all apps)
   - `apps/web/components/shared/` — shared app-level components
   - `apps/web/app/[route]/_components/` — route-private components
3. **Type**: Server Component (default) or Client Component

Then create the file at the correct path with `kebab-case` filename.

## Template: Server Component

```tsx
// components/shared/user-card.tsx

import type { User } from '@/types/user'

interface UserCardProps {
  user: User
}

export function UserCard({ user }: UserCardProps) {
  return (
    <div>
      {/* component content */}
    </div>
  )
}
```

## Template: Client Component

```tsx
// components/shared/user-card.tsx
'use client'

import type { User } from '@/types/user'

interface UserCardProps {
  user: User
}

export function UserCard({ user }: UserCardProps) {
  return (
    <div>
      {/* component content */}
    </div>
  )
}
```

## Rules

- File name: `kebab-case.tsx`
- Export name: `PascalCase`
- Default to Server Component — only add `'use client'` if the user confirms interactivity is needed
- Props interface named `[ComponentName]Props`
- No default exports — always named exports
- Use shadcn/ui primitives from `@/components/ui/` where applicable
- Use Lucide React for icons: `import { IconName } from 'lucide-react'`
- Use Tailwind for all styling — no inline styles, no CSS modules
