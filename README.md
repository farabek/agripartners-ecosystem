# AgriPartners Ecosystem

Public map of the AgriPartners project: repository ownership, system boundaries,
governance, and security reporting.

## Canonical repositories

| Repository | Visibility | Responsibility |
| --- | --- | --- |
| `farabek/agripartners-platform` | Private | Active product source code, contracts, application documentation, tests, and deployment configuration |
| [`farabek/agripartners-funding-package`](https://github.com/farabek/agripartners-funding-package) | Public | Grant- and funding-facing materials intended for external review |
| `farabek/agripartners-hq` | Private | Internal operations, relationship CRM, outreach, decisions, and working pipelines |
| `farabek/agripartners-uzbekistan-pilot` | Private | Separate Uzbekistan local-company fiat-only pilot and its [pilot site](https://agripartners-uzbekistan.vercel.app/) |
| [`farabek/agripartners-ecosystem`](https://github.com/farabek/agripartners-ecosystem) | Public | This repository: cross-repository map, governance, architecture boundaries, and security contacts |

`farabek/agripartners` is the retired former public Alpha repository. It is no
longer an active source of truth or an active development destination.

`farabek/agripartners-uzbekistan` is the earlier separate private prototype. The active
Uzbekistan fiat-only pilot is [`farabek/agripartners-uzbekistan-pilot`](https://github.com/farabek/agripartners-uzbekistan-pilot)
(private), with a public [pilot site](https://agripartners-uzbekistan.vercel.app/). It is a
separate local-company track, not a subsidiary, branch, or part of the international product runtime.

`farabek/near-project` is not a canonical AgriPartners repository. It belongs to
a separate NEAR Edu-Arbitrage project.

## Start here

- [Choose where to go by role or task](START_HERE.md)
- [Review guide for funders, grant reviewers and investors](REVIEWERS.md)
- [Repository map](REPOSITORY_MAP.md)
- [Governance](GOVERNANCE.md)
- [Architecture](ARCHITECTURE.md)
- [Security policy](SECURITY.md)

## Consistency audit

Run the complete local audit from this repository:

```powershell
.\scripts\audit-ecosystem.ps1 -Mode Local
```

It verifies all four canonical local clones, their remotes and clean `main`
branches, repository ownership markers, public GitHub state, production commit,
navigation links, and forbidden private/secret paths where the public CI token
has access. The scheduled
[Ecosystem audit workflow](.github/workflows/ecosystem-audit.yml) checks the
public repositories and Vercel every day. The private product and HQ
repositories remain local-only checks and are never accessed by the public
workflow.

This repository intentionally contains no credentials, personal contact data,
private CRM records, outreach pipelines, or duplicated product/funding content.
