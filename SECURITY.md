# Security Policy

## Reporting a vulnerability

If you discover a security vulnerability in any AidOps repository, please report it privately through GitHub rather than opening a public issue or pull request.

**How to report:**

1. Go to the affected repository.
2. Open the **Security** tab.
3. Click **Report a vulnerability**.
4. Fill in the private advisory form.

This routes the report to the maintainers through GitHub's [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) and keeps the details confidential until a fix is available.

Please include:

- A description of the vulnerability.
- Steps to reproduce.
- The potential impact.
- Any suggested mitigation, if you have one.

## What to expect

- We acknowledge receipt within **72 hours**.
- We aim to provide an initial assessment and remediation timeline within **one week**.
- Once a fix is available we coordinate disclosure with the reporter and publish a GitHub Security Advisory.

## Scope

AidOps publishes vocabulary definitions and static websites. The primary security concerns are:

- **Integrity of schema content**: vocabularies, profiles, JSON-LD contexts, credential schemas, and generated artifacts.
- **Supply chain**: build pipelines, vendored dependencies, published distributions.
- **Website integrity**: XSS, content injection, and tampering on `schema.aidops.org` or related sites.

## Supported versions

Only the version currently published at [schema.aidops.org](https://schema.aidops.org) (and equivalent endpoints for other repos) is supported.
