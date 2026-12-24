# Products

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| API-PROD-001 | Get all products | High | Pass |
| API-PROD-002 | POST to the products list is rejected | Medium | Pass |
| API-PROD-003 | DELETE to the products list is rejected | Medium | Pass |

## API-PROD-001

**Get all products**

| Field | Value |
| --- | --- |
| Checklist ref | 1.1 |
| Priority | High |
| Type | positive, schema, data integrity |
| Preconditions | None |
| Method | GET |
| Endpoint | /api/productsList |
| Parameters | None |

**Expected result:** responseCode: 200; "products" array in which each product has a unique numeric id, string values for name, price and brand, and category.usertype.usertype and category.category

**Actual result:** As expected

**Status:** Pass

## API-PROD-002

**POST to the products list is rejected**

| Field | Value |
| --- | --- |
| Checklist ref | 1.2 |
| Priority | Medium |
| Type | negative, method |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/productsList |
| Parameters | None |

**Expected result:** responseCode: 405; message: "This request method is not supported."

**Actual result:** As expected

**Status:** Pass

## API-PROD-003

**DELETE to the products list is rejected**

| Field | Value |
| --- | --- |
| Checklist ref | 1.3 |
| Priority | Medium |
| Type | negative, method |
| Preconditions | None |
| Method | DELETE |
| Endpoint | /api/productsList |
| Parameters | None |

**Expected result:** responseCode: 405; message: "This request method is not supported."

**Actual result:** As expected

**Status:** Pass

# Brands

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| API-BRND-001 | Get all brands | High | Fail |
| API-BRND-002 | PUT to the brands list is rejected | Medium | Pass |
| API-BRND-003 | DELETE to the brands list is rejected | Medium | Pass |

## API-BRND-001

**Get all brands**

| Field | Value |
| --- | --- |
| Checklist ref | 2.1 |
| Priority | High |
| Type | positive, data integrity |
| Preconditions | None |
| Method | GET |
| Endpoint | /api/brandsList |
| Parameters | None |

**Expected result:** responseCode: 200; "brands" array in which each entry has a unique numeric id and a unique brand name

**Actual result:** 34 entries but only 8 distinct brand names; the list repeats a brand once per product.

**Status:** Fail · **Defect:** [API-DEF-001](../defects.md#api-def-001)

## API-BRND-002

**PUT to the brands list is rejected**

| Field | Value |
| --- | --- |
| Checklist ref | 2.2 |
| Priority | Medium |
| Type | negative, method |
| Preconditions | None |
| Method | PUT |
| Endpoint | /api/brandsList |
| Parameters | None |

**Expected result:** responseCode: 405; message: "This request method is not supported."

**Actual result:** As expected

**Status:** Pass

## API-BRND-003

**DELETE to the brands list is rejected**

| Field | Value |
| --- | --- |
| Checklist ref | 2.3 |
| Priority | Medium |
| Type | negative, method |
| Preconditions | None |
| Method | DELETE |
| Endpoint | /api/brandsList |
| Parameters | None |

**Expected result:** responseCode: 405; message: "This request method is not supported."

**Actual result:** As expected

**Status:** Pass

# Search

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| API-SRCH-001 | Search with a valid term | High | Pass |
| API-SRCH-002 | Search with a term that matches nothing | Medium | Pass |
| API-SRCH-003 | Search with an upper-case term | Low | Pass |
| API-SRCH-004 | Search without the search_product parameter | High | Pass |
| API-SRCH-005 | Search with an empty search_product value | Medium | Pass |
| API-SRCH-006 | Search with SQL injection input | Medium | Pass |
| API-SRCH-007 | Search with an XSS payload | Medium | Pass |
| API-SRCH-008 | GET on search product is rejected | Low | Pass |

## API-SRCH-001

**Search with a valid term**

| Field | Value |
| --- | --- |
| Checklist ref | 3.1 |
| Priority | High |
| Type | positive |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/searchProduct |
| Parameters | search_product=top |

**Expected result:** responseCode: 200; "products" array containing only relevant products (name or category matches the search term)

**Actual result:** As expected

**Status:** Pass

## API-SRCH-002

**Search with a term that matches nothing**

| Field | Value |
| --- | --- |
| Checklist ref | 3.2 |
| Priority | Medium |
| Type | negative |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/searchProduct |
| Parameters | search_product=abc |

**Expected result:** responseCode: 200; empty "products" array

**Actual result:** As expected

**Status:** Pass

## API-SRCH-003

**Search with an upper-case term**

| Field | Value |
| --- | --- |
| Checklist ref | 3.3 |
| Priority | Low |
| Type | positive |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/searchProduct |
| Parameters | search_product=TOP |

**Expected result:** responseCode: 200; "products" array containing only relevant products (name or category matches the search term); search is case-insensitive

**Actual result:** As expected

**Status:** Pass

## API-SRCH-004

**Search without the search_product parameter**

| Field | Value |
| --- | --- |
| Checklist ref | 3.4 |
| Priority | High |
| Type | negative |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/searchProduct |
| Parameters | None |

**Expected result:** responseCode: 400; message: "Bad request, search_product parameter is missing in POST request."

**Actual result:** As expected

**Status:** Pass

## API-SRCH-005

**Search with an empty search_product value**

| Field | Value |
| --- | --- |
| Checklist ref | 3.5 |
| Priority | Medium |
| Type | negative, boundary |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/searchProduct |
| Parameters | search_product= |

**Expected result:** No server error; behavior for an empty value is not documented

**Actual result:** All 34 products are returned

**Status:** Pass

## API-SRCH-006

**Search with SQL injection input**

| Field | Value |
| --- | --- |
| Checklist ref | 3.6 |
| Priority | Medium |
| Type | security |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/searchProduct |
| Parameters | search_product=' OR 1=1 -- |

**Expected result:** responseCode: 200; empty "products" array; no server or database error

**Actual result:** As expected

**Status:** Pass

## API-SRCH-007

**Search with an XSS payload**

| Field | Value |
| --- | --- |
| Checklist ref | 3.7 |
| Priority | Medium |
| Type | security |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/searchProduct |
| Parameters | search_product=&lt;script&gt;alert(1)&lt;/script&gt; |

**Expected result:** responseCode: 200; empty "products" array; no server error

**Actual result:** As expected

**Status:** Pass

## API-SRCH-008

**GET on search product is rejected**

| Field | Value |
| --- | --- |
| Checklist ref | 3.8 |
| Priority | Low |
| Type | negative, method |
| Preconditions | None |
| Method | GET |
| Endpoint | /api/searchProduct |
| Parameters | search_product=top |

**Expected result:** responseCode: 405; message: "This request method is not supported."

**Actual result:** As expected

**Status:** Pass

# Registration

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| API-REG-001 | Register with valid data | High | Pass |
| API-REG-002 | Register with a mandatory parameter missing | High | Pass |
| API-REG-003 | Register with an invalid email format | Medium | Fail |
| API-REG-004 | Register with an already registered email | High | Pass |
| API-REG-005 | Register with an empty mandatory field | High | Fail |

## API-REG-001

**Register with valid data**

| Field | Value |
| --- | --- |
| Checklist ref | 4.1 |
| Priority | High |
| Type | positive |
| Preconditions | Email is not registered |
| Method | POST |
| Endpoint | /api/createAccount |
| Parameters | name=name; email=name+&lt;timestamp&gt;@example.com; password=password; firstname=firstname; lastname=lastname; address1=address1; country=United States; state=state; zipcode=zipcode; mobile_number=12345678; city=city |

**Expected result:** responseCode: 201; message: "User created!"; account created

**Actual result:** As expected

**Status:** Pass

## API-REG-002

**Register with a mandatory parameter missing**

| Field | Value |
| --- | --- |
| Checklist ref | 4.2 |
| Priority | High |
| Type | negative |
| Preconditions | Email is not registered |
| Method | POST |
| Endpoint | /api/createAccount |
| Parameters | name=name; email=name+&lt;timestamp&gt;@example.com; password=password; firstname=firstname; lastname=lastname; address1=address1; country=United States; state=state; zipcode=zipcode; mobile_number=12345678; city=city (omit one parameter per run) |

**Expected result:** responseCode: 400; message names the missing parameter

**Actual result:** responseCode: 400; message names the missing parameter, for example "Bad request, name parameter is missing in POST request."

**Status:** Pass

## API-REG-003

**Register with an invalid email format**

| Field | Value |
| --- | --- |
| Checklist ref | 4.3 |
| Priority | Medium |
| Type | negative |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/createAccount |
| Parameters | email (one per run): name&lt;timestamp&gt;, name&lt;timestamp&gt;@, name&lt;timestamp&gt;.com; all other parameters as in API-REG-001 |

**Expected result:** responseCode: 400; account is not created

**Actual result:** No email format validation; responseCode: 201; message: "User created!"

**Status:** Fail · **Defect:** [API-DEF-002](../defects.md#api-def-002)

## API-REG-004

**Register with an already registered email**

| Field | Value |
| --- | --- |
| Checklist ref | 4.4 |
| Priority | High |
| Type | negative |
| Preconditions | Email is registered (API-REG-001) |
| Method | POST |
| Endpoint | /api/createAccount |
| Parameters | email=&lt;registered email from API-REG-001&gt;; all other parameters as in API-REG-001 |

**Expected result:** Account is not created; a clear duplicate-email message and a 4xx responseCode are returned

**Actual result:** responseCode: 400; message: "Email already exists!"

**Status:** Pass

## API-REG-005

**Register with an empty mandatory field**

| Field | Value |
| --- | --- |
| Checklist ref | 4.5 |
| Priority | High |
| Type | negative |
| Preconditions | Email is not registered |
| Method | POST |
| Endpoint | /api/createAccount |
| Parameters | name=name; email=name+&lt;timestamp&gt;@example.com; password=password; firstname=firstname; lastname=lastname; address1=address1; country=United States; state=state; zipcode=zipcode; mobile_number=12345678; city=city (leave one value empty per run) |

**Expected result:** Account is not created; a clear message and a 4xx responseCode are returned

**Actual result:** Accounts are created with empty values, including an empty password; responseCode: 201; message: "User created!". Only an empty email was rejected; responseCode: 400; message: "Email already exists!"

**Status:** Fail · **Defect:** [API-DEF-003](../defects.md#api-def-003)

# Login

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| API-LOG-001 | Log in with valid credentials | High | Pass |
| API-LOG-002 | Log in with an unregistered email | High | Pass |
| API-LOG-003 | Log in with a wrong password | High | Pass |
| API-LOG-004 | Log in with an empty email | Medium | Pass |
| API-LOG-005 | Log in with an empty password | Medium | Pass |
| API-LOG-006 | Log in without the email parameter | High | Pass |
| API-LOG-007 | Log in without the password parameter | High | Pass |
| API-LOG-008 | DELETE on verify login is rejected | High | Pass |

## API-LOG-001

**Log in with valid credentials**

| Field | Value |
| --- | --- |
| Checklist ref | 5.1 |
| Priority | High |
| Type | positive |
| Preconditions | Account exists (API-REG-001) |
| Method | POST |
| Endpoint | /api/verifyLogin |
| Parameters | email=&lt;registered email from API-REG-001&gt;; password=password |

**Expected result:** responseCode: 200; message: "User exists!"

**Actual result:** As expected

**Status:** Pass

## API-LOG-002

**Log in with an unregistered email**

| Field | Value |
| --- | --- |
| Checklist ref | 5.2 |
| Priority | High |
| Type | negative |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/verifyLogin |
| Parameters | email=&lt;unregistered email&gt;; password=password |

**Expected result:** responseCode: 404; message: "User not found!"

**Actual result:** As expected

**Status:** Pass

## API-LOG-003

**Log in with a wrong password**

| Field | Value |
| --- | --- |
| Checklist ref | 5.3 |
| Priority | High |
| Type | negative |
| Preconditions | Account exists (API-REG-001) |
| Method | POST |
| Endpoint | /api/verifyLogin |
| Parameters | email=&lt;registered email from API-REG-001&gt;; password=wrong_password |

**Expected result:** responseCode: 404; message: "User not found!"; the response does not reveal whether the email is registered

**Actual result:** As expected

**Status:** Pass

## API-LOG-004

**Log in with an empty email**

| Field | Value |
| --- | --- |
| Checklist ref | 5.4 |
| Priority | Medium |
| Type | negative |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/verifyLogin |
| Parameters | email=; password=password |

**Expected result:** responseCode: 404; message: "User not found!"

**Actual result:** As expected

**Status:** Pass

## API-LOG-005

**Log in with an empty password**

| Field | Value |
| --- | --- |
| Checklist ref | 5.5 |
| Priority | Medium |
| Type | negative |
| Preconditions | Account exists (API-REG-001) |
| Method | POST |
| Endpoint | /api/verifyLogin |
| Parameters | email=&lt;registered email from API-REG-001&gt;; password= |

**Expected result:** Login is refused with a 4xx responseCode and a clear message

**Actual result:** responseCode: 404; message: "User not found!"

**Status:** Pass

## API-LOG-006

**Log in without the email parameter**

| Field | Value |
| --- | --- |
| Checklist ref | 5.6 |
| Priority | High |
| Type | negative |
| Preconditions | None |
| Method | POST |
| Endpoint | /api/verifyLogin |
| Parameters | password=password |

**Expected result:** responseCode: 400; message: "Bad request, email or password parameter is missing in POST request."

**Actual result:** As expected

**Status:** Pass

## API-LOG-007

**Log in without the password parameter**

| Field | Value |
| --- | --- |
| Checklist ref | 5.7 |
| Priority | High |
| Type | negative |
| Preconditions | Account exists (API-REG-001) |
| Method | POST |
| Endpoint | /api/verifyLogin |
| Parameters | email=&lt;registered email from API-REG-001&gt; |

**Expected result:** responseCode: 400; message: "Bad request, email or password parameter is missing in POST request."

**Actual result:** As expected

**Status:** Pass

## API-LOG-008

**DELETE on verify login is rejected**

| Field | Value |
| --- | --- |
| Checklist ref | 5.8 |
| Priority | High |
| Type | negative |
| Preconditions | Account exists (API-REG-001) |
| Method | DELETE |
| Endpoint | /api/verifyLogin |
| Parameters | email=&lt;registered email from API-REG-001&gt;; password=password |

**Expected result:** responseCode: 405; message: "This request method is not supported."

**Actual result:** As expected

**Status:** Pass

# User account

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| API-ACC-001 | Get account details by email | Medium | Pass |
| API-ACC-002 | Get account details for an unregistered email | Medium | Pass |
| API-ACC-003 | Get account details without the email parameter | Medium | Pass |
| API-ACC-004 | Account details require authentication | High | Fail |
| API-ACC-005 | Update a user account | Medium | Pass |
| API-ACC-006 | Update with an unregistered email | Medium | Pass |
| API-ACC-007 | Update with a wrong password | Medium | Pass |
| API-ACC-008 | Delete an account with a wrong password | High | Pass |
| API-ACC-009 | Delete a user account | High | Pass |
| API-ACC-010 | Delete an unregistered account | Low | Pass |

## API-ACC-001

**Get account details by email**

| Field | Value |
| --- | --- |
| Checklist ref | 6.1 |
| Priority | Medium |
| Type | positive |
| Preconditions | Account exists; run before API-ACC-004 |
| Method | GET |
| Endpoint | /api/getUserDetailByEmail |
| Parameters | email=&lt;registered email from API-REG-001&gt; |

**Expected result:** responseCode: 200; user details match the registration data; password is not returned

**Actual result:** As expected

**Status:** Pass

## API-ACC-002

**Get account details for an unregistered email**

| Field | Value |
| --- | --- |
| Checklist ref | 6.2 |
| Priority | Medium |
| Type | negative |
| Preconditions | None |
| Method | GET |
| Endpoint | /api/getUserDetailByEmail |
| Parameters | email=&lt;unregistered email&gt; |

**Expected result:** responseCode: 404; message: "Account not found with this email, try another email!"

**Actual result:** As expected

**Status:** Pass

## API-ACC-003

**Get account details without the email parameter**

| Field | Value |
| --- | --- |
| Checklist ref | 6.3 |
| Priority | Medium |
| Type | negative |
| Preconditions | None |
| Method | GET |
| Endpoint | /api/getUserDetailByEmail |
| Parameters | None |

**Expected result:** responseCode: 400; message: "Bad request, email parameter is missing in GET request."

**Actual result:** As expected

**Status:** Pass

## API-ACC-004

**Account details require authentication**

| Field | Value |
| --- | --- |
| Checklist ref | 6.4 |
| Priority | High |
| Type | negative, security |
| Preconditions | Your own test account exists |
| Method | GET |
| Endpoint | /api/getUserDetailByEmail |
| Parameters | email=&lt;registered email from API-REG-001&gt;; no password or token |

**Expected result:** Personal details are not returned without authentication

**Actual result:** responseCode: 200; user details returned

**Status:** Fail · **Defect:** [API-DEF-004](../defects.md#api-def-004)

## API-ACC-005

**Update a user account**

| Field | Value |
| --- | --- |
| Checklist ref | 6.5 |
| Priority | Medium |
| Type | positive |
| Preconditions | Account exists |
| Method | PUT |
| Endpoint | /api/updateAccount |
| Parameters | name=new_name; email=&lt;registered email from API-REG-001&gt;; password=password; firstname=new_firstname; lastname=new_lastname; address1=new_address1; country=Canada; state=new_state; zipcode=new_zipcode; mobile_number=87654321; city=new_city |

**Expected result:** responseCode: 200; message: "User updated!". Then GET /api/getUserDetailByEmail returns the new values

**Actual result:** As expected

**Status:** Pass

## API-ACC-006

**Update with an unregistered email**

| Field | Value |
| --- | --- |
| Checklist ref | 6.6 |
| Priority | Medium |
| Type | negative |
| Preconditions | None |
| Method | PUT |
| Endpoint | /api/updateAccount |
| Parameters | name=new_name; email=&lt;unregistered email&gt;; password=password; firstname=new_firstname; lastname=new_lastname; address1=new_address1; country=Canada; state=new_state; zipcode=new_zipcode; mobile_number=87654321; city=new_city |

**Expected result:** responseCode: 404; message: "Account not found!"

**Actual result:** As expected

**Status:** Pass

## API-ACC-007

**Update with a wrong password**

| Field | Value |
| --- | --- |
| Checklist ref | 6.7 |
| Priority | Medium |
| Type | negative |
| Preconditions | Account exists |
| Method | PUT |
| Endpoint | /api/updateAccount |
| Parameters | name=new_name; email=&lt;registered email from API-REG-001&gt;; password=wrong_password; firstname=new_firstname; lastname=new_lastname; address1=new_address1; country=Canada; state=new_state; zipcode=new_zipcode; mobile_number=87654321; city=new_city |

**Expected result:** responseCode: 404; message: "Account not found!"

**Actual result:** As expected

**Status:** Pass

## API-ACC-008

**Delete an account with a wrong password**

| Field | Value |
| --- | --- |
| Checklist ref | 6.8 |
| Priority | High |
| Type | negative |
| Preconditions | Account exists |
| Method | DELETE |
| Endpoint | /api/deleteAccount |
| Parameters | email=&lt;registered email from API-REG-001&gt;; password=wrong_password |

**Expected result:** responseCode: 404; message: "Account not found!"

**Actual result:** As expected

**Status:** Pass

## API-ACC-009

**Delete a user account**

| Field | Value |
| --- | --- |
| Checklist ref | 6.9 |
| Priority | High |
| Type | positive |
| Preconditions | Account exists; run after all other cases that use it, including API-ACC-010 |
| Method | DELETE |
| Endpoint | /api/deleteAccount |
| Parameters | email=&lt;registered email from API-REG-001&gt;; password=password |

**Expected result:** responseCode: 200; message: "Account deleted!". Then POST /api/verifyLogin with the same credentials returns responseCode: 404

**Actual result:** As expected

**Status:** Pass

## API-ACC-010

**Delete an unregistered account**

| Field | Value |
| --- | --- |
| Checklist ref | 6.10 |
| Priority | Low |
| Type | negative |
| Preconditions | None |
| Method | DELETE |
| Endpoint | /api/deleteAccount |
| Parameters | email=&lt;unregistered email&gt;; password=password |

**Expected result:** responseCode: 404; message: "Account not found!"

**Actual result:** As expected

**Status:** Pass

# Cross-cutting

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| API-GEN-001 | JSON responses declare a JSON content type | Medium | Fail |
| API-GEN-003 | API is served only over HTTPS | High | Fail |
| API-GEN-004 | Response time of read endpoints | Medium | Pass |

## API-GEN-001

**JSON responses declare a JSON content type**

| Field | Value |
| --- | --- |
| Checklist ref | 7.1 |
| Priority | Medium |
| Type | headers |
| Preconditions | None |
| Method | GET |
| Endpoint | /api/productsList |
| Parameters | None (repeat for other endpoints) |

**Expected result:** Content-Type: application/json

**Actual result:** Content-Type: text/html; charset=utf-8 on every endpoint tested

**Status:** Fail · **Defect:** [API-DEF-005](../defects.md#api-def-005)

## API-GEN-003

**API is served only over HTTPS**

| Field | Value |
| --- | --- |
| Checklist ref | 7.2 |
| Priority | High |
| Type | security |
| Preconditions | None |
| Method | GET |
| Endpoint | http://automationexercise.com/api/productsList |
| Parameters | None |

**Expected result:** Redirect (301 or 308) to https://, and a Strict-Transport-Security header on HTTPS responses

**Actual result:** Plain HTTP returns 200 with data and no redirect; no HSTS header

**Status:** Fail · **Defect:** [API-DEF-006](../defects.md#api-def-006)

## API-GEN-004

**Response time of read endpoints**

| Field | Value |
| --- | --- |
| Checklist ref | 7.3 |
| Priority | Medium |
| Type | performance (indicative) |
| Preconditions | Home broadband connection |
| Method | GET, POST |
| Endpoint | /api/productsList, /api/brandsList, /api/searchProduct |
| Parameters | search_product=top |

**Expected result:** Under 2 seconds per call from a home broadband connection (own assumption, indicative only)

**Actual result:** 0.3 to 0.4 seconds on average per call

**Status:** Pass
