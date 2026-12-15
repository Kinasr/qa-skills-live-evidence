---
type: scenario
key: password-reset
feature: login
---

# Password reset request and email privacy

### tc_38cdgs0y Password reset refuses missing or malformed email

```yaml
priority: P2
verifies:
  - rule_x35d9btx
  - rule_7w5a36ma
automates:
  - aut_434y82
```

As an unauthenticated user, submit password reset requests with empty and malformed emails and verify validation errors.

**Preconditions.**

- The visitor is not signed in and the password reset endpoint or page is open.

**Steps.**

1. Request a password reset with an empty email address.
2. Request a password reset with a malformed email address.

**Expected result.**

Both requests are rejected with an email validation error and no password reset is carried out.

### tc_8tqwxf5a Password reset updates dedicated account password to welcome02 without sending email

```yaml
priority: P1
verifies:
  - rule_21c7v4vv
  - rule_64t5bkex
  - rule_423k0gnb
requires:
  - rule_9g9bdtyh
  - rule_dzzz53wz
```

As User, request a password reset on a dedicated account and verify the password changes to welcome02 with no email sent.

**Preconditions.**

- A dedicated registered User account used only for this case, whose current password is not `welcome02`.
- The user is not signed in and the password reset page is open.

**Steps.**

1. Request a password reset for the dedicated account's email address.
2. Observe the confirmation message and confirm no email is sent.
3. Attempt to sign in with the dedicated account's old password.
4. Sign in with the dedicated account's email and `welcome02`.

**Expected result.**

A success message is shown, no email is sent, the old password is rejected with the generic sign-in error, and `welcome02` signs in.

### tc_80qdetpy Password reset for unregistered email returns same success message

```yaml
priority: P1
verifies:
  - rule_wrvw1jt1
requires:
  - rule_64t5bkex
```

As an unauthenticated user, compare the password reset response for a registered email and an unregistered email.

**Preconditions.**

- A dedicated registered account whose password may be reset.
- A well-formed unregistered email address.
- The visitor is not signed in and the password reset page is open.

**Steps.**

1. Request a password reset for the dedicated registered account and note the message shown.
2. Request a password reset for the unregistered email address and note the message shown.

**Expected result.**

Both requests display the same success message without revealing whether the email is registered.

### tc_enpmxy3k Signed-in user can open password reset page

```yaml
priority: P2
verifies:
  - rule_3vvsgg1f
requires:
  - rule_dzzz53wz
automates:
  - aut_e7yhjy
```

As User, open the password reset page while signed in and verify the form is accessible.

**Preconditions.**

- A registered User is signed in.

**Steps.**

1. Navigate to the forgot-password page.

**Expected result.**

The password reset page opens with its request form visible and does not redirect away.
