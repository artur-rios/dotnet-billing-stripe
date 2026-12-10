# Technology Stack Document — ArturRios.Billing.Stripe

## 1. Purpose

This document is the **single source of truth for the technologies used to build
ArturRios.Billing.Stripe** — the runtime platform, language, libraries, cross-cutting concerns,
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
| **ArturRios.Billing.Testing** | `0.1.0` | the test project only | The conformance kit, its stub interface, the programmable `HttpMessageHandler`, the log capture and the fixed clock. |

### 3.2 Third-party

| Package | Version | Used by | Role |
| --- | --- | --- | --- |
| **Stripe.net** | `53.2.1` | the package | Stripe's official .NET library: Checkout Sessions, subscriptions, billing portal sessions, prices, and webhook verification through `EventUtility`. Its types never leave the package. |
| **Microsoft.Extensions.DependencyInjection.Abstractions** | latest stable at implementation time | the package | `IServiceCollection`, for `AddStripeBilling(...)`. |
| **Microsoft.Extensions.Http** | latest stable at implementation time | the package | `IHttpClientFactory`, whose `HttpClient` Stripe.net's `SystemNetHttpClient` wraps, with the factory's default loggers removed. |
| **Microsoft.Extensions.Logging.Abstractions** | latest stable at implementation time | the package | `ILogger<T>`, for the package's own log lines. |

---

## 4. Stripe API

| Concern | Choice |
| --- | --- |
| API version | **`2025-03-31.basil` or later** — the version Stripe.net `53.2.1` pins, confirmed against Stripe.net's source at implementation time. Managed Payments requires `2025-03-31.basil` or later. |
| Endpoints | Stripe's API at `https://api.stripe.com`, through Stripe.net; test mode and live mode are chosen by the key, not by the address. |
| Webhook endpoint version | The app registers its webhook endpoint at the same API version the package pins, so event payloads match the types Stripe.net reads. |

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
| Test framework | xUnit v3 (`xunit.v3.mtp-off`) | `4.0.3` | Test classes, `[Fact]`/`[Theory]`, `[Trait("Category", "Unit")]`. |
| Test adapter | `xunit.runner.visualstudio` | `4.0.1` | Runs xUnit v3 under `dotnet test`. |
| Test SDK | `Microsoft.NET.Test.Sdk` | `18.12.0` | The `dotnet test` host. |
| Coverage collector | `coverlet.collector` | `10.1.1` | `--collect:"XPlat Code Coverage"` in `ci/coverage.sh`. |
| Coverage report | ReportGenerator (`dotnet-reportgenerator-globaltool`) | `5.6.0` | HTML report built by `ci/coverage.sh`, served by the docs site. |
| Conformance and test doubles | ArturRios.Billing.Testing | see §3.1 | The conformance suite, run under both merchant models; the programmable `HttpMessageHandler` the Stripe stub is built on. |
| Webhook signing in tests | Stripe.net `EventUtility.GenerateSignatureHeader` | see §3.2 | Signs recorded payloads at a timestamp the test chooses. |

---

## 8. Version Summary

| Category | Package / Tool | Version |
| --- | --- | --- |
| Platform | .NET (`net10.0`) | `10` |
| SDK | .NET SDK | `10.0.404` |
| Language | C# | `latest` |
| First-party | ArturRios.Billing | `0.1.0` |
| First-party (tests) | ArturRios.Billing.Testing | `0.1.0` |
| Provider SDK | Stripe.net | `53.2.1` |
| Provider API | Stripe API version | `2025-03-31.basil` or later, as Stripe.net pins it |
| Extensions | Microsoft.Extensions.DependencyInjection.Abstractions | latest stable at implementation time |
| Extensions | Microsoft.Extensions.Http | latest stable at implementation time |
| Extensions | Microsoft.Extensions.Logging.Abstractions | latest stable at implementation time |
| Testing | xunit.v3.mtp-off | `4.0.3` |
| Testing | xunit.runner.visualstudio | `4.0.1` |
| Testing | Microsoft.NET.Test.Sdk | `18.12.0` |
| Testing | coverlet.collector | `10.1.1` |
| Testing | ReportGenerator | `5.6.0` |
