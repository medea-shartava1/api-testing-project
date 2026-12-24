# Automation Exercise: API testing project

A junior QA portfolio project. I manually tested the public practice API of [Automation Exercise](https://automationexercise.com/), documented in its [API list](https://automationexercise.com/api_list).

## What I tested

Products, brands, search, registration, login and user accounts, plus basic security, header and response time checks.

## Results (December 2026)

| Item | Count |
| --- | --- |
| Test cases | 40 (34 passed, 6 failed) |
| Defects | 6 |
| Observations | 3 |

## Main findings

- Account details are returned to anyone who knows the email, without authentication (API-DEF-004, Major).
- Registration accepts invalid email formats and empty mandatory fields (API-DEF-002, API-DEF-003).
- The API is available over plain HTTP (API-DEF-006).

The API returns HTTP status 200 even for errors and puts the real code in the JSON `responseCode`. The documentation does not say which one it means, so I logged this as an observation (API-OBS-001) rather than a defect.

## Contents

| Path | Contents |
| --- | --- |
| [test-cases](test-cases/) | Test cases in markdown, excel and csv (importable into TestRail and Xray |
| [defects](defects/) | Defects and observations in markdown, excel and csv (importable into Jira) |

## Tools

Postman and Excel.

## Author

Medea Shartava
