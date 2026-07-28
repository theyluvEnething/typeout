# Security policy

## Reporting a vulnerability

**Do not open a public issue.** Email **security@typeout.co** with:

- what you found and where,
- the steps to reproduce it,
- what an attacker could do with it,
- the typeout version and operating system.

You will get an acknowledgement within **72 hours** and an assessment within
**7 days**. If the report is valid you will be told when a fix ships, and
credited in the changelog unless you would rather not be.

Please give a reasonable window to fix before disclosing publicly.

## Supported versions

Only the latest release receives security fixes. typeout updates itself in the
background, so "latest" is where almost every install already is.

| Version | Supported |
|---|---|
| 1.3.x | Yes |
| < 1.3 | No — released under the previous name, Wavely |

## Scope

In scope: the desktop client, the update mechanism, and the hosted API it talks
to.

Out of scope: findings that require an attacker to already have administrator
access to the user's machine, or that depend on the user installing a modified
build.
