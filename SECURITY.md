# Security Policy

This repository is a documentation project. It lists external blocklist sources together with their official dataset pages and download URLs. It does not host a service, and it currently contains no code, scripts or CI workflows. Security reports here mainly concern the integrity of those references and of the repository itself.

## Supported versions

There are no tagged releases or versioned branches. Only the current content of the default branch is maintained; older commits, forks and copies elsewhere receive no security-related updates. Fixes, when needed, are applied to the default branch.

## Reporting a vulnerability

Please report privately:

- If GitHub private vulnerability reporting is enabled for this repository, use it: go to the **Security** tab and choose **Report a vulnerability**.
- If it is not enabled, there is no private contact address: open a short issue asking for a private channel, without details of the problem, and a maintainer will arrange one.
- Do not post exploit details, affected URLs with proof-of-concept payloads, or secrets in a public issue.

A useful report includes:

- what is affected (a file, a source entry, a download URL, or repository automation);
- how to reproduce or verify the problem;
- the potential impact;
- a suggested fix, if you have one.

Please share only the personal information needed to stay in contact. Reports are assessed as capacity allows; this project makes no commitment to a response time or to a fix.

## Scope

Examples of in-scope reports:

- A download URL or source reference that points to a malicious, typosquatted, hijacked or otherwise compromised host instead of the official one.
- A compromised external source or publisher page being referenced.
- A pull request or commit that adds malicious files, executables, macros or obfuscated content.
- Credentials, tokens or secrets committed to the repository.
- Weaknesses in repository automation, such as GitHub Actions workflows, if any are added.
- Unsafe parsing or data-processing logic, if scripts are added in the future.

## Out of scope

- Incorrect, outdated, disputed or missing blocklist entries.
- Disagreement with an authority's decision to block a site, or with the legal basis for it.
- Broken links or hosts that are temporarily unreachable.

These are data-quality issues. Please raise them through the process described in [CONTRIBUTING.md](CONTRIBUTING.md) or the [README](README.md). A link that appears merely broken but shows signs of a hijacked domain belongs in a security report.

## Responsible disclosure

Please do not publicly disclose an unpatched vulnerability. Give the maintainers a reasonable chance to investigate and address the report before writing about it publicly. Sufficient technical detail helps us reproduce and assess the issue, but you do not need to include sensitive personal information.
