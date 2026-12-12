# Technology Stack Document — ArturRios.Billing.Stripe

## 1. Purpose

This document is the **single source of truth for the technologies used to build
ArturRios.Billing.Stripe** and **ArturRios.Billing.Stripe.Gateway** — the runtime platform, language, libraries, cross-cutting concerns,
and testing tools, together with the version each is pinned to and the role it plays.

Every other document in this folder **references this document** for technical choices instead of
restating them, so that:

- The domain documents ([Vision](Vision%20Document.md),
  [System Requirements](System%20Requirements%20Document.md),
  [Use Case Specification](Use%20Case%20Specification%20Document.md)) stay focused on *what* the
  package does.
- The [Operations & Infrastructure Document](Operations%20%26%20Infrastructure%20Document.md) stays
  focused on the repository's structure and delivery.
- The [Testing Specification Document](Testing%20Specification%20Document.md) stays focused on *how*
  to test.
- Technology versions and roles are maintained in exactly **one** place.

> **Rule:** when a technology choice changes, it changes here first. Other documents link to this one
> rather than duplicating the detail.

Versions were taken on 2026-12-10 from `dotnet-jwt`, the house reference library, and from NuGet.
Renovate (`renovate.json`) keeps them current after that; a version it moves changes here in the same
pull request.

The `Microsoft.Extensions.*` packages are pinned at the foundation to `10.0.16`, the `net10.0` servicing
line `ArturRios.Billing` and `ArturRios.Billing.Testing` 0.1.0 use, rather than the `11.0` line: the
packages target `net10.0`, and one line across the family keeps an app from mixing both. The test
adapter and framework take the versions Renovate had moved `dotnet-billing` to.

---

## 2. Platform & Language

| Concern | Choice | Notes |
| --- | --- | --- |
| Runtime / framework | **.NET 10** | Targeted as `net10.0`, matching `ArturRios.Billing` and every `ArturRios.*` library. |
| SDK | **.NET SDK 10.0.404** | The version of the CI image `mcr.microsoft.com/dotnet/sdk:10.0.404`, pinned by digest in `yggdrasil.yml`. |
| Language | **C#, `LangVersion latest`** | Tracks the newest language version the SDK supports, as `dotnet-jwt` does. |
| Language features | Nullable reference types; XML documentation file generated | Project-wide, in the packed project and the test project. |

---

## 3. Libraries

### 3.1 First-party

| Package | Version | Used by | Role |
| --- | --- | --- | --- |
| **ArturRios.Billing** | `0.1.0` | the package | The contract: `IBillingProvider`, the neutral records and enums, `ReferenceProof`, `PrefixedSettings`, `PlanMap`, `CouponMap`, `CheckoutRequestValidator`, `BillingErrorCodes`. |
| **ArturRios.Billing.Gateway** | `0.1.0` | the gateway package | The gateway contract: `IPaymentGateway`, `ICardGateway`, `IPixGateway`, `IPaymentGatewayFactory`, the gateway records, `GatewayRequestValidator` and `GatewayErrorCodes`. Released with `ArturRios.Billing`, at the same version. |
| **ArturRios.Billing.Testing** | `0.1.0` | the test projects only | The conformance kit, its stub interface, the programmable `HttpMessageHandler`, the log capture and the fixed clock. |

### 3.2 Third-party

| Package | Version | Used by | Role |
| --- | --- | --- | --- |
| **Stripe.net** | `53.2.1` | both packages | Stripe's official .NET library: Checkout Sessions, subscriptions, billing portal sessions and prices for the provider; confirmation tokens, PaymentIntents, SetupIntents, customers, PaymentMethods and refunds for the gateway; webhook verification through `EventUtility` for both. Its types never leave either package. Latest stable on nuget.org on 2026-12-12. |
| **Microsoft.Extensions.DependencyInjection.Abstractions** | `10.0.16` | both packages | `IServiceCollection`, for `AddStripeBilling(...)`, `AddStripePaymentGateway(...)` and `AddStripePaymentGatewayFactory()`. |
| **Microsoft.Extensions.Http** | `10.0.16` | both packages | `IHttpClientFactory`, whose `HttpClient` Stripe.net's `SystemNetHttpClient` wraps, with the factory's default loggers removed. |
| **Microsoft.Extensions.Logging.Abstractions** | `10.0.16` | both packages | `ILogger<T>`, for each package's own log lines. |

---

## 4. Stripe API

| Concern | Choice |
| --- | --- |
| API version | **`2026-11-18.endive`**, the version Stripe.net `53.2.1` pins (checked 2026-12-12); Managed Payments requires `2025-03-31.basil` or later, which it is. |
| Endpoints | Stripe's API at `https://api.stripe.com`, through Stripe.net; test mode and live mode are chosen by the key, not by the address. |
| Webhook endpoint version | The app registers its webhook endpoint at the same API version the package pins, so event payloads match the types Stripe.net reads. The gateway's endpoint is a separate one, with its own signing secret. |
| Browser library | **Stripe.js** with the Payment Element, loaded by the engine's page, never by either package; the gateway gives it the publishable key and its options (SRD §4.8). |
| Retries | Stripe.net's automatic network retries are turned off in the gateway; the engine retries with the same idempotency key. |

### 4.1 Facts Checked on 2026-12-12

The gateway's design rests on these facts from Stripe's documentation. Recheck each at implementation
time, before the code that depends on it.

| Fact | Source |
| --- | --- |
| A Payment Element payment or setup is finalized on the server with a confirmation token (`ctoken_…`, single use, expires after 12 hours); `GET /v1/confirmation_tokens/{id}` shows the card's `payment_method_preview.card.country`, brand, last four digits and expiry before anything is charged; `requires_action` is finished in the browser with `handleNextAction`. | <https://docs.stripe.com/payments/finalize-payments-on-the-server?platform=web&type=payment>, <https://docs.stripe.com/payments/finalize-payments-on-the-server?platform=web&type=setup>, <https://docs.stripe.com/api/confirmation_tokens/object> |
| A Brazilian account charges cards in about 135 currencies, but "you can only charge Brazilian cards in BRL", with no documented error code for trying; American Express is not supported; the minimum charge is 0.50 BRL; settlement is in BRL only. | <https://docs.stripe.com/currencies?country=BR> |
| Payouts on a Brazilian account come 30 days after a domestic card payment, 5 after an international one, and 2 business days after Pix. | <https://docs.stripe.com/payouts?country=BR> |
| Off-session charges use `off_session=true` and `confirm=true`; a failure is HTTP 402 with the PaymentIntent left `requires_payment_method`; `card_declined` carries a `decline_code`; `authentication_required` means bringing the customer back to `confirmPayment` with the client secret. | <https://docs.stripe.com/payments/save-and-reuse> |
| Error types and statuses: `api_error` (5xx, unknown outcome), `rate_limit` (429), `lock_timeout` and `idempotency_error` (409); Stripe.net raises `StripeException` with the error's type, code and decline code. | <https://docs.stripe.com/error-handling?lang=dotnet>, <https://docs.stripe.com/rate-limits> |
| Pix is available to Brazilian accounts as the `pix` payment method type, in BRL, once activated in the Dashboard; the expiry is `expires_after_seconds` (60 to 1,209,600, default 14,400) or `expires_at`; the code is shown from the `pix_display_qr_code` next action (`data`, `image_url_png`, `expires_at`); an expired code fails the PaymentIntent. Whether individual (CPF) accounts may use it is not documented. | <https://docs.stripe.com/payments/pix>, <https://docs.stripe.com/payments/pix/accept-a-payment?payment-ui=direct-api> |
| Pix Automático is described for developers, but Stripe's support pages say it is not available to Brazilian accounts. | <https://docs.stripe.com/payments/pix/pix-automatico>, <https://support.stripe.com/questions/how-to-enable-pix-as-a-payment-method-in-brazil>, <https://support.stripe.com/questions/accepted-payment-methods-in-brazil> |
| Refund statuses are `pending`, `requires_action`, `succeeded`, `failed` and `canceled`, with the events `refund.created`, `refund.updated` and `refund.failed`; disputes send `charge.dispute.created`, `.updated` and `.closed` and name their PaymentIntent. | <https://docs.stripe.com/refunds>, <https://docs.stripe.com/api/events/types>, <https://docs.stripe.com/api/disputes/object> |
| `Stripe-Signature` carries `t=` and one or more `v1=` signatures of `"{t}.{body}"`; the default tolerance is 300 seconds; Stripe.net's `EventUtility` has an overload taking the current time. | <https://docs.stripe.com/webhooks> |
| `Idempotency-Key` takes up to 255 characters, is kept at least 24 hours, and replays the first answer, even a 500; the same key with other parameters is an `idempotency_error`. | <https://docs.stripe.com/api/idempotent_requests> |
| A concurrent request with the same key fails with `idempotency_key_in_use`; a request refused before execution (validation, a concurrent conflict) is not saved and may be retried. | <https://docs.stripe.com/error-codes>, <https://docs.stripe.com/api/idempotent_requests> |
| PaymentIntents can be searched by metadata (`metadata['key']:'value'`); "under normal operating conditions, data is searchable in under 1 minute", search is not for read-after-write flows, and it is unavailable to businesses in India only. | <https://docs.stripe.com/search> |
| SetupIntents send `setup_intent.succeeded`, `setup_intent.setup_failed` and `setup_intent.requires_action`; a dispute event's object is the Dispute, which names its PaymentIntent. | <https://docs.stripe.com/api/events/types> |
| A price's `currency_options` is a map, keyed by currency code, of the price defined in each other currency; it is not returned unless requested with the `expand` parameter. The shape of each option (its `unit_amount`) is not shown on that page: confirm it at implementation time. | <https://docs.stripe.com/api/prices/object> |
| Stripe.net `53.2.1` is the latest stable version, and pins `2026-11-18.endive`. | <https://api.nuget.org/v3-flatcontainer/stripe.net/index.json>, <https://docs.stripe.com/sdks/set-version?lang=dotnet> |

---

## 5. Data Access

The package stores nothing. Every read and write goes to Stripe's API through Stripe.net, over an
`HttpClient` created by `IHttpClientFactory`.

| Concern | Choice | Version |
| --- | --- | --- |
| Stripe API client | **Stripe.net** `StripeClient` over `SystemNetHttpClient` | see §3.2 |
| HTTP client lifetime | `IHttpClientFactory` named client | see §3.2 |

The provider talks to one internal gateway over `StripeClient`, so the unit tests replace the HTTP
handler underneath it with the conformance kit's programmable handler and exercise the real Stripe.net
serialization.

---

## 6. Cross-Cutting Technologies

| Concern | Technology | Version | How it is used |
| --- | --- | --- | --- |
| Input validation | `CheckoutRequestValidator` (ArturRios.Billing) | see §3.1 | Every checkout request is checked before any call; refusals carry `billing.` error codes. |
| Logging | Microsoft.Extensions.Logging.Abstractions | see §3.2 | Operation name, HTTP status and Stripe's error code only; never ids, keys, secrets, bodies or real paths. |
| Webhook authentication | Stripe.net `EventUtility` | see §3.2 | The overload taking `utcNow` (Unix seconds), fed from the caller's `now`, with a 300-second tolerance. |
| Reference proof | `ReferenceProof` (ArturRios.Billing) | see §3.1 | Signs and verifies the reference under a key derived from the webhook signing secret. |
| Error / result model | `BillingResult<T>` (ArturRios.Billing) | see §3.1 | Every call answers Ok, Rejected or Unavailable; Stripe.net exceptions are caught and mapped. |
| Configuration | `PrefixedSettings` (ArturRios.Billing) | see §3.1 | Settings read as `{PREFIX}_STRIPE_<NAME>` through a function the app supplies, or a ready `StripeOptions`. |

---

## 7. Testing Technologies

These are the technologies mandated for tests. **How** they are applied is defined in the
[Testing Specification Document](Testing%20Specification%20Document.md); this section is the canonical
list of the tools and versions.

| Concern | Technology | Version | How it is used |
| --- | --- | --- | --- |
| Test framework | xUnit v3 (`xunit.v3.mtp-off`) | `4.0.4` | Test classes, `[Fact]`/`[Theory]`, `[Trait("Category", "Unit")]`. |
| Test adapter | `xunit.runner.visualstudio` | `4.0.2` | Runs xUnit v3 under `dotnet test`. |
| Test SDK | `Microsoft.NET.Test.Sdk` | `18.12.0` | The `dotnet test` host. |
| Coverage collector | `coverlet.collector` | `10.1.1` | `--collect:"XPlat Code Coverage"` in `ci/coverage.sh`. |
| Coverage report | ReportGenerator (`dotnet-reportgenerator-globaltool`) | `5.6.0` | HTML report built by `ci/coverage.sh`, served by the docs site. |
| Conformance and test doubles | ArturRios.Billing.Testing | see §3.1 | The provider suite, run under both merchant models, and the gateway suites, run against the gateway package; the programmable `HttpMessageHandler` both Stripe stubs are built on. |
| By-hand release checks | Stripe test mode and the Stripe CLI (`stripe listen --forward-to`) | latest at release time | The gateway's run before a release (FR-GR-21); never in CI. |
| Webhook signing in tests | Stripe.net `EventUtility.GenerateSignatureHeader` | see §3.2 | Signs recorded payloads at a timestamp the test chooses. |

---

## 8. Version Summary

| Category | Package / Tool | Version |
| --- | --- | --- |
| Platform | .NET (`net10.0`) | `10` |
| SDK | .NET SDK | `10.0.404` |
| Language | C# | `latest` |
| First-party | ArturRios.Billing | `0.1.0` |
| First-party | ArturRios.Billing.Gateway | `0.1.0` |
| First-party (tests) | ArturRios.Billing.Testing | `0.1.0` |
| Provider SDK | Stripe.net | `53.2.1` |
| Provider API | Stripe API version | `2026-11-18.endive`, as Stripe.net pins it |
| Extensions | Microsoft.Extensions.DependencyInjection.Abstractions | `10.0.16` |
| Extensions | Microsoft.Extensions.Http | `10.0.16` |
| Extensions | Microsoft.Extensions.Logging.Abstractions | `10.0.16` |
| Testing | xunit.v3.mtp-off | `4.0.4` |
| Testing | xunit.runner.visualstudio | `4.0.2` |
| Testing | Microsoft.NET.Test.Sdk | `18.12.0` |
| Testing | coverlet.collector | `10.1.1` |
| Testing | ReportGenerator | `5.6.0` |
