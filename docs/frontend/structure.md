# Frontend Structure

Turborepo monorepo under `frontend/`.

```
frontend/
├── apps/
│   └── web/                            # Main Next.js app
│       ├── app/                        # App Router
│       │   ├── layout.tsx
│       │   ├── page.tsx
│       │   ├── loading.tsx
│       │   ├── error.tsx
│       │   ├── not-found.tsx
│       │   ├── (auth)/                 # Route group — login, register
│       │   │   ├── login/
│       │   │   │   ├── page.tsx
│       │   │   │   └── _components/
│       │   │   └── layout.tsx
│       │   ├── (dashboard)/            # Route group — protected area
│       │   │   ├── layout.tsx
│       │   │   └── [feature]/
│       │   │       ├── page.tsx
│       │   │       ├── loading.tsx
│       │   │       ├── error.tsx
│       │   │       └── _components/
│       │   └── api/                    # Next.js API routes (minimal — prefer Django)
│       ├── components/
│       │   └── shared/                 # App-specific shared components
│       ├── hooks/                      # One file per module
│       │   ├── auth.hooks.ts
│       │   └── [feature].hooks.ts
│       ├── stores/                     # Zustand stores
│       │   └── auth.store.ts
│       ├── lib/
│       │   ├── api.ts                  # ky instance with interceptor
│       │   └── utils.ts                # cn() and helpers
│       ├── types/                      # App-specific TypeScript types
│       │   └── [feature].ts
│       ├── constants/
│       │   └── index.ts
│       ├── env.ts                      # t3-env configuration
│       ├── styles/
│       │   └── globals.css
│       ├── public/
│       ├── next.config.ts
│       ├── tsconfig.json               # extends @repo/tsconfig/nextjs
│       ├── package.json
│       └── .env.local
├── packages/
│   ├── ui/                             # Shared shadcn components
│   │   ├── src/
│   │   │   └── components/ui/          # shadcn primitives (button, input, etc.)
│   │   ├── package.json                # name: @repo/ui
│   │   └── tsconfig.json
│   ├── tsconfig/                       # Shared TypeScript config bases
│   │   ├── base.json
│   │   ├── nextjs.json
│   │   ├── react-library.json
│   │   └── package.json                # name: @repo/tsconfig
│   └── config/                         # Shared tooling configs
│       ├── biome.json                  # Base Biome config
│       ├── tailwind.config.ts          # Base Tailwind config
│       └── package.json                # name: @repo/config
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

## Key Rules

- Route-specific components live in `_components/` next to `page.tsx` — not in global `components/`
- `packages/ui/src/components/ui/` is owned by shadcn — do not manually edit these files
- All hooks for a module go in one file: `apps/web/hooks/[module].hooks.ts`
- Types are co-located with their Zod schema in `apps/web/types/[feature].ts`
- Shared shadcn components are imported as `@repo/ui`
- Shared configs live in `packages/` — never duplicate them per app
- Run all tasks via Turborepo: `pnpm turbo dev`, `pnpm turbo build`, `pnpm turbo lint`
