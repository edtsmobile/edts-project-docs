# Self-Review Checklist & Final Report

Run this checklist before telling the user you are done.

## Accuracy

- Every file path in the docs exists (`ls` or `test -e` each one).
- Every command was run, or is marked `> [!NOTE] Unverified:`.
- Every type, module, scheme, and flavor name matches the code exactly.
- Every arrow in a mermaid diagram corresponds to a call or dependency you found.

## Safety

- No secrets, tokens, keys, passwords, signing values, or private hostnames copied into docs. **Run this check before any `gh api` write call** so sensitive data is never pushed to `edtsmobile/edts-mobile-docs`.
- `git diff --stat` lists no source files (`.swift`, `.kt`, `.java`, build files).
- No existing human-written docs deleted. Moved content is linked from its old location.

## Fitness

- `AGENTS.md` is 150 lines or fewer (`wc -l AGENTS.md`) and includes `Product: <product>`.
- `CLAUDE.md` starts with `@AGENTS.md`.
- Every local doc in `docs/` is listed in `docs/README.md`, every shared doc written or touched is listed under **Shared docs** in `docs/README.md` (by GitHub URL) and in `<edts-mobile-docs>/docs/<product>/README.md`, and `AGENTS.md` links to `docs/README.md`.
- If the project has `book.toml`, `docs/SUMMARY.md` lists the same local docs as the index (omitting external **Shared docs** URLs).
- No generic advice, no empty or "N/A" sections, no duplicated content between files.
- Mermaid blocks use the ` ```mermaid ` fence and valid syntax.
- Every local module, SDK service, and sequence flow doc sits in its variant folder (`docs/<type>/<variant>/`), every shared `service/rest` and `flow/journey` sits in `edts-mobile-docs/docs/<product>/<services|journeys>/`, and each path matches its row's **Type** in `docs/STATUS.md`.
- **Shared docs check:** no second copy was created in `edts-mobile-docs` (checked existing files first); no new `docs/services/rest/` or `docs/flows/journey/` files were written in the app repo (existing ones were merged and replaced with links); shared docs contain no client-only file paths or broken relative `../../modules/` links, and client differences are marked `Android:` / `iOS:` (or `Android app:`, `iOS app:`, `Android SDK:`, `iOS SDK:` when the product has an app and an SDK).

## Status File

- `docs/STATUS.md` exists and the rows for this run's work are updated (status, owner, notes).
- New questions are in Open Questions with a `From` task ID.
- Newly discovered work is appended as `todo` rows.
- No rows were reordered, renumbered, or deleted.

## Final Report

End every run with this report in chat:

```
## Tasks
- D01 AGENTS.md → done
- D02 docs/ARCHITECTURE.md → done
- D07 docs/modules/feature/cart.md → blocked (Q01)

## Docs updated (app repo)
- AGENTS.md (created, 112 lines)
- docs/ARCHITECTURE.md (created)
- docs/modules/feature/cart.md (updated: Data, Gotchas)

## Shared docs (edts-mobile-docs — separate PR)
- Draft PR: https://github.com/edtsmobile/edts-mobile-docs/pull/<N> (or "local clone updated — ready for PR")
- docs/<product>/README.md (updated)
- docs/<product>/services/orders.md (updated)
- docs/<product>/journeys/checkout.md (created)
(omit this section if no shared docs were changed)

## Unverified
- `./gradlew :app:assembleStagingDebug` — not run, needs local.properties

## Open questions (added to docs/STATUS.md)
- Q01 Why is `CartStore` a singleton?
- Q02 Is `LegacyPaymentModule` still used in production?

## Book
To read it as a book, run `/edts-book-docs`.   (only if the project has book.toml)

## Suggested next step
Next todo rows: D08 feature-checkout, D09 feature-profile
Doc comments in source: use edts-code-docs (C rows)
```

The open questions are the most valuable part of the report. They are the "why" knowledge that only the team has. Ask the user to answer them in the Answer column of `docs/STATUS.md` so the docs can be completed.
