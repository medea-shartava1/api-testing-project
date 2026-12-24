# Defects and observations

| ID | Title | Type | Severity | Priority |
| --- | --- | --- | --- | --- |
| API-DEF-001 | Brands list repeats brand names | Defect | Minor | Medium |
| API-DEF-002 | Registration accepts invalid email formats | Defect | Minor | Medium |
| API-DEF-003 | Registration accepts empty mandatory fields | Defect | Minor | Medium |
| API-DEF-004 | Account details are returned without authentication | Defect | Major | High |
| API-DEF-005 | JSON responses are declared as text/html | Defect | Minor | Low |
| API-DEF-006 | API is available over plain HTTP | Defect | Minor | Medium |
| API-OBS-001 | Errors are returned with HTTP status 200 | Observation | N/A | Medium |
| API-OBS-002 | Empty search returns all products | Observation | N/A | Low |
| API-OBS-003 | Empty login values are treated as unknown user | Observation | N/A | Low |

## API-DEF-001

**Brands list repeats brand names**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Medium |
| Status | New |

**Found in:** [API-BRND-001](/test-cases/test-cases.md#api-brnd-001)

The list has 34 entries but only 8 distinct brand names; a brand is repeated once per product.

## API-DEF-002

**Registration accepts invalid email formats**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Medium |
| Status | New |

**Found in:** [API-REG-003](/test-cases/test-cases.md#api-reg-003)

Accounts are created with emails such as name&lt;timestamp&gt;, name&lt;timestamp&gt;@, name&lt;timestamp&gt;.com; no email format validation.

## API-DEF-003

**Registration accepts empty mandatory fields**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Medium |
| Status | New |

**Found in:** [API-REG-005](/test-cases/test-cases.md#api-reg-005)

Accounts are created with empty mandatory values, including an empty password. An empty email is rejected only with 400 "Email already exists!", not with a validation message.

## API-DEF-004

**Account details are returned without authentication**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Major |
| Priority | High |
| Status | New |

**Found in:** [API-ACC-004](/test-cases/test-cases.md#api-acc-004)

GET /api/getUserDetailByEmail returns a user's account details to anyone who knows the email. No password or token is required.

## API-DEF-005

**JSON responses are declared as text/html**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Low |
| Status | New |

**Found in:** [API-GEN-001](/test-cases/test-cases.md#api-gen-001)

Content-Type is text/html; charset=utf-8 although the body is JSON.

## API-DEF-006

**API is available over plain HTTP**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Medium |
| Status | New |

**Found in:** [API-GEN-003](/test-cases/test-cases.md#api-gen-003)

HTTP requests are answered without a redirect, and no HSTS header is sent.

## API-OBS-001

**Errors are returned with HTTP status 200**

| Field | Value |
| --- | --- |
| Type | Observation |
| Severity | N/A |
| Priority | Medium |
| Status | New |

**Found in:** Negative cases with a 4xx responseCode

The HTTP status is 200 while the JSON body carries 400, 404 or 405. Clients and monitoring tools that read only the HTTP status treat these errors as success.

## API-OBS-002

**Empty search returns all products**

| Field | Value |
| --- | --- |
| Type | Observation |
| Severity | N/A |
| Priority | Low |
| Status | New |

**Found in:** [API-SRCH-005](/test-cases/test-cases.md#api-srch-005)

Behavior for an empty search term is not documented.

## API-OBS-003

**Empty login values are treated as unknown user**

| Field | Value |
| --- | --- |
| Type | Observation |
| Severity | N/A |
| Priority | Low |
| Status | New |

**Found in:** [API-LOG-004](/test-cases/test-cases.md#api-log-004), [API-LOG-005](/test-cases/test-cases.md#api-log-005)

An empty email or password returns 404 "User not found!" instead of a validation message.
