# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
pnpm dev        # Start dev server with Turbopack
pnpm build      # Production build
pnpm start      # Start production server
```

No lint or test scripts are configured.

Seed the database via `GET /api/seed` (route at `app/seed/route.ts`).

## Architecture

This is the **Acme Dashboard** — a Next.js App Router application for invoice/customer management. It follows the [Next.js Learn course](https://nextjs.org/learn) structure.

### Routing

```
/                          → Home (login link)
/dashboard                 → Dashboard layout (sidebar nav)
/dashboard/(overview)      → Main dashboard: revenue chart, cards, latest invoices
/dashboard/invoices        → Invoice list with search & pagination
/dashboard/invoices/create → Create invoice form
/dashboard/invoices/[id]/edit → Edit invoice form
/dashboard/customers       → Customers (stub)
/api/seed                  → Seeds the database
/query                     → Debug route
```

All page components are async Server Components. Client components are used only where interactivity is required (search input, pagination, nav links).

### Data Layer

- **Database**: PostgreSQL via `postgres` driver, connecting through `POSTGRES_URL` env var.
- **Fetching**: `app/lib/data.ts` — all async server-side functions (no API routes for reads). Several functions have artificial delays to simulate realistic loading for Suspense demo purposes.
- **Mutations**: `app/lib/action.ts` — Next.js Server Actions using Zod validation, followed by `revalidatePath()` to bust the cache.
- **Types**: `app/lib/definitions.ts`
- **Utilities**: `app/lib/utils.ts` (`formatCurrency`, `formatDateToLocal`, `generateYAxis`, `generatePagination`)

### UI Patterns

- Suspense boundaries with skeleton loaders (`app/ui/skeletons.tsx`) wrap async data-fetching components for progressive rendering.
- Tailwind CSS with a custom 13-column grid and shimmer animation (configured in `tailwind.config.ts`).
- Fonts: Inter (sans-serif) and Lusitana (serif) via `app/ui/fonts.ts`.

### Authentication

`next-auth` 5 beta is installed but not fully wired up. `AUTH_SECRET` in `.env` is empty and needs to be set before auth will work. The seed user is `user@nextmail.com` / `123456`.

### Environment Variables

Required in `.env`:
- `POSTGRES_URL` — local PostgreSQL connection string
- `AUTH_SECRET` — must be set for next-auth to function
- `AUTH_URL` — defaults to `http://localhost:3000/api/auth`
