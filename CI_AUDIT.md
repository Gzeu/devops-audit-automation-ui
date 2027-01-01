# CI audit — devops-audit-automation-ui

Last detected failure: Security Audit: ##[error]Resource not accessible by integration - https://docs.github.com/rest

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (TypeScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
