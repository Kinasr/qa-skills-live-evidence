---
type: scenario
key: sign-in
feature: login
---

# Sign-in journeys and token contract

### tc_echzqdsm Registered User signs in and lands on account overview

```yaml
priority: P0
verifies:
  - rule_dzzz53wz
  - rule_wvnr97as
```

As User, sign in with valid credentials and verify landing on the account overview page.

**Preconditions.**

- A registered User account exists with a known email address and password.
- The visitor is signed out and on the login page.

**Steps.**

1. Enter the User account's email address and password.
2. Submit the sign-in form.

**Expected result.**

The sign-in succeeds, the User is signed in, and the browser lands on the User's account overview ("My account").

### tc_vwq64t4m Registered Admin signs in and lands on admin dashboard

```yaml
priority: P0
verifies:
  - rule_dzzz53wz
  - rule_3cvryth1
```

As Admin, sign in with valid credentials and verify landing on the admin dashboard.

**Preconditions.**

- A registered Admin account exists with a known email address and password.
- The visitor is signed out and on the login page.

**Steps.**

1. Enter the Admin account's email address and password.
2. Submit the sign-in form.

**Expected result.**

The sign-in succeeds, the Admin is signed in, and the browser lands on the admin dashboard rather than the customer account overview.

### tc_n21hzm2b Successful sign-in API response includes Bearer token and lifetime

```yaml
priority: P1
verifies:
  - rule_6btafvhh
  - rule_dzzz53wz
```

As User, submit a sign-in API request and verify the returned token structure.

**Preconditions.**

- A registered User account exists with a known email address and password.

**Steps.**

1. Send a `POST /users/login` request with the account's email address and password.
2. Inspect the JSON response fields.

**Expected result.**

The request succeeds and the response body contains a non-empty `access_token`, `token_type` equal to `Bearer`, and an `expires_in` lifetime value.
