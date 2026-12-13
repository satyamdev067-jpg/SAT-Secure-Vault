# SAT Secure Vault

A digital vault application intended to help users organize and protect personal files, photos, videos, and notes.

> **Security status: audit in progress.** Do not use the application to store real sensitive data until the findings in [Issue #1](https://github.com/satyamdev067-jpg/SAT-Secure-Vault/issues/1) are resolved and verified.

## Current project status

- Repository created and verified.
- Preliminary source review identified security-sensitive issues.
- Public source upload is being held until the supplied archive is reviewed and unsafe defaults, credential handling, and secret exposure are addressed.
- Initial tracking issue: [#1 — Resolve critical vault credential and local-storage risks](https://github.com/satyamdev067-jpg/SAT-Secure-Vault/issues/1).

## Planned work

1. Complete a source and dependency review.
2. Remove hard-coded/default credentials and prevent storage of entered passwords.
3. Design and test encryption and safe persistence for vault content.
4. Restore strict TypeScript/build checks.
5. Add security tests, setup instructions, and an honest threat-model document.
6. Publish the reviewed source and establish CI checks.

## Important

This project is not yet independently security-audited. Do not interpret the project name or intended functionality as a guarantee of security. Never commit real .env files, credentials, signing keys, personal vault exports, or private user data.
