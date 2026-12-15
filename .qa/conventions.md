---
type: conventions
key: conventions
---

# Conventions

## Requirements & Deep Dive

- Read bare API paths (such as `/users/login`) as operations in the Toolshop OpenAPI contract at `url:http://localhost:8091/docs?api-docs.json`.
- Treat bare app URLs (such as `http://localhost:4200/auth/login`) as live `probe` inputs, never `url:` raw HTML fetches (Angular SPA shell).

## Test Design

- A case whose steps permanently change an account's state (such as resetting a password) must use a dedicated registered account set up for that case alone, never a shared role account, and state that in its preconditions.

## Test Code

- Place API tests in `tests/api/<area>.spec.ts`, full UI tests in `tests/ui/<area>.spec.ts`, and mocked UI tests in `tests/ui/mocked/<area>.spec.ts`.
- Use one `test.describe('<Area>')` block per spec file; put data variants as `test.step`s inside one test.
- Format test titles as `tc_<8>: <lower-case summary>` and carry the Automation key as a Playwright tag `{ tag: '@aut_xxxxxx' }`.
- Interact only through page objects in `tests/support/pages` and API clients in `tests/support/api`; locate elements with `getByTestId` (`data-test`) falling back to scoped `getByRole`.
- Import `test` and `expect` from `../support/fixtures` (never directly from `@playwright/test`), use `signInAs`, `dedicatedUser`, `mockApi`, `mockSignedIn`, and read credentials/emails via `account(role)` and `unregisteredEmail()` from `tests/support/accounts`.
- Rely on Playwright auto-waiting and web-first assertions (`await expect(locator)`, `await expect(page).toHaveURL(/...$/)`, exact `response.status()`), never fixed sleeps.
