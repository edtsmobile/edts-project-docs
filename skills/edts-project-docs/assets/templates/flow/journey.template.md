<!--
Option: flow/journey — a user journey that is mostly screens and choices (onboarding, registration, first scan), shared by every app and SDK of the product.
Writes to edts-mobile-docs: docs/<product>/journeys/<flow>.md. Every step must match screens and behavior verified in code.
Leave client code paths and module links to app repo docs; mark client-specific steps or branches inline with `Android:` / `iOS:` (or `Android app:`, `iOS app:`, `Android SDK:`, `iOS SDK:` when the product has an app and an SDK). Remove this comment.
-->
# <Journey Name>

<One sentence: who starts this journey, from where, and what they end with.>

**Product:** `<product>` · **Entry points:** <app launch / tab / deep link / push>

## Map

```mermaid
flowchart LR
    A[<Screen>] -->|<action>| B[<Screen>]
    B -->|<success>| C[<Screen>]
    B -->|<failure>| D[<Screen or message>]
```

## Steps

| # | Screen | User does | App does |
| --- | --- | --- | --- |
| 1 | <Screen> | <tap / type / scan> | <validates, calls API, saves; mark `Android:` / `iOS:` if different> |

## Branches & Exits

| Condition | Goes to |
| --- | --- |
| <e.g. account already exists> | <Screen / message; mark `Android:` / `iOS:` if different> |

## Gotchas

- <Steps that can be skipped, back-navigation traps, data kept between steps. If client-specific, mark `Android:` / `iOS:`, or `Android app:` / `Android SDK:` … when the product has an app and an SDK.>

## Related

- Services: [<service>](../services/<service>.md)
