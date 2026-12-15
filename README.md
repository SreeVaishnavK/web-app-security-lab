# Web Application Security Lab

A controlled, beginner-to-intermediate lab for understanding web application architecture, HTTP, cookies, sessions, authentication, authorization, OWASP Top 10 risks, secure coding, and evidence-based vulnerability reporting.

> **Authorization:** Use only applications you own or have explicit written permission to test. This repository provides defensive analysis and non-destructive lab workflows; it does not provide instructions for attacking public systems.

## Learning objectives

- Understand browser-to-server HTTP request and response lifecycles
- Explain cookies, sessions, authentication, and authorization
- Analyze OWASP Top 10 categories in a local lab
- Apply secure coding and input validation patterns
- Identify, test, verify, remediate, and document findings
- Produce a technical vulnerability report and a short demo walkthrough

## Lab scope

Use a local vulnerable application, deliberately vulnerable container, or an application you own. Keep a written scope that records:

- Target host and ports
- Permitted routes and features
- Testing timeframe
- Prohibited actions
- Data handling requirements

## Repository guide

- [`learning-notes.md`](learning-notes.md) - concepts and review questions
- [`owasp-top-10.md`](owasp-top-10.md) - concise OWASP Top 10 study guide
- [`secure-coding.md`](secure-coding.md) - defensive coding checklist
- [`vulnerability-report-template.md`](vulnerability-report-template.md) - finding report template
- [`demo-walkthrough.md`](demo-walkthrough.md) - safe evidence and presentation workflow

## Controlled workflow

1. **Identify** the feature and applicable trust boundaries.
2. **Review** source code and configuration when authorized.
3. **Test** with a single benign request and observe the result.
4. **Verify** the finding using two independent observations where possible.
5. **Fix** the root cause and add a regression test.
6. **Document** impact, evidence, limitations, remediation, and retest result.

## Evidence rules

- Never include credentials, tokens, private keys, or personal data.
- Redact sensitive values in screenshots and logs.
- Record the tool, target, timestamp, request purpose, and observed response.
- Label automated findings as unverified until manually reviewed.

## Disclaimer

This project is for educational use in authorized environments. No live-target testing is endorsed or required.
