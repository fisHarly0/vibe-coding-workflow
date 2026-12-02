# Security Policy

## Scope

This repository contains portable engineering workflows, SOPs, templates, and helper scripts. Security reports are welcome for:

- Unsafe script defaults (e.g., unintended writes, command injection, or secret exposure in logs).
- Accidental credential, token, or private infrastructure leakage in repository content.
- Workflow instructions that weaken authentication, authorization, or supply-chain safeguards.

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities or leaked secrets in public issues or pull requests.

1. Use GitHub's **Private Vulnerability Reporting** ("Report a vulnerability" under the repository **Security** tab) when available.
2. If private reporting is unavailable, contact the repository maintainer privately with:
   - Affected file path or commit hash
   - Reproduction steps or proof of concept
   - Suggested remediation or impact scope

## Response Expectations

- Maintainer aims to acknowledge reports within 7 days.
- Confirmed issues will be fixed in a minimal patch and documented in `CHANGELOG.md` once resolved.
- Contributors should run secret and sanitization checks before opening pull requests or publishing releases.
