# Technology Stack — ArturRios.Billing.Stripe

## Platform & Language

C# on .NET 10 (`net10.0`), matching `ArturRios.Billing` and the other `ArturRios.*` libraries.

## Application Type

Two class libraries, shipped as two NuGet packages from one tag: `ArturRios.Billing.Stripe`, which
references `ArturRios.Billing`, and `ArturRios.Billing.Stripe.Gateway`, which references
`ArturRios.Billing.Gateway`. An app registers the first with `AddStripeBilling(...)`; Moneta registers
the second with `AddStripePaymentGateway(...)` or its factory, `AddStripePaymentGatewayFactory()`.

## Data Storage

None.

## Data Access

None. The package talks to Stripe through **Stripe.net** (NuGet `Stripe.net`), Stripe's official .NET
library, with its HTTP client built on `IHttpClientFactory` and the factory's default loggers removed,
and with Stripe's API version pinned by Stripe.net (`2026-11-18.endive` for Stripe.net 53.2.1, checked
2026-12-12), later than the `2025-03-31.basil` Managed Payments requires.

## Authentication

- **To Stripe:** the secret API key. A test-mode key starts `sk_test_`, a live one `sk_live_`.
- **From Stripe:** webhooks are authenticated by the `Stripe-Signature` header (`t=…,v1=…`), an
  HMAC-SHA256 of `"{t}.{body}"` under the endpoint's signing secret (`whsec_…`).
- **Reference proof:** the core's signing feature, keyed from the webhook signing secret.
- **The gateway** uses its own secret key and signing secret the same way, plus the account's
  publishable key (`pk_test_…` or `pk_live_…`), which the browser's Payment Element needs.

## Testing

xUnit v3, `[Trait("Category", ...)]` and Given-When-Then names, as in `dotnet-jwt` and the Paddle
package. Unit tests run with recorded payloads and a stubbed HTTP client; the
`ArturRios.Billing.Testing` conformance kit runs against the same stub, under both merchant models, and
its gateway suites run against the gateway package's stub. Before a release, the gateway is also tried
by hand against Stripe's test mode, with the Stripe CLI forwarding events.
Manual tests use test-mode keys only.

## External Dependencies

- **Stripe's API** — test mode and live mode, with **Stripe Tax** and **Managed Payments** where the
  app's settings switch them on.
- **Stripe.js** — loaded by the app's page for Embedded Checkout, and by Moneta's page for the Payment
  Element; not referenced by either package.
- **`ArturRios.Billing.Gateway`** — the gateway contract.
- **Stripe.net** — the official .NET library.
- **`ArturRios.Billing`** — the contract.
- **`ArturRios.Billing.Testing`** — test-only.
- The .NET extension libraries for dependency injection, `IHttpClientFactory` and logging.

## Deployment

Published to **nuget.org** from `0.1.0`, by the owner's version tag, through the yggdrasil catalog's
`publish.nuget` step. CI on Jenkins through `yggdrasil.yml`; adding the repository to the catalog is the
owner's step. A Hugo documentation site under `docs/`, as in `dotnet-jwt`. Home on Forgejo
(`git.techcraftsmen.net/artur-rios/dotnet-billing-stripe`), with a read-only GitHub mirror the owner
sets up.
