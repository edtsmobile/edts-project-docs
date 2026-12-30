<!--
Option: service/rest — the app's own backend API, shared by every app and SDK of the product, one doc per backend service or API domain.
Writes to edts-mobile-docs: docs/<product>/services/<service>.md. Replace every <placeholder>.
Keep this doc focused on the API contract; leave client class names and file paths to app repo module docs. Mark client-specific behavior inline with `Android:` / `iOS:` (or `Android app:`, `iOS app:`, `Android SDK:`, `iOS SDK:` when the product has an app and an SDK). Never copy hostnames, keys, or tokens; name the config key instead. Remove this comment.
-->
# <Service or Domain Name>

<One or two sentences: which backend service or API domain this covers (orders, points, auth) and what the apps use it for.>

**Product:** `<product>` · **Base URL config:** `<config key, e.g. Android: BASE_URL / iOS: HOST_URL>`

## Endpoints

| Name | Method | Path | Request | Response |
| --- | --- | --- | --- | --- |
| <short name> | `GET` | `<literal path, e.g. /v1/orders/{id}>` | <query params / JSON body summary> | <JSON payload summary> |

## Headers & Auth

| Header | Value | Notes |
| --- | --- | --- |
| `<Header>` | <what it contains, never a real value> | <when sent; mark `Android:` / `iOS:` if different> |

## Response Handling

**Success rule:** <e.g. HTTP 200 and body `status == "00"`>

| Condition | Behaviour |
| --- | --- |
| <HTTP 401> | <refresh token, retry; mark `Android:` / `iOS:` if different> |
| <non-200 with message> | <show message> |
| <no data / decode error> | <what happens> |

## Endpoint Details

<Only for endpoints with non-obvious fields. Repeat per endpoint.>

### <Endpoint name>

| Field | In | Type | Notes |
| --- | --- | --- | --- |
| `<field>` | <body / query / response> | `<Type>` | <meaning, allowed values, units> |

## Caching & Retries

- <Local copies, sync rules, retry or polling behaviour. Mark `Android:` / `iOS:` if different. "None" if none.>

## Gotchas

- **<Short trap name>.** <What goes wrong and what to do instead. If client-specific, mark `Android:` / `iOS:`, or `Android app:` / `Android SDK:` … when the product has an app and an SDK.>

## Related

- Journeys: [<journey>](../journeys/<flow>.md)
- Services: [<service>](<other-service>.md)
