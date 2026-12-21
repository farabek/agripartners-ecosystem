# Review Guide for Funders, Grant Reviewers and Investors

**Last reviewed:** 2026-12-21

This page is the public entry point for reviewers who need to check what AgriPartners is, what
exists today, and how to request access to private diligence materials. It is an orientation guide,
not an offer, valuation, legal opinion, or promise of funding or investment return.

## What AgriPartners is

AgriPartners is an early-stage AgriTech and real-world-asset workflow project. It is building a
role-based platform that brings investors, farmers, and operators into one structured environment
for reviewing agricultural opportunities, production updates, return records, and treasury
visibility.

The current release is **Alpha v1.2**, with a **fiat-first** product posture. It is a working Alpha
demonstration, not a production investment, custody, payout, or settlement service. It accepts no
live investments. Legacy NEAR Testnet code is retained only as a historical, production-disabled
technical demonstration.

## Fast path for reviewers

| What you need | Public destination |
| --- | --- |
| Try the product | [Live AgriPartners Alpha v1.2](https://agripartners.vercel.app/) |
| Check which build is live | [`build-info.json`](https://agripartners.vercel.app/build-info.json) — release, commit, and build time |
| Check backend availability | [Public health endpoint](https://agripartners-zlp2.onrender.com/health) |
| Read the current status update | [Status update, 2026-12-21](https://github.com/farabek/agripartners-funding-package/blob/main/guides/STATUS_UPDATE_2026-12-21.md) |
| Grant- or funder-review orientation | [Grant Review Packet](https://github.com/farabek/agripartners-funding-package/blob/main/guides/GRANT_REVIEW_PACKET.md) |
| Investor-review orientation | [Investor Review Guide](https://github.com/farabek/agripartners-funding-package/blob/main/guides/INVESTOR_REVIEW_GUIDE.md) |
| Development Round scope, budget, and milestones | [Funding Package — v1.0 R1](https://github.com/farabek/agripartners-funding-package) |
| Who may fund each component and what is confirmed | [Funding sources and status](https://github.com/farabek/agripartners-funding-package/blob/main/guides/FUNDING_SOURCES_AND_STATUS.md) |
| Product usage walkthrough | [Live demo](https://agripartners.vercel.app/) — the demo is illustrative and uses demonstration models |

The build metadata is the public receipt for the deployed frontend. For the review dated
2026-12-21, it reported release `Alpha v1.2`, commit `4d2ba49`, and build time
`2026-12-21T17:46:17.983Z`. The application code was last changed in `9ff8fe4`; on that revision
production CI, smoke checks, and the local ecosystem audit passed: 261 automated tests across the
reviewed frontend/runtime suites, a successful production smoke run, and 44 passed ecosystem audit
checks. Later commits changed documentation only. Raw logs are available to reviewers under the
controlled-access process below.

## What is public and what is private

| Material | Location | Availability |
| --- | --- | --- |
| Live Alpha and its build/health metadata | Public web | Open |
| Repository ownership, governance, architecture boundaries, and security policy | This `agripartners-ecosystem` repository | Public |
| Funding Package v1.0 R1 and explanatory funding guides | `farabek/agripartners-funding-package` | Public |
| Current reviewer orientation and status note | This page and the linked funding-package guides | Public |
| Product source code, tests, database migrations, deployment configuration | `farabek/agripartners-platform` | Private; controlled access |
| Detailed product and technical documentation, release evidence | `farabek/agripartners-platform` | Private; controlled access |
| Investor one-pager, FAQ, product model, legal drafts, and due-diligence index | Private investor materials | Controlled review under NDA or agreed terms |
| Relationship CRM, outreach pipeline, named prospects, internal decisions | `farabek/agripartners-hq` | Private; not for external distribution |

The code is proprietary. Private access does not grant a licence to copy, redistribute, or publish
the source, documentation, or credentials.

## Requesting controlled access

Use this process when public materials are insufficient for a grant, technical, or investment
review.

1. Contact the repository owner through [github.com/farabek](https://github.com/farabek). State the
   reviewing organisation, your role, the purpose and scope of review, the expected review period,
   and the GitHub account that would need access.
2. The owner confirms the scope and whether an NDA or other written terms are required. Access is
   granted only after that confirmation; this public page does not grant access automatically.
3. For a full technical review, the named reviewer can receive a **read-only** GitHub collaborator
   invitation to `farabek/agripartners-platform` for an agreed, time-boxed period. Use the exact
   reviewed commit and recorded checks; do not assume that later unreviewed commits are in scope.
4. Where a full repository is unnecessary, the owner may instead supply a curated snapshot of a
   specific reviewed revision. The snapshot contains only the agreed code and documentation and
   does not carry the full repository history, private CRM, outreach data, or internal security
   operations records.
5. Access is time-boxed and revocable. Reviewers may share findings with their organisation for
   the agreed purpose but must not forward the private repository, materials, or credentials.

Do not send secrets, wallet recovery phrases, private keys, or passwords in a review request.

## Known limitations and red flags reviewers should keep in view

- AgriPartners is pre-revenue and early-stage. There is no publicly confirmed funder, investor,
  grant, accelerator, or strategic partner for any financing component.
- The live product is an Alpha demonstration and accepts no live investments. Projected returns on
  demonstration models are illustrative and are not an offer or a performance guarantee.
- The current product is fiat-first. Claims that today's production path is "on NEAR Testnet" or
  that the code is open source are outdated. Legacy Testnet code is historical and
  production-disabled.
- No production custody, payout, settlement, or Mainnet system is claimed. Corporate, legal, and
  regulatory readiness remains subject to separate review.
- Target amounts in the funding package are asks, not commitments. The USD 40,000 Development
  Round, company formation costs, and the two USD 50,000 pilots are separate financing components.

## Related governance and security

- [Repository map](REPOSITORY_MAP.md) — which repository owns which artifact.
- [Governance](GOVERNANCE.md) — ownership, authority, and publication boundaries.
- [Architecture](ARCHITECTURE.md) — system boundaries at a public level.
- [Security policy](SECURITY.md) — how to report a vulnerability or request a security review.
- [Start Here](START_HERE.md) — routes for other audiences.
