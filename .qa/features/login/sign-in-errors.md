---
type: scenario
key: sign-in-errors
feature: login
---

# Sign-in validation and enumeration protection

### tc_kkvq91bq Sign-in is refused when email or password is missing

```yaml
priority: P2
verifies:
  - rule_rj30z896
requires:
  - rule_dzzz53wz
automates:
  - aut_0t1d34
```

As an unauthenticated user, submit sign-in requests with missing email or password fields and verify rejection.

**Preconditions.**

- A registered user account exists with a known email address and password.
- The user is not signed in.

**Steps.**

1. Submit sign-in with an empty email address and the registered user's password.
2. Submit sign-in with the registered user's email address and an empty password.
3. Submit sign-in with both email address and password empty.

**Expected result.**

All three submissions are rejected without signing the user in and no access token is issued.

### tc_mkefzd55 Sign-in rejects malformed email address with message

```yaml
priority: P2
verifies:
  - rule_5wsb8xtc
```

As an unauthenticated user, submit sign-in with a malformed email address and verify the validation message.

**Preconditions.**

- The user is not signed in and is on the login page.

**Steps.**

1. Submit sign-in with an email address missing a domain part and any password.

**Expected result.**

The submission is rejected with a validation message about the email address, and the user is not signed in.

### tc_8y3scbfb Wrong password and unknown email produce the same generic error

```yaml
priority: P1
verifies:
  - rule_9g9bdtyh
requires:
  - rule_dzzz53wz
automates:
  - aut_h6179m
```

As an unauthenticated user, compare sign-in failures for a wrong password and an unregistered email to ensure no account enumeration.

**Preconditions.**

- A registered user account exists with a known email address and password.
- An email address that is well formed and not registered.
- The user is not signed in.

**Steps.**

1. Submit sign-in with the registered email and a wrong password, and record the error response.
2. Submit sign-in with the unregistered email and any password, and record the error response.
3. Compare both error responses.

**Expected result.**

Both submissions are rejected, no user is signed in, and the error payloads are identical generic errors revealing nothing about email registration.
