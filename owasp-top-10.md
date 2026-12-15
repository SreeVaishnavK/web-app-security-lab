# OWASP Top 10 Study Map

This guide summarizes categories for local, authorized defensive analysis. It is not a testing checklist for public systems.

## 1. Broken Access Control

**Focus:** Object-level and function-level authorization, multi-tenant isolation, and denial of unauthorized actions.

**Defensive checks:** Verify roles and ownership on every protected operation; reject or redirect unauthorized requests consistently; test horizontal and vertical access separation with separate lab accounts.

## 2. Cryptographic Failures

**Focus:** Protected data, key management, TLS configuration, password storage, and sensitive values in logs or responses.

**Defensive checks:** Use established libraries; hash passwords with appropriate modern algorithms; avoid storing unnecessary secrets; encrypt transport and sensitive data by policy.

## 3. Injection

**Focus:** SQL, command, template, and other interpreters receiving untrusted input.

**Defensive checks:** Parameterize database queries; use safe APIs; validate structure and allow known values; avoid dynamic shell construction.

## 4. Insecure Design

**Focus:** Missing threat models, unsafe defaults, and architectural patterns that make secure implementation difficult.

**Defensive checks:** Perform abuse-case review, define trust boundaries, minimize privileges, and add rate or resource limits where appropriate.

## 5. Security Misconfiguration

**Focus:** Debug modes, sample content, unnecessary features, headers, permissions, and inconsistent environments.

**Defensive checks:** Use hardened configuration baselines and compare development, test, and production settings.

## 6. Vulnerable and Outdated Components

**Focus:** Unsupported frameworks, libraries, containers, and third-party services.

**Defensive checks:** Maintain inventory, track versions, review advisories, test upgrades, and remove unused dependencies.

## 7. Identification and Authentication Failures

**Focus:** Credential lifecycle, password reset, session creation, MFA, lockout, and logout behavior.

**Defensive checks:** Require strong session identifiers, invalidate sessions on logout and privilege changes, and protect account recovery.

## 8. Software and Data Integrity Failures

**Focus:** Untrusted updates, artifacts, serialized data, CI/CD, and supply-chain assumptions.

**Defensive checks:** Verify signatures and checksums, protect build pipelines, and avoid unsafe deserialization.

## 9. Security Logging and Monitoring Failures

**Focus:** Missing security events, weak correlation, delayed alerting, and sensitive data in logs.

**Defensive checks:** Log authentication, authorization failures, configuration changes, and administrative activity without secrets.

## 10. Server-Side Request Forgery

**Focus:** Server-side network requests influenced by untrusted input.

**Defensive checks:** Restrict protocols and destinations, reject redirects, use allowlists, and isolate network access.

## Verification standard

A category is not automatically a vulnerability. Document why the observation is relevant, whether it is reproducible, its scope, limitations, and the result of a fix or safe retest.
