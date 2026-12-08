# Security policy

This policy applies to every MkDocs NG repository that does not have a
`SECURITY.md` of its own.

## Supported versions

Security fixes go into the latest release of each package and ship as a new
release. Older releases are not patched.

| Package | Supported |
| --- | --- |
| `mkdocs-ng` | latest release |
| `mkdocs-sumi` | latest release |
| `mkdocs-ng-material` | latest release |

## Reporting a vulnerability

Please do not open a public issue, pull request or discussion for a security
problem.

Report it privately on GitHub instead: open the **Security** tab of the
affected repository and click **Report a vulnerability**, for example
<https://github.com/mkdocs-ng/mkdocs/security/advisories/new> for
`mkdocs-ng`. Include the package and version, the steps to reproduce it, and
what an attacker could do with it. GitHub explains how private reporting works
in [Privately reporting a security vulnerability](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability).

## Scope

In scope, for example:

- Remote code execution
- Arbitrary file read or write during `build` or `serve`
- Path traversal
- Template injection

Out of scope:

- Problems in the generated HTML that come from content the site owner wrote
- Issues that need a malicious `mkdocs.yml` written by the site owner

## What to expect

- An acknowledgement within a few days.
- A fix in a new release, and a published security advisory.
- Credit in the advisory, unless you prefer not to be named.
