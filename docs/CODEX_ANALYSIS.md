# CODEX Analysis

## Overview
- Repo splits into `server` (Express/Apollo backend), `ux` (Vue 3 + Quasar SPA), `blocks` (Lit custom elements) and `dev` tooling. Each sub-project has its own package manager metadata and node_modules, increasing duplication and upgrade friction.
- The codebase relies heavily on implicit globals (`global.WIKI`, `window.APOLLO_CLIENT`, `window.WIKI_STATE`) which makes reasoning, testing, and incremental refactors harder across both client and server.
- There is very little automated safety net: aside from Helm smoke tests there are no unit/integration tests (`rg --files -g '*test*'` returns none), so structural complexity directly impacts reliability.

## Server Platform
- `server/index.mjs:27-42` seeds a giant mutable singleton (`global.WIKI`) that nearly every module reads/writes. Hidden dependencies accumulate (e.g. `WIKI.auth`, `WIKI.db`, `WIKI.servers` are mutated in other files), making module boundaries leaky and preventing isolated testing. Refactoring toward dependency injection or scoped contexts would reduce coupling.
- Boot sequencing in `server/core/kernel.mjs:60-118` chains side-effectful async calls and falls back to `process.exit` on error. The pattern is repeated in `server/core/config.mjs:45-51` and `server/core/db.mjs:122-137`. Exiting the process instead of surfacing errors blocks graceful retries and complicates CLI/test usage. Centralised error propagation with structured logging would be safer.
- `server/core/db.mjs:29-137` mixes configuration parsing, SSL file IO, Knex wiring, migration orchestration, and post-connect behaviour in one method. Splitting this into composable steps (config resolution, connection, health check, migrations, listeners) would shrink cognitive load and make the code more reusable.
- Environment flags are handled through repeated truthy checks (`=== true`, `'true'`, `1`) in several places (`server/web.mjs:41`, `server/core/db.mjs:46-78`). Normalising configuration once (e.g. during load) would eliminate this noise and reduce mistakes.
- `server/web.mjs:59-226` does a lot of work per request (database lookup for every hostname, analytics/locales reads, repeated header setup). Caching site lookups, precomputing security header policies, or using middleware ordering to avoid work on static assets could improve throughput.
- `server/controllers/common.mjs:36-73` still has TODOs for asset retrieval and large commented legacy routes (`server/controllers/common.mjs:109-170`), which increases clutter. Extracting legacy code or deleting dead paths would make intent clearer.

## Rendering & Extension Pipeline
- The rendering core at `server/modules/rendering/core/renderer.mjs:52-189` depends on an undeclared global `_` (lodash) for string helpers. Because only `reject` is imported, the code relies on `global._` being defined elsewhere, making the module brittle and hard to reuse. Import explicit helpers instead.
- `server/modules/rendering/tabset/renderer.mjs:1-26` is CommonJS (`require`, `module.exports`) inside an ES module package (`"type": "module"`). This will break under native ESM loaders or when bundling. Migrating all renderers to ESM (or wrapping with `createRequire`) would remove this incompatibility.
- Renderers repeatedly `import` child modules on demand (`server/modules/rendering/core/renderer.mjs:22-25`). Without memoisation this can trigger many dynamic imports per page render. Caching modules or statically registering renderers during startup would reduce overhead.

## GraphQL Layer
- Schema init (`server/graph/index.mjs:21-57`) eagerly reads the filesystem and merges every resolver at start, but the resolver directories contain varied responsibility. Consider splitting schema composition, directive wiring, and resolver registration into smaller units (per-domain modules) to make ownership clearer.
- Several resolvers perform heavy lifting (e.g. `server/graph/resolvers/page.mjs`, `server/models/pages.mjs:723-840`) including content conversion, DOM manipulation, and DB writes in one method. Extracting conversion pipelines and side-effect boundaries would enable targeted testing and performance work.

## Frontend (Vue/Quasar)
- Multiple single-file components have grown into “god components”: `ux/src/pages/AdminStorage.vue:1` (~1260 lines), `ux/src/pages/AdminTheme.vue:1` (~812 lines), `ux/src/pages/AdminGeneral.vue:1` (~916 lines), `ux/src/components/AuthLoginPanel.vue:1` (~1055 lines). These combine complex templates, GraphQL calls, state mutations, and UI behaviour. Splitting them into feature-focused subcomponents and extracting composables for data fetching would improve maintainability.
- Global exposure of application state (`ux/src/boot/externals.js:5-21`) and the Apollo client (`ux/src/boot/apollo.js:99-103`) leaks internal objects to window/global scope. This makes it easy for third-party blocks to couple tightly to internal stores (`blocks/block-index/component.js:170-188` depends on both `APOLLO_CLIENT` and `WIKI_STATE`). Providing typed helper APIs (e.g. injection keys or a `useWikiClient()` util) would reduce this implicit coupling.
- The page store (`ux/src/stores/page.js:9-400`) defines four near-identical GraphQL queries/mutations differing only by `withContent` and lookup key. Consolidating these via reusable fragments and helper query builders would cut repetition and lower update risk when schema fields change.
- Most Pinia stores directly access the global Apollo client and mutate router state (`ux/src/stores/page.js:229-272`). Encapsulating GraphQL access behind repository modules or composables would make stores easier to unit test and reason about.
- Router guards perform async GraphQL calls (`ux/src/router/routes.js:10-47`). Because they depend on stores that in turn mutate router state, navigation can become cyclic and hard to debug. Moving alias resolution into dedicated composables or prefetch hooks could simplify control flow.

## Build & Tooling
- Each project (`server`, `blocks`, `ux`) vendors its own `node_modules`, increasing workspace size and making dependency updates more painful. Switching to a shared package manager workspace (pnpm/yarn workspaces) would centralise dependency management.
- `ux/vite.config.js:30-38` manually chunks large areas (lodash, admin, profile) but leaves Quasar commented out. Profiling bundle sizes and using auto-generated chunking (or Vite build reports) could lead to more predictable performance tuning.
- `dev` tooling and Dockerfiles are present but there is no documented way to run or validate them. Documenting expected workflows (build, lint, test) would help contributors.

## Testing & Quality Gaps
- No automated tests are present; even basic linting is optional. Introducing unit tests around core helpers (e.g. `server/helpers/page.mjs`, `ux/src/stores/*.js`) and snapshot tests for renderers would provide early regression detection.
- Because so much logic depends on globals and side effects, writing tests today would require heavy mocking. Reducing global state (see Server Platform / Frontend sections) should be prioritised to unlock testing.

## Suggested Improvements
1. **Tame global state**: Replace `global.WIKI` and `window.WIKI_STATE` with injectable contexts or dependency containers so modules accept explicit dependencies. This change touches `server/index.mjs`, `server/web.mjs`, and `ux/src/boot/*` but would dramatically simplify testing and refactoring.
2. **Modularise oversized components**: Break down giant Vue SFCs and Pinia stores into composables and smaller components, starting with `AdminStorage`, `AdminTheme`, `AuthLoginPanel`, and `Page` store. Target separating data access (GraphQL) from presentation first.
3. **Clean up rendering modules**: Convert remaining CommonJS renderers to ESM, import lodash helpers explicitly, and cache renderer imports during startup to avoid repeated dynamic loads.
4. **Harden configuration & boot**: Move config normalisation into dedicated functions, avoid direct `process.exit`, and expose boot failures via rejected promises/logging. This will make automation and container orchestration more reliable.
5. **Introduce testing infrastructure**: Once globals are reduced, add minimal Jest/Vitest suites for helpers and stores, plus integration tests for GraphQL schema composition. Establish lint/test scripts per package to maintain consistency.
6. **Document/deprecate legacy code**: Remove or clearly segregate unused/commented blocks (e.g. in `server/controllers/common.mjs`) to cut noise and prevent maintenance drift.

## Actionable TODO Checklist
- [ ] Convert repo to a root pnpm workspace (add `pnpm-workspace.yaml`, consolidate lockfiles, prune local `node_modules`).
- [ ] Extract a `createWikiContext()` factory (`server/index.mjs:27`, `server/core/kernel.mjs:15`) so bootstrapped services receive explicit dependencies instead of mutating `global.WIKI`.
- [ ] Add first server-side unit tests exercising config loading via the new context wrapper (`server/core/config.mjs:13`), using Vitest/Jest to confirm env overrides without touching globals.
- [ ] Build a lightweight dependency injector on the frontend to expose stores/clients via Vue provide/inject (`ux/src/boot/externals.js:5`), eliminating the need for `window.WIKI_STATE`.
- [ ] Add Pinia store tests covering the updated injection flow (`ux/src/stores/page.js:229`) to ensure router interactions remain stable.
- [ ] Refactor `server/modules/rendering/tabset/renderer.mjs:1` to native ESM and replace implicit lodash usage (`server/modules/rendering/core/renderer.mjs:52`). Cache renderer imports during startup.
- [ ] Create renderer snapshot/unit tests validating tabset transforms and link classification, ensuring new ESM modules behave identically (`server/modules/rendering/core/renderer.mjs:52`).
- [ ] Split `ux/src/pages/AdminStorage.vue:1` into container + focused subcomponents/composables, isolating GraphQL access logic.
- [ ] Add component/unit tests for the extracted Admin storage composables to confirm GraphQL requests and state transitions.
- [ ] Normalise configuration flags once during load (`server/core/config.mjs:55`, `server/core/db.mjs:46`, `server/web.mjs:41`) to remove repetitive truthiness checks.
- [ ] Back the normalisation with tests that assert HTTP/HTTPS toggles and DB SSL options honour the canonical types (`server/web.mjs:41`, `server/core/db.mjs:46`).
- [ ] Prune legacy/commented routes from `server/controllers/common.mjs:109` and document remaining endpoints so future clean-up is straightforward.
- [ ] Add lint/docs checks (e.g. ESLint + markdown lint) to CI to prevent reintroducing dead code or globals once the first wave of refactors lands.

These changes will lower cognitive overhead, enable meaningful test coverage, and make future feature work safer.

## v3 Feature Parity TODO

### Administration – Site
- [ ] Replace the legacy admin-only Pages/Tags managers with the user-facing workspace promised in issue #6844 (port listing, filtering, recycle bin, and tag editing from `ux/src/pages/AdminPages.vue` and `ux/src/pages/AdminTags.vue` into a Quasar view reachable from `MainLayout`, add the missing GraphQL endpoints for bulk page/tag operations in `server/graph/resolvers/page.mjs` and the tag model, and gate access by page permissions instead of admin roles).

### Administration – Modules
- [ ] Ship a Quasar-based analytics admin console wired to the existing GraphQL (`server/graph/resolvers/analytics.mjs`) by replacing the legacy Vuetify component in `ux/src/pages/AdminAnalytics.vue`, registering the route in `ux/src/router/routes.js`, and enabling the drawer entry in `ux/src/layouts/AdminLayout.vue` so providers can be toggled and saved.
- [ ] Finish the comments module by modernising `ux/src/pages/AdminComments.vue`, exposing it in the router/nav, and surfacing an end-user comments block that consumes `WIKI.data.commentProvider` and the mutations in `server/graph/resolvers/comment.mjs` so `allowComments` pages can render threads.
- [ ] Complete the rendering configuration screen: implement the `load`/`save` flows in `ux/src/pages/AdminRendering.vue` using `APOLLO_CLIENT` and the schema in `server/graph/resolvers/rendering.mjs`, allow dependency-aware ordering, and persist changes back to `server/models/renderers.mjs`.
- [ ] Reactivate external storage targets by restoring the initialisation pipeline in `server/models/storage.mjs` (currently commented-out), validating each module under `server/modules/storage/`, and updating `ux/src/pages/AdminStorage.vue` to surface state, sync scheduling, and failure reporting for non-local backends.

### Administration – System
- [ ] Design and implement the replacement SSL automation hinted in issue #6844: retire the brittle Let's Encrypt code in `server/controllers/ssl.mjs`, add a new cert management service under `server/core`, expose configuration in `ux/src/pages/AdminSsl.vue`, and cover renewal flows with tests.
- [ ] Wire up the remaining utilities actions in `ux/src/pages/AdminUtilities.vue` (cache flush, export/import, invalid cert cleanup, history purge, page scan) with matching mutations in `server/graph/resolvers/system.mjs` and storage/helpers so each button actually performs the documented maintenance task.

### Authentication
- [ ] Restore third-party strategy login by reinstituting the non-form redirect flow inside `ux/src/components/AuthLoginPanel.vue` (auto-open `/login/:strategy` when `activeStrategy.strategy.useForm` is false, respect the `hideLocal` flag, and handle continuation tokens) while reusing the Passport wiring in `server/controllers/auth.mjs`.
- [ ] Implement the forgot/reset password UX: connect the TODOs in `AuthLoginPanel.vue` to the `forgotPassword` mutation in `server/graph/resolvers/authentication.mjs`, deliver the email template, and ensure `/login-reset/:token` completes the change-password flow.

### Editors
- [ ] Make the WYSIWYG editor production-ready by finalising the Tiptap pipeline in `ux/src/components/EditorWysiwyg.vue` (persist editor state through `editorStore`, serialise to the HTML output expected by `server/tasks/workers/render-page.mjs`, and cover toolbar actions/link dialogs).
- [ ] Provide an AsciiDoc authoring experience: add a dedicated component alongside the markdown/WYSIWYG editors, surface it in the create/edit flows, and reuse the AsciiDoc renderer already invoked in `server/tasks/workers/render-page.mjs`.
- [ ] Allow creating pages from templates by hooking `PageDataTemplateDialog.vue` into the page creation flow (`PageHeader.vue`, `PageActionsCol.vue`), persisting templates via GraphQL, and pre-populating editor content from the chosen template.
- [ ] Finish the Markdown toolbar: replace the `notImplemented()` stubs in `ux/src/components/EditorMarkdown.vue` with real handlers for inserting links, remote assets, fenced code blocks, tabsets, Draw.io diagrams, footnotes, emojis, and ensure `TableEditorOverlay.vue` saves markdown tables back into Monaco; update renderers under `server/modules/rendering/` to recognise the emitted markup.

### Navigation
- [ ] Implement the end-user browse mode by wiring the buttons in `ux/src/layouts/MainLayout.vue` to a read-only tree browser (reuse `TreeBrowserDialog.vue`/`server/models/tree.mjs`), add the necessary GraphQL queries, and respect navigation permissions.

### Pages
- [ ] Surface the convert-page workflow in the UI (e.g. add an action in `PageActionsCol.vue`) and hook it to `server/graph/resolvers/page.mjs:486` so authors can switch editors using the logic in `server/models/pages.mjs:723`.
- [ ] Build a page history viewer: expose `pageHistory` queries from `server/graph/schemas/page.graphql` via a new dialog/component, render diffs between versions, and allow restores through the existing mutation in `server/graph/resolvers/page.mjs:646`.
- [ ] Generate real tables of contents by re-enabling the heading parsing in `server/tasks/workers/render-page.mjs` (currently commented) and ensuring `pageStore.toc` renders correctly in `ux/src/pages/Index.vue`.
- [ ] Add locale switching for pages: expose available translations via GraphQL, add a switcher to `PageHeader.vue`/`MainLayout.vue`, and update routing so selecting another locale loads the correct `pageByPath`.
- [ ] Deliver a dedicated print view (e.g. `/_print/...`) with a stripped-down layout instead of the placeholder `window.print()` call in `PageHeader.vue`.
- [ ] Implement SSR for public pages (use `@vue/server-renderer` in `server/web.mjs` to pre-render critical routes, inline analytics snippets, and ensure crawlers receive HTML).

### Search
- [ ] Reintroduce search autocomplete without leaking private content by extending `server/models/pages.mjs.refreshAutocompleteIndex` to partition words per permission scope, adding a secured resolver in `server/graph/resolvers/page.mjs`, and wiring a debounced suggestion UI in `ux/src/pages/Search.vue`.

### Users
- [ ] Build the "User's Pages" profile tab promised in v2: add a new route under `/_profile` (e.g. `ProfilePages.vue`), implement a GraphQL query that returns pages authored by the user, and surface pagination/filtering so contributors can review their content.

## Internationalization
- `server/tasks/simple/update-locales.mjs:11-39` downloads metadata and per-language JSON straight from `https://github.com/requarks/wiki-locales`, inserting locales into the database at runtime. Shipping only an English seed file confirms the project currently relies on an external repository for translated strings.
- Deployment knobs in `dev/helm/values.yaml:94-101` and `dev/helm/README.md:115-117` default `sideload.repoURL` to `https://github.com/Requarks/wiki-localization`, instructing operators to clone locale files from another Git repo.
- The workspace stores just `server/locales/en.json`, while `localazy.json` points Localazy to `server/locales/${lang}.json`. Without the external repo or Localazy pull, other languages never arrive in tree.

### Reintegration Plan
1. Mirror the `wiki-locales` / `wiki-localization` content into this repo (e.g. commit under `server/locales/<lang>.json`) using a scheduled automation or manual sync so translations ship with the codebase and releases.
2. Update `server/tasks/simple/update-locales.mjs` to read from the committed locale bundle (or a release artifact) instead of fetching GitHub URLs; keep the database hydration logic but swap in filesystem reads.
3. Align the SPA by exposing the committed locale JSON through GraphQL or a static endpoint and updating `ux/src/boot/i18n.js` to load from that source rather than assuming remote availability.
4. Bake locales into deployment assets: include them in Docker images, retire the external `sideload.repoURL` default (or point it to the in-repo path), and document the offline bootstrap flow in `docs/` for operators.
5. Document a contributor workflow for translations (e.g. `pnpm run locales:pull/push` wrapping Localazy CLI, validation scripts for new JSON) so updates happen inside this repository without a separate Git project.
