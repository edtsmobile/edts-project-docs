# Service Docs

A service doc describes the contract between the app and something outside it: the app's backend API or an SDK. Module docs describe screens and link here instead of listing endpoints.

| Template | Use when | Written to | File |
| --- | --- | --- | --- |
| `service/rest` | The app's own backend API (shared by every app and SDK of the product) | `edts-mobile-docs`: `docs/<product>/services/<service>.md` | [assets/templates/service/rest.template.md](../assets/templates/service/rest.template.md) |
| `service/sdk` | A third-party or in-house SDK (Firebase, payment SDK, maps, analytics) | `docs/services/sdk/<sdk>.md` (app repo) | [assets/templates/service/sdk.template.md](../assets/templates/service/sdk.template.md) |

Write `service/rest` or `service/sdk` in the task's **Type** column in `docs/STATUS.md`.

## One Doc per What?

- **service/rest (shared in `edts-mobile-docs`):** one doc per **backend service or API domain** (derived from the backend service name or top-level API path prefix, e.g. `orders.md`, `auth.md`), **not** per client service class. Always check `docs/<product>/services/` in `edts-mobile-docs` first (local clone or `gh api`) so every app and SDK of the product converges on the same filename; if another client (the other platform, or the product's app or SDK) already created it, update it in place.
- **service/sdk (app repo):** one doc per SDK, even when several of its products are used (Firebase Messaging + Remote Config + Crashlytics = one `firebase.md`). File name: kebab-case of the SDK name.

## What to Read

| Topic | iOS | Android |
| --- | --- | --- |
| Endpoints | `*Service.swift`, endpoint enums/constants | Retrofit interfaces, Ktor clients |
| Request/response models | `Codable` structs | `@Serializable` / Moshi / Gson data classes |
| Headers & auth | Base service, interceptors, `URLRequest` setup | OkHttp interceptors, authenticators |
| Error mapping | Status checks in the service and its callers | `Response` handling, `Result` wrappers, error mappers |
| SDK setup | `AppDelegate`, `Podfile.lock` / `Package.resolved`, config plists | `Application`, `libs.versions.toml` / Gradle files, `google-services.json` |

## Rules

- **service/rest (shared contract):**
  - Keep the doc platform-agnostic: document the wire contract (HTTP method, literal path, JSON payload fields / query params, headers, success/error rules, retries, caching, gotchas). Leave client class names and file paths in the app repo's module and sequence docs.
  - Still open and verify every endpoint, payload, header, and error branch in source code before writing.
  - Mark any client-specific behavior or config key difference inline with `Android:` / `iOS:`; if the product has both an app and an SDK, name the client instead: `Android app:`, `iOS app:`, `Android SDK:`, `iOS SDK:`.
  - Path column: the literal HTTP path (not a client constant name). **Never** write hostnames, base URLs, keys, or tokens. Name the config key instead (e.g. `Android: BASE_URL / iOS: HOST_URL`).
  - Response Handling: state the success rule exactly as the code checks it (e.g. HTTP 200 **and** `status == "00"`), then every failure branch handled, including decode failures.
  - Endpoint Details: only for endpoints with non-obvious fields (enums, units, date formats, optional vs required). Do not copy whole schemas.
  - If the app repo already has `docs/services/rest/<name>.md`, merge its content into the shared doc in `edts-mobile-docs` and replace the local file with a short link to the shared GitHub URL.
  - Update both `<edts-mobile-docs>/docs/<product>/README.md` and the **Shared docs** section of the app repo's `docs/README.md`.
- **service/sdk (app repo):**
  - List real file paths and code symbols (`Initialised in`, `Where`).
  - List the data sent to the SDK (events, user IDs, tokens) and whether it is personal data.
- Mark anything inferred, such as a field's meaning, with `> [!NOTE] Unverified:`.
