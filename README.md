## Twinsstone Web

Modern Next.js app using the App Router and a feature‑oriented folder structure. This document explains what each folder is for.

### Scripts

- `dev`: start local development server
- `build`: compile production build
- `start`: run the built app
- `lint`: run ESLint

### Project Structure

```
public/
  images/            # Static images served as‑is
  icons/             # SVG/icons used across the app
  robots.txt         # Crawling rules for search engines

src/
  app/               # Next.js App Router entry
    layout.tsx       # Root layout (theme, providers, html/body)
    page.tsx         # Home page
    (web)/           # Route group for public website
    (cms)/           # Route group for admin/CMS

  components/
    ui/              # Primitive, reusable UI elements (Button, Input, etc.)
    layout/          # Shell components (Header, Footer, Sidebar)
    shared/          # Cross‑feature widgets/modules

  features/
    auth/            # Authentication flows (login, register, reset, etc.)
    dashboard/       # Dashboard pages, widgets, and logic

  hooks/             # Reusable React hooks (e.g., useUser, useBreakpoint)
  lib/               # Core libraries/clients (fetchers, API clients, adapters)
  constants/         # App‑wide constants and configuration values
  context/           # React Context providers and related code
  store/             # State management (Zustand/Redux/Jotai) stores
  styles/            # Global stylesheets (e.g., Tailwind layer, CSS vars)
  utils/             # Small, pure utilities and helpers

types/               # Global TypeScript types and validators
```

### Conventions

- Co-locate code by feature inside `src/features/*` when possible.
- Keep UI primitives in `src/components/ui/` and compose them in features/pages.
- Avoid deep nesting; prefer small, focused modules.
- Utilities should be pure and framework‑agnostic.

### Development

1. Install dependencies with your preferred package manager (pnpm/yarn/npm).
2. Run `pnpm dev` (or `npm run dev` / `yarn dev`).
3. Visit `http://localhost:3000`.

### Deployment

- Generate a production build with `pnpm build`, then run `pnpm start`.

### Notes

- Static assets in `public/` are served from the site root. Example: `/images/logo.png`.
- Add new route groups in `src/app/` as needed, keeping concerns separated.
