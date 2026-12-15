---
type: project
key: project
schema_version: 10
targets:
  local-ui: http://localhost:4200
  local-api: http://localhost:8091
  public-ui: https://practicesoftwaretesting.com
  public-api: https://api.practicesoftwaretesting.com
stack: {language: typescript, framework: playwright, root: .}
test_runner: {tool: playwright, dir: ., target_env: []}
module_paths:
  - tests
annotation_map: {automation_key: [tag]}
automation_key_pattern: aut_[0-9a-z]{6}
concurrency_cap: 4
---

# Project

Live-evidence v2 baseline (`schema_version: 10`) for Practice Software Testing (Toolshop Sprint 5).
