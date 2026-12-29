<!--
Template for docs/README.md — the docs index. GitHub, GitLab and Bitbucket show it automatically when someone opens the docs/ folder.
List only docs that exist; planned docs stay in STATUS.md. Keep each "Covers" cell to one line.
Remove sections and variant tables with no docs yet. Remove this comment.
-->
# <App Name> Docs

Start with `AGENTS.md` in the project root for build steps, configuration, and gotchas. Planned docs and open questions are in [STATUS.md](STATUS.md).

## Overview

| Doc | Covers |
| --- | --- |
| [Architecture](ARCHITECTURE.md) | <one line: pattern, layers, module map> |
| [Status](STATUS.md) | Documentation tasks and open questions |

## Modules

### Feature — screen areas

| Doc | Covers |
| --- | --- |
| [<Area>](modules/feature/<area>.md) | <one line> |

### Core — shared code

| Doc | Covers |
| --- | --- |
| [<Module>](modules/core/<module>.md) | <one line> |

## Services

### SDK

| Doc | Covers |
| --- | --- |
| [<SDK>](services/sdk/<sdk>.md) | <one line: what the app uses it for> |

## Flows

### Sequence — code calls across layers

| Doc | Covers |
| --- | --- |
| [<Flow>](flows/sequence/<flow>.md) | <one line: trigger → outcome> |

## Shared docs

Docs shared by every app and SDK of this product live in [`edtsmobile/edts-mobile-docs`](https://github.com/edtsmobile/edts-mobile-docs/tree/main/docs/<product>).

### Services (REST)

| Doc | Covers |
| --- | --- |
| [<ServiceName>](https://github.com/edtsmobile/edts-mobile-docs/blob/main/docs/<product>/services/<service>.md) | <one line: domain + main endpoints> |

### Journeys

| Doc | Covers |
| --- | --- |
| [<Journey>](https://github.com/edtsmobile/edts-mobile-docs/blob/main/docs/<product>/journeys/<flow>.md) | <one line: who, from where, ends with> |
