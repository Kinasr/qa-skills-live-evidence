---
type: scenario
key: login-page
feature: login
---

# Login page UI controls and signed-in behavior

### tc_1z0vkyhm Login password masking toggle and registration or reset links work

```yaml
priority: P3
verifies:
  - rule_6pdkremj
  - rule_ntg5p72w
  - rule_3nd2f9wm
  - rule_xqdygtnr
automates:
  - aut_yrzcdm
```

As an unauthenticated user, verify the password field masking toggle and navigation links on the login page.

**Preconditions.**

- No user is signed in and the login page is open.

**Steps.**

1. Enter a password and confirm it is masked by default.
2. Activate the show/hide control to reveal and then re-mask the password.
3. Follow the registration link and the forgot-password link from the login page.

**Expected result.**

The password toggles between masked and visible text while preserving value, and both links navigate to their target pages.

### tc_37z32vw9 Signed-in user visiting login page still sees login form

```yaml
priority: P3
verifies:
  - rule_kc3vcd37
requires:
  - rule_dzzz53wz
automates:
  - aut_ftgt8x
```

As User, visit the login page while already signed in and verify the login form remains visible.

**Preconditions.**

- A registered User is signed in.

**Steps.**

1. Open the login page.
2. Observe the rendered page and URL.

**Expected result.**

The login page stays on `/auth/login` and renders the login form with email and password inputs.
