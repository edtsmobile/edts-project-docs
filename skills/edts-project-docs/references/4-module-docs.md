# Module and Flow Docs

Each doc type has variants. Pick one with the rules below, unless the user or the task row names one (e.g. "Do D14 with flow/journey"). **The folder is the template**: write app-repo docs to `docs/<type folder>/<variant>/` and shared `flow/journey` docs to `edts-mobile-docs/docs/<product>/journeys/`. Write `<type>/<variant>` in the task's **Type** column in `docs/STATUS.md`. One project can use several variants of the same type.

If a doc moves to another variant, move the file and fix every link to it (`grep -rn <old-name> AGENTS.md docs/`).

## Module Docs — `docs/modules/<variant>/<name>.md`

| Template | Use when | File |
| --- | --- | --- |
| `module/feature` | The area has screens the user sees (login, cart, payment, profile) | [assets/templates/module/feature.template.md](../assets/templates/module/feature.template.md) |
| `module/core` | Shared code with no screens (base classes, helpers, design system, networking core) | [assets/templates/module/core.template.md](../assets/templates/module/core.template.md) |

- File name: kebab-case of the module or area (`FeatureCart` → `feature-cart.md`, `:feature:cart` → `feature-cart.md`).
- Read the entry points, ViewModels/UseCases, and the repositories before writing.
- **module/feature:** list every screen with its ViewModel; document navigation in and out, data sources, and loading/empty/error/logged-out states. Link to service docs instead of listing endpoints (relative path for `service/sdk`, GitHub URL in `edtsmobile/edts-mobile-docs` for `service/rest`).
- **module/core:** list what other code uses (iOS: `public`/shared symbols; Android: non-`internal` symbols used across modules) with real usage counts from `grep`.
- Skip sections that do not apply. Do not write "N/A" sections.

Prioritise when there are many modules: Core/shared modules first, then the features with the most code or most recent churn (`git log --since=6.months --name-only`). Ask the user before documenting more than 5 modules in one run. Leave the rest as `todo` rows in `docs/STATUS.md`.

## Flows

| Template | Use when | Written to | File |
| --- | --- | --- | --- |
| `flow/sequence` | A process that crosses code layers or modules (login + token refresh, checkout, push handling) | `docs/flows/sequence/<flow>.md` (app repo) | [assets/templates/flow/sequence.template.md](../assets/templates/flow/sequence.template.md) |
| `flow/journey` | Mostly screens and user choices (onboarding, registration, first-time setup) | `edts-mobile-docs`: `docs/<product>/journeys/<flow>.md` (shared) | [assets/templates/flow/journey.template.md](../assets/templates/flow/journey.template.md) |

- Trace the flow through real code. Every arrow and step must correspond to code or an API value you found.
- **`flow/sequence` (app repo):** use real type names as diagram participants and real file paths in steps.
- **`flow/journey` (shared in `edts-mobile-docs`):**
  - Check existing files in `docs/<product>/journeys/` of `edts-mobile-docs` first (local clone or `gh api`); if another client (the other platform, or the product's app or SDK) already wrote the journey, update it in place rather than creating a second copy.
  - Keep it focused on screens, user actions, app behavior, and branches — leave client code paths and module links in the app repo's `module/feature` and `flow/sequence` docs.
  - Mark any client-specific step or branch inline with `Android:` / `iOS:`; if the product has both an app and an SDK, name the client instead: `Android app:`, `iOS app:`, `Android SDK:`, `iOS SDK:`.
  - If the app repo already has `docs/flows/journey/<flow>.md`, merge it into the shared doc and replace the local file with a link to the shared GitHub URL.
  - Update both `<edts-mobile-docs>/docs/<product>/README.md` and the **Shared docs** section of the app repo's `docs/README.md`.
- List failure paths and exits (expired token, network error, cancelled payment) — they are what people need the doc for.
- Good first flows: app launch, login/session refresh, the app's main transaction (checkout, booking, payment), deep link handling.

