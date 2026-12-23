# Start Here

Choose the destination that matches what you need.

| You are / you want to... | Start here |
| --- | --- |
| Product user or evaluator | [Open the live AgriPartners Alpha](https://agripartners.vercel.app/#home) |
| Developer or technical reviewer | The active product source and technical documentation are maintained privately. Start with [Review Guide for Funders, Grant Reviewers and Investors](REVIEWERS.md), then the [repository map](REPOSITORY_MAP.md) and [security policy](SECURITY.md). |
| Funder, grant reviewer, or investor reviewing project materials | [Review Guide for Funders, Grant Reviewers and Investors](REVIEWERS.md) · [Development Round Funding Package](https://github.com/farabek/agripartners-funding-package) |
| Check which product build is live | [Public build metadata](https://agripartners.vercel.app/build-info.json) · [Backend health](https://agripartners-zlp2.onrender.com/health) |
| Anyone asking who may fund each component or what is confirmed | Funding sources and status: [English](https://github.com/farabek/agripartners-funding-package/blob/main/guides/FUNDING_SOURCES_AND_STATUS.md) · [Русский](https://github.com/farabek/agripartners-funding-package/blob/main/guides/FUNDING_SOURCES_AND_STATUS_RU.md) |
| Anyone who wants a simple explanation of the USD 40,000 budget | Budget explained: [English](https://github.com/farabek/agripartners-funding-package/blob/main/guides/BUDGET_EXPLAINED.md) · [Русский](https://github.com/farabek/agripartners-funding-package/blob/main/guides/BUDGET_EXPLAINED_RU.md) |
| Anyone reviewing formation, legal, accounting, banking, or payment readiness | Corporate Setup budget: [English](https://github.com/farabek/agripartners-funding-package/blob/main/guides/CORPORATE_SETUP_BUDGET.md) · [Русский](https://github.com/farabek/agripartners-funding-package/blob/main/guides/CORPORATE_SETUP_BUDGET_RU.md) |
| Anyone reviewing the USD 50,000 Feedlot/Fidlot Pilot | Pilot explained: [English](https://github.com/farabek/agripartners-funding-package/blob/main/guides/FEEDLOT_PILOT_EXPLAINED.md) · [Русский](https://github.com/farabek/agripartners-funding-package/blob/main/guides/FEEDLOT_PILOT_EXPLAINED_RU.md) · [Live project](https://agripartners.vercel.app/#/investor/pilots/fidlot) |
| Anyone reviewing the USD 50,000 Hissar Sheep Pilot | Pilot explained: [English](https://github.com/farabek/agripartners-funding-package/blob/main/guides/HISSAR_PILOT_EXPLAINED.md) · [Русский](https://github.com/farabek/agripartners-funding-package/blob/main/guides/HISSAR_PILOT_EXPLAINED_RU.md) · [Live project](https://agripartners.vercel.app/#/investor/pilots/hissar) |
| Auditor or contributor checking repository ownership | [Repository map](REPOSITORY_MAP.md) |
| Security researcher | [Security policy](SECURITY.md) |
| Team member working with CRM, outreach, or internal decisions | Private `farabek/agripartners-hq` repository (access required) |

## Five canonical repositories, one owner per artifact

- **Product (private):** code, tests, product documentation, and Vercel deployment.
- **Funding Package:** externally reviewable funding materials and frozen releases.
- **HQ:** private CRM, outreach, operating records, and internal decisions.
- **Fiat Pilot (private):** separate local-company fiat-only application and its Cloudflare Worker pilot site.
- **Ecosystem:** this public navigation, governance, and architecture map.

If a document appears in more than one place, use the owner listed in the
[repository map](REPOSITORY_MAP.md) and treat other copies as stale until they
are replaced by a pointer.

The former public `farabek/agripartners` repository is retired (private and
archived) and must not be used as a current source or access link.
`farabek/agripartners-fiat-prototype` is a superseded, archived private
prototype and is not a canonical repository. `farabek/agripartners-uzbekistan`
is a separate private prototype and is not part of this five-repository map.
