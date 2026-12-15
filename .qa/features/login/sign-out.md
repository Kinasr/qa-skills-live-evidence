---
type: scenario
key: sign-out
feature: login
---

# Sign-out and session token invalidation

### tc_d1xhm43c Signed-in user signs out from menu and lands on login page

```yaml
priority: P0
verifies:
  - rule_ms86rvvz
  - rule_sc4d7d4w
requires:
  - rule_dzzz53wz
automates:
  - aut_t434ff
```

As User, sign out via the user menu in the navigation bar and verify landing on the login page.

**Preconditions.**

- A registered User is signed in and viewing a page displaying the menu under their name.

**Steps.**

1. Open the menu under the user's name.
2. Select sign out from the menu.

**Expected result.**

Sign-out succeeds and the user lands on the login page.

### tc_amxer00w Signing out without valid token is refused as unauthorized

```yaml
priority: P1
verifies:
  - rule_jazw5smj
automates:
  - aut_gyg8d1
```

As an unauthenticated user, attempt sign-out with a missing or invalid token and verify unauthorized refusal.

**Preconditions.**

- No valid bearer token is presented.

**Steps.**

1. Request sign-out with no Authorization token.
2. Request sign-out with a malformed or made-up token.

**Expected result.**

Both sign-out requests are refused as unauthorized (HTTP 401).

### tc_9v4sdn5v Sign-out invalidates only current session token while sibling session stays active

```yaml
priority: P1
verifies:
  - rule_1bh3ga74
  - rule_30kafq5p
requires:
  - rule_dzzz53wz
  - rule_ms86rvvz
automates:
  - aut_v0v7t4
```

As User, sign out from one of two active sessions and verify only that session's token is invalidated.

**Preconditions.**

- A dedicated registered User has two active signed-in sessions, A and B, each with its own bearer token.

**Steps.**

1. Sign out of session A using session A's token.
2. Attempt to use session A's token again to sign out.
3. Use session B's token to verify session B remains signed in by signing out of session B.

**Expected result.**

Signing out of session A succeeds, reusing session A's token is refused as unauthorized, and session B's token remains accepted until signed out.
