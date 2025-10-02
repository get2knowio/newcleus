# Repository Guidelines

## Project Structure & Module Organization
- `server/` provides the Node.js backend: lifecycle code in `core/`, GraphQL schema/resolvers in `graph/`, Objection models in `models/`, and Knex migrations in `db/migrations/`. Entrypoints are `index.mjs` and `pnpm dev`.
- `ux/` holds the Quasar/Vite SPA. Vue components live in `src/`, static assets in `public/`, and build settings in `vite.config.js`.
- Documentation content sits in `blocks/` and `docs/`; infrastructure and container assets reside in `dev/`. Duplicate `config.sample.yml` as `config.yml` before launching services.

## Build, Test, and Development Commands
- Backend: `cd server && pnpm install && pnpm dev` for hot reload; use `pnpm start` to emulate production.
- Frontend: `cd ux && pnpm install && pnpm dev` to serve on `http://localhost:3001`; run `pnpm build` to refresh the assets consumed by the backend on port 3000.
- Both workspaces expect Node 18+; align versions with the locked `pnpm` release noted in each package.

## Coding Style & Naming Conventions
- JavaScript follows Standard/neostandard via `eslint.config.*`; keep two-space indentation, single quotes, and semicolon-free modules.
- Prefer `.mjs` for backend modules, PascalCase for Vue single-file components, and kebab-case for directories.
- Run `pnpm exec eslint .` inside `server` or `ux` before committing; adjust lint overrides in the local config files, not via inline disables.

## Testing Guidelines
- No global runner is wired yet. For backend features, add integration tests alongside the module (e.g., `server/modules/<feature>/tests/`) and expose them through a local `pnpm test` script.
- Frontend behaviours should be covered with Vitest + Vue Test Utils under `ux/src/__tests__/`; register matching scripts so teammates can run `pnpm test` from the `ux` folder.
- Document any seeded data or services your tests expect so the Dev Container and CI can reproduce them.

## Commit & Pull Request Guidelines
- Follow Conventional Commits (`feat:`, `fix:`, `chore:`) as seen in recent history; keep changes scoped and reference related issues.
- PRs should explain intent, list manual or automated checks, and attach screenshots or GIFs for UI updates. Validate `pnpm build` (UX) and `pnpm start` (server) locally before requesting review.

## Configuration & Environment Tips
- Services target PostgreSQL 16+. Use the containers under `dev/containers/` or point `.env` variables to your own instance.
- Never commit real secrets; keep overrides in `config.yml` or environment variables and document defaults in module READMEs.
- After dependency updates, refresh the relevant `pnpm-lock.yaml` and note Node.js version bumps in the PR description.
