---
type: feature
key: login
---

# Login

How a Toolshop user signs in with an email address and password, requests a password reset, and signs out, together with the login page password show/hide control, navigation links, and signed-in form behavior.

### rule_dzzz53wz Valid email and password sign-in
```yaml
```

A registered user who submits their correct email address and password is signed in.

### rule_wvnr97as User lands on account overview after sign-in
```yaml
depends_on:
  - rule_dzzz53wz
```

After signing in, a User lands on their account overview ("My account").

### rule_3cvryth1 Admin lands on admin dashboard after sign-in
```yaml
depends_on:
  - rule_dzzz53wz
```

After signing in, an Admin lands on the admin dashboard.

### rule_rj30z896 Sign-in requires email and password
```yaml
```

Sign-in requires both an email address and a password.

### rule_5wsb8xtc Sign-in rejects malformed email
```yaml
```

Sign-in rejects a malformed email address with a message.

### rule_9g9bdtyh Generic sign-in error prevents email enumeration
```yaml
```

A wrong password and an unknown email receive the same generic error, so sign-in never reveals which emails are registered.

### rule_6btafvhh Sign-in API returns Bearer access token and lifetime
```yaml
depends_on:
  - rule_dzzz53wz
```

A successful sign-in via `POST /users/login` returns an `access_token`, a `token_type` of Bearer, and an `expires_in` lifetime.

### rule_x35d9btx Password reset request requires email
```yaml
```

Requesting a password reset requires an email address.

### rule_7w5a36ma Password reset rejects malformed email
```yaml
```

Requesting a password reset rejects a malformed email address with a message.

### rule_21c7v4vv Password reset sets registered account password to welcome02
```yaml
depends_on:
  - rule_dzzz53wz
```

Requesting a password reset for a registered email sets that account's password to `welcome02`, so the old password no longer signs in.

### rule_64t5bkex Password reset shows success message
```yaml
```

After requesting a password reset, the user is shown a success message.

### rule_423k0gnb Password reset sends no email
```yaml
```

Requesting a password reset sends no email.

### rule_wrvw1jt1 Unregistered email password reset returns same success message
```yaml
depends_on:
  - rule_64t5bkex
```

Requesting a password reset for an unregistered email shows the same success message as for a registered email.

### rule_3vvsgg1f Signed-in user can open password reset page
```yaml
depends_on:
  - rule_dzzz53wz
```

A signed-in user can open the password reset page.

### rule_ms86rvvz Signed-in user can sign out from user menu
```yaml
depends_on:
  - rule_dzzz53wz
```

A signed-in user can sign out from the menu under their name.

### rule_sc4d7d4w User lands on login page after sign-out
```yaml
depends_on:
  - rule_ms86rvvz
```

After signing out, the user lands on the login page.

### rule_jazw5smj Sign-out without valid token is refused
```yaml
```

Signing out without a valid token is refused as unauthorized.

### rule_1bh3ga74 Signed-out token is invalidated
```yaml
depends_on:
  - rule_ms86rvvz
```

After signing out, the token used to sign out is no longer accepted.

### rule_30kafq5p Sign-out ends only the current session
```yaml
depends_on:
  - rule_dzzz53wz
  - rule_ms86rvvz
```

Signing out ends only the current session; the user's other active sessions stay signed in.

### rule_6pdkremj Login password field masked by default
```yaml
```

The password field is masked by default on the login page.

### rule_ntg5p72w Show/hide control toggles login password visibility
```yaml
```

The login page show/hide control switches the password between masked and visible.

### rule_3nd2f9wm Login page links to account registration
```yaml
```

The login page offers a link to register an account.

### rule_xqdygtnr Login page links to forgot-password
```yaml
```

The login page offers a link to reset a forgotten password.

### rule_kc3vcd37 Signed-in user visiting login page sees login form
```yaml
depends_on:
  - rule_dzzz53wz
```

A signed-in user who visits the login page still sees the login form.
