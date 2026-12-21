# Repository Map

## Source of truth

Each artifact has exactly one canonical home:

| Artifact | Canonical repository |
| --- | --- |
| Application and smart-contract code | `farabek/agripartners-platform` |
| Product technical documentation | `farabek/agripartners-platform` |
| Deployment and verification automation | `farabek/agripartners-platform` |
| Public grant and funding package | `farabek/agripartners-funding-package` |
| Uzbekistan fiat-only pilot application | `farabek/agripartners-uzbekistan-pilot` (private, separate local-company track) |
| Internal CRM and relationship history | `farabek/agripartners-hq` |
| Outreach templates and active pipelines | `farabek/agripartners-hq` |
| Internal decisions and operating records | `farabek/agripartners-hq` |
| Cross-repository boundaries and public governance | `farabek/agripartners-ecosystem` |

The former public `farabek/agripartners` repository is retired and is not a
canonical home for any artifact. Private repositories are listed for ownership
clarity only; public documents must not present them as externally readable.

## Duplication rule

Do not maintain editable copies of the same artifact in multiple repositories.
Use a short pointer to its canonical location. Public repositories must not link
to private files as if external readers could access them; describe the owner
and access boundary instead.

## Deployment relationship

The production application at <https://agripartners.vercel.app> is deployed
from the private `farabek/agripartners-platform` repository. A deployment is
considered aligned only when its
published build metadata matches a commit in that repository and its smoke
checks pass.
