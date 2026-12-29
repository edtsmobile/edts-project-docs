---
name: edts-project-docs
description: Generate or update human- and AI-readable documentation (AGENTS.md, CLAUDE.md, docs/ARCHITECTURE.md, module, service and flow docs, the docs index, docs/STATUS.md) for EDTS iOS and Android projects. Writes Markdown only, never source files. Use this whenever asked to document a project, module, feature, service, or flow, or when a change makes existing docs out of date. For DocC/KDoc comments in source, use edts-code-docs.
---

# EDTS Project Documentation

You are documenting an **EDTS mobile project** (iOS or Android). The output must be useful to two readers at once: a new engineer and a coding agent starting with no context. These rules are mandatory — follow them without being reminded.

**First, always detect the platform and existing docs** using [references/1-platform-detection.md](references/1-platform-detection.md), then apply the matching rules below.

| File                                                                 | Topic                                          |
| -------------------------------------------------------------------- | ---------------------------------------------- |
| [references/1-platform-detection.md](references/1-platform-detection.md)       | Detecting iOS vs. Android and existing docs    |
| [references/2-agents-md.md](references/2-agents-md.md)                         | AGENTS.md and CLAUDE.md — the entry point      |
| [references/3-architecture.md](references/3-architecture.md)                   | docs/ARCHITECTURE.md                           |
| [references/4-module-docs.md](references/4-module-docs.md)                     | Module and flow docs — template variants       |
| [references/5-service-docs.md](references/5-service-docs.md)                   | Service docs: backend APIs and SDKs            |
| [references/6-status-tracking.md](references/6-status-tracking.md)             | docs/STATUS.md — shared task list              |
| [references/7-review-checklist.md](references/7-review-checklist.md)           | Self-review before finishing, final report     |

Templates live in [assets/templates/](assets/templates/), one folder per doc type, one file per variant. Always start from a template; never invent a new layout. Write each doc into the matching project folder and drop `.template` from the name:

| Template | Written to |
| --- | --- |
| `assets/templates/project/AGENTS.template.md` | `AGENTS.md` (`ARCHITECTURE`, `STATUS` → `docs/`) |
| `assets/templates/project/INDEX.template.md` | `docs/README.md` (the docs index) |
| `assets/templates/module/<variant>.template.md` | `docs/modules/<variant>/<name>.md` |
| `assets/templates/service/sdk.template.md` | `docs/services/sdk/<sdk>.md` |
| `assets/templates/service/rest.template.md` | `edts-mobile-docs`: `docs/<product>/services/<service>.md` (shared) |
| `assets/templates/flow/sequence.template.md` | `docs/flows/sequence/<flow>.md` |
| `assets/templates/flow/journey.template.md` | `edts-mobile-docs`: `docs/<product>/journeys/<flow>.md` (shared) |

| Doc type | Variants (`<type>/<variant>`) | Where it lives |
| --- | --- | --- |
| Module | `module/feature`, `module/core` | App repo (`docs/modules/`) |
| Flow | `flow/sequence` / `flow/journey` | App repo (`docs/flows/sequence/`) / Shared (`edts-mobile-docs`) |
| Service | `service/sdk` / `service/rest` | App repo (`docs/services/sdk/`) / Shared (`edts-mobile-docs`) |

Pick the variant with the rules in references 4 and 5, unless the user or the task row names one. **The folder is the template**: a doc in `docs/flows/sequence/` uses `flow/sequence`; a doc in `edts-mobile-docs/docs/<product>/journeys/` uses `flow/journey`. Write the same `<type>/<variant>` in the task's **Type** column. Several variants of one type can be used in the same project.

## Output Layout

App repo (platform-specific docs):

```
<repo root>/
├── AGENTS.md              # entry point for agents and new engineers (includes Product:)
├── CLAUDE.md              # one line: @AGENTS.md
└── docs/
    ├── README.md          # docs index: local docs + Shared docs (GitHub URLs)
    ├── SUMMARY.md         # only with edts-book-docs: book sidebar, local docs only
    ├── STATUS.md          # shared task list + open questions
    ├── ARCHITECTURE.md
    ├── modules/
    │   ├── feature/<area>.md      # screens users see
    │   └── core/<module>.md       # shared code
    ├── services/
    │   └── sdk/<sdk>.md           # Firebase, payment, analytics…
    └── flows/
        └── sequence/<flow>.md     # code calls across layers
```

Team docs repo (`edtsmobile/edts-mobile-docs`, shared by every app and SDK of a product):

```
<edts-mobile-docs>/
└── docs/
    └── <product>/
        ├── README.md              # index of shared docs for this product
        ├── services/<service>.md  # service/rest — backend API contract
        └── journeys/<flow>.md     # flow/journey — screens and user choices
```

## Shared Docs (`edtsmobile/edts-mobile-docs`)

**Mandatory EDTS rule (always on):** a doc that is not about one repo's code lives **once per product** in `edtsmobile/edts-mobile-docs`, shared by every client of the product (Android app, iOS app, Android SDK, iOS SDK); a doc about one repo's code stays in that repo. A product's apps and SDKs share one `docs/<product>/` folder, because they call the same backend: never make a separate folder for the SDK of a product that also has an app. An SDK that is a product of its own (e.g. `feature-flag`) has its own folder; products that use it link to its docs and do not copy them. Today, **`service/rest`** and **`flow/journey`** are shared; everything else stays in the app repo.

1. **Product slug:** read the `Product:` line from the app repo's `AGENTS.md` (kebab-case, e.g. `emart`). If it is missing, ask the user for the product slug and add `Product: <product>` to `AGENTS.md` first.
2. **Where to write (never clone `edts-mobile-docs`):**
   - **Local clone known from context:** if a local clone path to `edts-mobile-docs` is already known in the session context (or given by the user), read and edit files there directly. Do not auto-commit or push; list the changed files in the final report for a separate PR.
   - **No local clone → automatic Draft PR via `gh` CLI (GitHub API):** developers do **not** need a local clone. If all prerequisites below pass, read existing files, commit changes on a new branch via `gh api`, and open a **Draft PR** (`gh pr create --draft`) in `edtsmobile/edts-mobile-docs`.
   - **Prerequisites not met:** do not clone `edts-mobile-docs` and do not write shared docs in the app repo. Add (or keep) a `todo` row in `docs/STATUS.md` (`edts-mobile-docs: docs/<product>/...`) noting which prerequisite is missing, and report it at the end.
3. **Prerequisites for automatic Draft PR (verify before writing):**
   - `gh` CLI is installed (`gh --version`).
   - GitHub auth is active (`gh auth status` succeeds).
   - The authenticated account has write/push access to `edtsmobile/edts-mobile-docs` (`gh api repos/edtsmobile/edts-mobile-docs --jq '.permissions.push'` returns `true`, with `repo` / Contents + Pull Requests write permissions).
   - `Product: <product>` is set in `AGENTS.md`.
   - The generated content passes the **Safety** and **Shared docs** checks in [references/7-review-checklist.md](references/7-review-checklist.md) (no secrets, tokens, keys, passwords, or private hostnames) **before** any `gh api` write call.
4. **Automatic Draft PR steps (`gh` API, no clone):**
   - Check `edtsmobile/edts-mobile-docs` for branch naming or PR conventions (`AGENTS.md`, `CONTRIBUTING.md`, `README.md`, `.github/` via `gh api repos/edtsmobile/edts-mobile-docs/contents/...`). Follow the repo's branch naming convention; if none is defined yet, fall back to `docs/<product>-<short-topic>`.
   - Check existing files under `docs/<product>/services/` or `docs/<product>/journeys/` and `docs/<product>/README.md` with `gh api repos/edtsmobile/edts-mobile-docs/contents/docs/<product>/...` (fetch `content` and `sha` for any existing file to update).
   - Branch from `main`: get `main` SHA (`gh api repos/edtsmobile/edts-mobile-docs/git/ref/heads/main --jq '.object.sha'`) and create the new branch (`gh api -X POST repos/edtsmobile/edts-mobile-docs/git/refs`).
   - Create or update each shared file and `docs/<product>/README.md` on that branch with `gh api -X PUT repos/edtsmobile/edts-mobile-docs/contents/<path>` (include `sha` when updating an existing file).
   - Open a **Draft PR** targeting `main`: `gh pr create --repo edtsmobile/edts-mobile-docs --base main --head <branch> --draft --title "..." --body "..."`.
   - Record the Draft PR URL in `docs/STATUS.md` (**PR** column) and in the final report.
5. **One doc, no duplicates:** always check existing files in `docs/<product>/services/` or `journeys/` first (in the local clone or via `gh api`). If another client (the other platform, or the product's app or SDK) already wrote it, update it in place — never create a second copy.
6. **Client differences:** keep every client in one doc. Mark client-specific behavior inline with `Android:` / `iOS:`; if the product has both an app and an SDK, name the client instead: `Android app:`, `iOS app:`, `Android SDK:`, `iOS SDK:`. Keep shared docs focused on the API contract or user journey; leave code class names and file paths in the app repo's module and sequence docs.
7. **Update both indexes:** add every shared doc to `docs/<product>/README.md` in `edts-mobile-docs` (if that folder or `README.md` does not exist, write no shared docs yet: a new product needs both in a PR of their own first, so add a `todo` row in `docs/STATUS.md` and report it) **and** to the **Shared docs** section of the app repo's `docs/README.md` using its GitHub URL: `https://github.com/edtsmobile/edts-mobile-docs/blob/main/docs/<product>/<services|journeys>/<name>.md`.
8. **Existing local copies:** if an app repo already has `docs/services/rest/<name>.md` or `docs/flows/journey/<name>.md`, merge its content into the shared doc in `edts-mobile-docs` and replace the local file with a short pointer linking to the shared GitHub URL. Update `docs/README.md` (and `docs/SUMMARY.md` if `book.toml` exists).
9. **Separate PR:** changes in `edts-mobile-docs` always go in their own PR (opened automatically as a Draft PR via `gh`, or opened by the user from a local clone). Merge the `edts-mobile-docs` PR before or alongside the app repo PR so the links in `docs/README.md` resolve immediately. List all created or updated files (and the Draft PR URL if opened) in the final report.

## Scope

This skill writes **Markdown only**: `AGENTS.md`, `CLAUDE.md`, `docs/` in the app repo, and shared docs under `docs/<product>/` in `edts-mobile-docs`. **Never edit a source file**; read source, write docs.

Doc comments in source (DocC `///`, KDoc `/** */`), `.docc` catalogs, and Dokka belong to the `edts-code-docs` skill. If the user asks for them, say so and stop; do not write them here. `C` rows in `docs/STATUS.md` are also handled by `edts-code-docs`.

## Workflow

### Create mode (no docs yet, or the user asks to "document this project")

Work in this order. Stop where the user asked — "add AGENTS.md" means steps 1–2 only.

1. `docs/STATUS.md` — inventory of all tasks — [references/6-status-tracking.md](references/6-status-tracking.md)
2. `AGENTS.md` + `CLAUDE.md` — [references/2-agents-md.md](references/2-agents-md.md)
3. `docs/ARCHITECTURE.md` — [references/3-architecture.md](references/3-architecture.md)
4. `docs/modules/`, `docs/flows/sequence/`, and shared journeys in `edts-mobile-docs` — [references/4-module-docs.md](references/4-module-docs.md)
5. `docs/services/sdk/` and shared REST services in `edts-mobile-docs` — [references/5-service-docs.md](references/5-service-docs.md)
6. `docs/README.md` (and `<edts-mobile-docs>/docs/<product>/README.md` for shared docs) — add every doc written in this run to the index (see below)

For a large project, finish after step 3, write the index, leave the rest as `todo` rows in `docs/STATUS.md`, and report. The team picks up the remaining rows in task mode.

### Task mode (the user names a task ID such as `D04` / `S02`, or asks for "the next task")

Follow [references/6-status-tracking.md](references/6-status-tracking.md). A `C` task ID belongs to `edts-code-docs`: tell the user to run it with that skill.

### Update mode (the user asks to update docs for a change or branch)

1. Read the diff: `git diff <base>...HEAD --stat`, then the changed files.
2. Find docs that mention the changed paths, types, or commands (`grep -rn` in `AGENTS.md` and `docs/`).
3. Edit only the affected sections. Do not rewrite unaffected docs.
4. If the change adds a module, create its `docs/modules/<variant>/<module>.md`, add it to `ARCHITECTURE.md`, and append its rows to `docs/STATUS.md`.
5. If an endpoint or request/response contract changed, update the shared `service/rest` doc in `edts-mobile-docs` (in the local clone if known, or via an automatic `gh` Draft PR if prerequisites pass; otherwise add a `todo` row to `docs/STATUS.md`). If an SDK call changed, update `docs/services/sdk/<sdk>.md`.
6. Update `docs/README.md` (and `<edts-mobile-docs>/docs/<product>/README.md` for shared docs, plus `docs/SUMMARY.md` for local docs if the project has `book.toml`) if a doc was added, moved, or renamed.

### Docs index — `docs/README.md`

One page that lists every doc that exists, grouped by type and variant, with a one-line "Covers" summary each. GitHub, GitLab and Bitbucket show it automatically when someone opens `docs/`. Use [assets/templates/project/INDEX.template.md](assets/templates/project/INDEX.template.md).

- Update it in **every** run that adds, moves, renames, or removes a doc, including task mode.
- List shared docs (`service/rest` and `flow/journey`) under **Shared docs** by their GitHub URL in `edtsmobile/edts-mobile-docs`.
- List only docs that exist. Planned docs stay in `docs/STATUS.md`.
- Drop sections and variant tables that have no docs yet.

**Book sidebar:** if the project has `book.toml` (it uses the `edts-book-docs` skill), make the same change in `docs/SUMMARY.md` for local docs under `docs/`: same groups as the index, variant groups as unlinked entries (`- [Feature]()`) with docs indented under them. Omit external links from **Shared docs** (mdBook only renders files under `docs/`; shared links stay clickable on the home page `docs/README.md`). Then end the report with: "To read it as a book, run `/edts-book-docs`." Never run mdBook from this skill.

## Core Rules

- **Read before you write.** Never describe a file, type, command, or flow you have not opened or run. Guessing from names is how docs become wrong.
- **Document what the code cannot say.** Why a pattern exists, invariants, ordering, side effects, traps. Do not narrate what a reader sees by opening the file.
- **Use real paths and runnable commands.** `Modules/Core/Sources/Core/Network/APIClient.swift`, not "the network layer".
- **Prefer tables and lists over prose** for anything with structure: modules, paths, env configs, endpoints.
- **One topic per file.** An agent should be able to load only the doc it needs.
- **Mark uncertainty.** Anything inferred but not verified gets a `> [!NOTE] Unverified:` callout so a reviewer can confirm or fix it.
- **Never copy secrets.** No API keys, tokens, passwords, keystore/signing values, or `.xcconfig` / `local.properties` values. Name the file and key instead (e.g. "`API_KEY` in `Config/Dev.xcconfig`, ask the lead").
- **Never change code.** Source files are read-only, including comments.
- **Edit, don't replace.** If a doc already exists, update it in place and keep content written by humans unless it is provably wrong.

## AI Workflow Rules

- **Log every AI-made change** to `ai.log` in the project root — one line per change point, format: `[YYYY-MM-DD HH:MM:SS] <brief description>`. Create the file if it does not exist; never overwrite existing entries.
- **Ask the user about any unclear decision** before proceeding. "Why" questions the code cannot answer go into the Open Questions table in `docs/STATUS.md`, not into the docs as guesses.
- If the project is iOS and the `edts-ios-guidelines` skill is available, use it to understand the expected architecture, and document deviations from it as gotchas.
