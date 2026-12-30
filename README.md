<div align="center">
  <img src="Docs/Assets/logo-simple.png" alt="GPMP logo" width="145" />

  # GPMP
  **Group Policy Management Portal**

  **Modern Group Policy management. Security insight built in.**

  A self-hosted web workspace for Microsoft Active Directory Group Policy administration, analysis, and security-baseline assessment.

  [![Release channel: Nightly](https://img.shields.io/badge/release-nightly%20preview-orange)](https://github.com/PScherling/GPMP/releases)
  ![Platform: Windows Server](https://img.shields.io/badge/platform-Windows%20Server-64748b)
  ![Backend: ASP.NET Core](https://img.shields.io/badge/backend-ASP.NET%20Core-512bd4)
  ![Database: PostgreSQL](https://img.shields.io/badge/database-PostgreSQL-336791)
  [![License: BSD 3-Clause](https://img.shields.io/badge/license-BSD%203--Clause-blue)](LICENSE)

  [**Download preview**](https://github.com/PScherling/GPMP/releases) · [**Installation guide**](https://gpmp.atlassian.net/wiki/external/NTRiNDVlYjk3MmY4NDJkODg4NmJiOTUyMTQ3ZjU4MTA) · [**Documentation**](https://gpmp.atlassian.net/wiki/x/AoAg) · [**Report an issue**](https://github.com/PScherling/GPMP/issues)
</div>

> [!WARNING]
> **Development previews only.** GPMP currently publishes nightly/release-candidate builds, not a designated stable release. Test installation, upgrades, authentication, and management operations in an isolated environment before considering production use. The latest published download may not include every feature illustrated below.

## Why GPMP?

Traditional Group Policy administration involves moving between directory trees, individual GPOs, links, reports, and security analysis tools. GPMP brings these tasks together in a browser-based workspace, while retaining **Active Directory and SYSVOL as the authoritative sources**.

GPMP has two complementary areas:

| **Core - everyday Group Policy management** | **Analysis & Compliance - security insight** |
| --- | --- |
| Navigate OUs and GPOs in one workspace; inspect links, inheritance, and reports. | Analyze supported GPO settings, overlaps, and differences with explicit evidence and limitations. |
| Search and organize policies, including GPMP GPO groups. | Evaluate selected configurations against supported security baseline rules. |
| Use context-aware operations, controlled write workflows, synchronization, and selected import/export functions. | Review findings and baseline compatibility, with coverage boundaries made visible. |

GPMP is **not** an Active Directory replacement, an automatic proof of endpoint-effective policy, or a certification of regulatory compliance.

## GPMP Core

<div align="center">
  <img src="Docs/Assets/dashboard.png" alt="GPMP Core browser-based dashboard" width="920" />
</div>

Core is designed to make routine Group Policy administration more organized:

- **Unified workspace:** Browse organizational units, GPOs, assigned links, inheritance, and policy reports without constantly switching tools.
- **Fast navigation and search workflows:** Locate and inspect GPOs and their content using integrated navigation and search features.
- **GPO groups:** Organize related policies into named, GPMP-managed groups, with group-oriented management and link workflows.
- **Contextual administration:** Perform supported GPO and link management operations from the relevant workspace, subject to authorization and explicit write controls.
- **Synchronization and refresh:** Use cached views and targeted refresh operations to inspect current directory/GPO information.
- **Import/export and bulk workflows:** Use supported guided operations with review and confirmation rather than relying solely on repetitive individual actions.

GPMP aims to improve day-to-day usability and organization compared with traditional GPMC workflows. **No independently benchmarked performance comparison is claimed.**

## Policy Analysis and Compliance

GPMP also provides analysis and optional Compliance-module capabilities, depending on the installed release profile:

- **Policy Analysis:** Compare supported setting values across GPO reports, including available OU/link scope evidence. Results distinguish confirmed comparisons from incomplete or ambiguous evidence.
- **Security baselines:** Work with supported Microsoft baseline-derived rules and identify matching, missing, incompatible, or otherwise reviewable settings.
- **Assessment findings:** Investigate configuration gaps with attribution and coverage limitations rather than treating every missing or unresolved setting as an automatic security failure.
- **Modular architecture:** Compliance components can be packaged separately from GPMP Core.

> [!IMPORTANT]
> **Package availability:** The latest public release at the time of this README revision, [`v0.0.134-nightly-rc1`](https://github.com/PScherling/GPMP/releases/tag/v0.0.134-nightly-rc1), publishes **CoreOnly** downloads. It does **not** provide a public Full/Compliance installer in that release. The product-level capabilities described here are not a promise that every feature ships in every public package. Check each release's asset list and notes.

## Downloads and release channels

**[Browse GPMP releases](https://github.com/PScherling/GPMP/releases)**

| Channel | Meaning | Availability |
| --- | --- | --- |
| **Nightly / release candidate** | Development/testing builds with evolving functionality. | Currently published |
| **Stable** | Version passing a defined public release acceptance process. | **Not yet designated** |

**Latest reviewed public preview:** [`v0.0.134-nightly-rc1`](https://github.com/PScherling/GPMP/releases/tag/v0.0.134-nightly-rc1) (December 29, 2026).

Its downloadable assets include:

- `GPMP-nightly-RC1-CoreOnly-v0.0.134-Setup.exe` — graphical installer.
- `GPMP-nightly-RC1-CoreOnly-v0.0.134.zip` — release package for documented deployment workflows.
- `GPMP-nightly-RC1-CoreOnly-v0.0.134-Setup.json` — setup release metadata.

Future releases may change filenames, package profiles, and installation requirements; **always read the specific release notes before installing or upgrading**.

### Signing and integrity

Recent preview builds use development Authenticode signing for selected application and installer executables and integrity manifests for release packages. The certificate is **self-signed** and does not, by itself, establish public publisher trust or SmartScreen reputation. Do not bypass security warnings or disable endpoint protections simply to install GPMP.

For exact signer identity, signing scope, hashes, verification instructions, installation caveats, and migration requirements, refer to the **release-specific notes and metadata**, rather than a checksum copied from this README.

## Documentation

The public documentation hub is maintained in Atlassian/Confluence. Files under [`Docs/_Archive`](Docs/_Archive) are historical copies and should not be treated as the current installation instructions.

| Topic | Documentation |
| --- | --- |
| Documentation hub | [GPMP documentation](https://gpmp.atlassian.net/wiki/x/AoAg) |
| Installation, updates, removal | [Installation guide](https://gpmp.atlassian.net/wiki/external/NTRiNDVlYjk3MmY4NDJkODg4NmJiOTUyMTQ3ZjU4MTA) |
| Configuration | [Application configuration](https://gpmp.atlassian.net/wiki/external/Njc5YzhiMjU3ZGNjNGZhMWE1NWNkMmZjMGIxYTk4Mzk) |
| Architecture | [System architecture](https://gpmp.atlassian.net/wiki/external/Y2IyOTMwMzgxNTYyNDdhMmE3YTBlNGFjZTRiY2ViZjQ) |
| Authentication / authorization | [Authentication and authorization](https://gpmp.atlassian.net/wiki/external/YjNmZGE0MDNjYmZlNGMyM2I3YmM3ZjAwNWIzNzNlODY) |
| Logging | [Application logging](https://gpmp.atlassian.net/wiki/external/MWQzOWFiNjQ4M2VlNDY2MjkxYjNkODQ5NWZmMjk1ZGM) |
| Roadmap | [Product roadmap](https://gpmp.atlassian.net/wiki/external/ZDNiMjkwYjI0MWY2NDE0YWIxYzNjZTA3ZWM4Mzg0ZjQ) |

## Security and support

GPMP works with security-sensitive Active Directory configuration and can perform privileged operations when appropriately enabled. Access controls, Windows/AD delegation, and application write mode are separate boundaries.

- **Vulnerabilities:** Follow the private reporting instructions in [`SECURITY.md`](SECURITY.md). Do not publish production GPO exports, secrets, or exploit details in public issues.
- **Bugs and feature requests:** Use [GitHub Issues](https://github.com/PScherling/GPMP/issues), with sanitized reproduction details.
- **Support:** Community issue reporting is best effort. A commercial support offering, including scope and response commitments, will be described separately when available. No paid support entitlement is implied by downloading the application.

## License and project status

The public distribution repository contains a [BSD 3-Clause license](LICENSE), copyright © 2026 Patrick Scherling. Follow the terms applicable to each distributed package and its third-party components.

**Source availability:** This public repository primarily hosts documentation and compiled release artifacts; it is **not** the complete application development source repository. The presence of the BSD license does not mean the complete source tree is published here.

GPMP is independently developed for Microsoft Active Directory environments and is not affiliated with or endorsed by Microsoft.

---

<div align="center">
  **Automate. Standardize. Simplify.**

  [Releases](https://github.com/PScherling/GPMP/releases) · [Documentation](https://gpmp.atlassian.net/wiki/x/AoAg) · [Security policy](SECURITY.md)
</div>
