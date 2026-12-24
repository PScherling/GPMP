# GPMP Support Policy

GPMP (Group Policy Management Portal) is a self-hosted application for Microsoft Active Directory Group Policy administration, policy analysis, and security-baseline assessment.

This page explains how to get help, report bugs, raise security concerns, and understand the difference between community assistance and future professional services.

> [!IMPORTANT]
> **GPMP currently distributes nightly / release-candidate previews.** These builds are intended for evaluation and testing; no stable production-supported release or guaranteed response time is offered through this repository.

## Where to go

| Need | Channel |
| --- | --- |
| Installation, requirements, configuration, or upgrade instructions | [GPMP documentation](https://gpmp.atlassian.net/wiki/x/AoAg) |
| Report a reproducible defect or request an enhancement | [GitHub Issues](https://github.com/PScherling/GPMP/issues) |
| Obtain and review published preview builds | [GitHub Releases](https://github.com/PScherling/GPMP/releases) |
| Report a suspected security vulnerability | [Private vulnerability reporting / SECURITY.md](SECURITY.md) |
| Request paid installation, consulting, or contractual support | Not available through this repository yet; commercial contact details will be published when the service is launched |

## Community support

The public issue tracker is intended for reproducible defects, documentation errors, and feature requests. Questions may be answered on a best-effort basis, subject to maintainer availability.

Community support **does not** include guaranteed response or resolution times, production incident response, live remote administration, customer-specific configuration work, or an obligation to maintain older preview releases.

Before opening an issue, review the [documentation](https://gpmp.atlassian.net/wiki/x/AoAg) and existing [issues](https://github.com/PScherling/GPMP/issues).

For technical problems, please include:

- GPMP version and release tag, package profile (`CoreOnly` or `Full`, if applicable), and hosting mode (Windows Service or Interactive).
- Windows Server version, PostgreSQL version, and any relevant module versions, where known.
- The operation you attempted, expected result, and actual result.
- Clear reproduction steps using a nonproduction test environment when possible.
- Relevant **sanitized** error messages, installation stage, and timestamps.

Do **not** post passwords, connection strings, tokens, customer names, Active Directory domain details, unredacted GPO reports, audit exports, database backups, sensitive screenshots, or other confidential data. If a sanitized example cannot reproduce the problem, request an appropriate private channel instead of uploading sensitive material to a public issue.

## Security vulnerabilities

**Do not open a public issue containing vulnerability details or exploitation steps.** Follow the private reporting procedure in [SECURITY.md](SECURITY.md).

## Professional support and services

GPMP is being prepared for optional commercial services such as installation assistance, troubleshooting, configuration guidance, and scoped baseline assessments. These services are **not currently available for purchase through this repository** and no paid support contract is implied by downloading GPMP.

If professional services are offered later, their scope, business hours, response targets, fees, exclusions, and contractual terms will be defined separately before purchase. A paid service arrangement will not be required to use GPMP under its applicable software license.

## Release and maintenance expectations

- Releases labeled **Nightly**, **Preview**, or **RC** are development builds; evaluate and test them before use in sensitive environments.
- The repository does not currently designate a stable release channel.
- Review each release's notes, package profile, verification information, and upgrade guidance before installation.
- Preserve a verified database backup and appropriate configuration backup before upgrades.
- For security maintenance expectations and coordinated disclosure, consult [SECURITY.md](SECURITY.md).

## License

See the repository [BSD 3-Clause LICENSE](LICENSE) for software redistribution and use terms. Software license rights are separate from support availability. The license's warranty disclaimer remains applicable; this support policy does not create an additional warranty or service-level commitment.
