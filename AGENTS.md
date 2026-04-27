# Repository Guidelines

## Project Structure & Module Organization
This project is a Next.js App Router dashboard starter. Route files live in `app/`; keep page and route handlers near their route segments (for example `app/page.tsx`, `app/query/route.ts`). Shared UI components live in `app/ui/`, with feature-specific subfolders such as `app/ui/dashboard/` and `app/ui/invoices/`. Server-side helpers, data access, and shared types live in `app/lib/`. Static assets belong in `public/`. Use the `@/*` TypeScript path alias for cross-folder imports.

## Build, Test, and Development Commands
Use `pnpm` because the repo includes `pnpm-lock.yaml`.

- `pnpm install`: install dependencies.
- `pnpm dev`: start the local dev server with Turbopack at `http://localhost:3000`.
- `pnpm build`: run the production build; this is the main validation step in the current repo.
- `pnpm start`: serve the production build locally after `pnpm build`.

There is no dedicated `test` or `lint` script yet, so avoid adding commands to documentation or CI without updating `package.json`.

## Coding Style & Naming Conventions
Write TypeScript with `strict` mode assumptions in mind. Follow the existing style: 2-space indentation, semicolons, single quotes in `.ts`/`.tsx`, and concise functional React components. Use PascalCase for component files such as `login-form.tsx` exports, kebab-case for route and utility filenames, and keep Tailwind utility classes close to the JSX they style. Prefer colocating small helpers with their feature unless they are reused broadly in `app/lib/`.

## Testing Guidelines
Automated tests are not set up yet. For now, treat `pnpm build` as the minimum pre-PR check and manually verify key flows you touch in the browser. If you add tests, place them beside the feature or under a top-level `tests/` directory, and name them `*.test.ts` or `*.test.tsx`.

## Commit & Pull Request Guidelines
This repository has no commit history yet, so adopt simple imperative commit messages such as `Add invoice pagination`. Keep each commit scoped to one change. Pull requests should include a short summary, affected routes/components, any required environment changes, and screenshots for UI updates.

## Security & Configuration Tips
Copy `.env.example` to `.env.local` and never commit secrets. Database and auth values are required for seeded dashboard flows; keep `AUTH_SECRET` and Postgres credentials in local or hosted environment configuration only.
