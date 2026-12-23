# Architecture Boundaries

```text
agripartners-ecosystem (public map and governance)
             |
             +--> agripartners-platform (private product) --> Vercel production
             |
             +--> agripartners-funding-package (public funding materials)
             |
             +--> agripartners-hq (private operations and CRM)
             |
             +--> agripartners-fiat-pilot (private, separate fiat-only pilot) --> Cloudflare Worker site
```

The ecosystem repository defines boundaries but does not mirror the contents
of the other repositories. The product repository owns executable behavior and
deployment configuration. The funding package owns externally reviewable
funding narratives. HQ owns non-public operational state.

The fiat pilot owns the separate fiat-only application and site; it is not part
of the international product runtime. The former public `agripartners`
repository is retired and outside the active architecture.
`farabek/agripartners-fiat-prototype` is a superseded, archived private
prototype. `agripartners-uzbekistan` is an independent private prototype
outside this canonical map.

Changes should flow through links and explicit ownership records, not copied
documents. This prevents public/private leakage and conflicting versions.
