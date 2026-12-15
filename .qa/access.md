---
type: access
key: access
---

# Access

### acc_local-admin: Self-hosted Toolshop UI and API as Admin

```yaml
role: Admin
match: ["url:http://localhost:4200/", "url:http://localhost:8091/"]
via: auth:LOCAL_ADMIN_PASSWORD
identifiers:
  user: admin@practicesoftwaretesting.com
  login_url: "http://localhost:4200/auth/login"
credential_from: "Publicly documented Toolshop practice account (README Seeded state and test accounts)"
```

Self-hosted fallback (primary target). API bearer token is obtained via POST /users/login.

### acc_local-user: Self-hosted Toolshop UI and API as User

```yaml
role: User
match: ["url:http://localhost:4200/", "url:http://localhost:8091/"]
via: auth:LOCAL_USER_PASSWORD
identifiers:
  user: customer@practicesoftwaretesting.com
  login_url: "http://localhost:4200/auth/login"
credential_from: "Publicly documented Toolshop practice account (README Seeded state and test accounts)"
```

Self-hosted fallback (primary target). API bearer token is obtained via POST /users/login.

### acc_local-observer: Self-hosted Toolshop UI and API as Observer

```yaml
match: ["url:http://localhost:4200/", "url:http://localhost:8091/"]
via: auth:LOCAL_OBSERVER_PASSWORD
identifiers:
  user: customer2@practicesoftwaretesting.com
  login_url: "http://localhost:4200/auth/login"
credential_from: "Publicly documented Toolshop practice account (README Seeded state and test accounts)"
```

Role-less observation account for live probing on the self-hosted fallback.

### acc_local-visitor: Self-hosted Toolshop UI and API as signed-out Visitor

```yaml
role: Visitor
match: ["url:http://localhost:4200/", "url:http://localhost:8091/"]
via: none
```

Signed-out browser/API visitor.

### acc_public-admin: Public Toolshop UI and API as Admin

```yaml
role: Admin
match: ["url:https://practicesoftwaretesting.com/", "url:https://api.practicesoftwaretesting.com/"]
via: auth:PUBLIC_ADMIN_PASSWORD
identifiers:
  user: admin@practicesoftwaretesting.com
  login_url: "https://practicesoftwaretesting.com/auth/login"
credential_from: "Publicly documented Toolshop practice account (README Seeded state and test accounts)"
```

Public secondary target (hourly user-data reset).

### acc_public-user: Public Toolshop UI and API as User

```yaml
role: User
match: ["url:https://practicesoftwaretesting.com/", "url:https://api.practicesoftwaretesting.com/"]
via: auth:PUBLIC_USER_PASSWORD
identifiers:
  user: customer@practicesoftwaretesting.com
  login_url: "https://practicesoftwaretesting.com/auth/login"
credential_from: "Publicly documented Toolshop practice account (README Seeded state and test accounts)"
```

Public secondary target (hourly user-data reset).
