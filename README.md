# ArturRios.Billing.Stripe

`ArturRios.Billing.Stripe` implements `ArturRios.Billing`'s `IBillingProvider` with **Stripe
Billing** (<https://stripe.com>): Checkout Sessions, subscriptions and the customer portal.

Unlike Paddle and Polar, plain Stripe is not a merchant of record: the app's owner is the seller.
Stripe also offers a merchant-of-record service of its own, **Managed Payments**. The package
supports both models, and the app chooses one in its settings. It is new code, written against the
contract the Paddle extraction settles.

> **Status:** specification complete, implementation not started. There is no code yet: this
> repository holds the specification, and `ArturRios.Billing.Stripe` is not on nuget.org until its
> first release, `0.1.0`.

## What it does

- Implements every operation of `IBillingProvider` over Stripe's API, through Stripe's official .NET
  library, Stripe.net: Checkout Sessions, subscription changes and cancellation, subscription reads,
  billing portal sessions, prices, and webhooks.
- Supports both merchant models: **direct** — the app's owner is the seller, with Stripe Tax as an
  option — and **Managed Payments** — Stripe is the merchant of record. Managed Payments is open
  only to sellers in the locations Stripe lists (Brazil was not one on 2026-12-10) and to digital
  products; the package supports it anyway, since it is public on nuget.org and its users decide.
- Sells subscriptions and one-off purchases, with trials, quantities and coupons.
- Offers both checkout styles: **hosted** — Stripe Checkout's page — and **embedded** — Stripe's
  Embedded Checkout opened in the app's own page.
- Verifies the `Stripe-Signature` header against the `now` the caller passes, and maps every
  documented Stripe status to the neutral states.
- Carries the app's reference and its proof in metadata, and reports the reference only when the
  proof verifies.
- Reads its settings under a prefix the app chooses; checks the key's mode; never logs ids, secrets
  or bodies.
- Will document, here once the code exists: test mode and live mode, the API key and webhook signing
  secret, the price-id map, the webhook events to register, and what each merchant model means for
  the app's owner.

## What it doesn't do

- Store anything, act on events, or hold billing policy: those stay in each app.
- Provide the UI. A Flutter checkout for Stripe belongs in the app or a future Dart package.
- Register for, calculate or file taxes in the direct model: that is the owner's business, not code.
  Stripe Tax, if used, is switched on through the package's settings; the filing stays the owner's.
- Write the apps' terms of service and refund policy, which differ between the two models.

## Family

`ArturRios.Billing` is one package of five, each in its own repository on Forgejo:

| Repository | Package | Role |
|---|---|---|
| [`dotnet-billing`](https://git.techcraftsmen.net/artur-rios/dotnet-billing) | `ArturRios.Billing` | The contract: interface, neutral types, null provider and shared helpers |
| [`dotnet-billing-testing`](https://git.techcraftsmen.net/artur-rios/dotnet-billing-testing) | `ArturRios.Billing.Testing` | The conformance kit every provider's tests run |
| [`dotnet-billing-paddle`](https://git.techcraftsmen.net/artur-rios/dotnet-billing-paddle) | `ArturRios.Billing.Paddle` | Paddle Billing, merchant of record; extracted from Heimdall |
| [`dotnet-billing-polar`](https://git.techcraftsmen.net/artur-rios/dotnet-billing-polar) | `ArturRios.Billing.Polar` | Polar, merchant of record |
| [`dotnet-billing-stripe`](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe) | `ArturRios.Billing.Stripe` | Stripe, as the seller or with Managed Payments |

They are built in that order: the contract first, then the conformance kit, then the Paddle package,
which sets the pattern, and then Polar and Stripe.

## Specifications

The package is specified before it is built. Start with the `initial/` documents for context, then
the `requirements/` documents for the normative detail.

| Document | What's in it |
|---|---|
| [Brainstorm](docs/initial/Brainstorm.md) | The original free-form notes this package grew from. |
| [Project Overview](docs/initial/Project%20Overview.md) | What the package is, who it's for, and how success is measured. |
| [Technology Stack](docs/initial/Technology%20Stack.md) | The informal stack decisions. |
| [Workflow](docs/initial/Workflow.md) | How one use case is delivered, step by step. |
| [Business Rules](docs/initial/Business%20Rules.md) | Domain entities, relationships, and the `BR-xx` rules. |
| [Vision Document](docs/requirements/Vision%20Document.md) | Stakeholders, positioning, and the `F-xx` features. |
| [System Requirements Document](docs/requirements/System%20Requirements%20Document.md) | The `FR-<AREA>-xx` and `NFR-xx` requirements, the public API, and traceability. |
| [Use Case Specification Document](docs/requirements/Use%20Case%20Specification%20Document.md) | The `UC-xx` use cases, their flows, and their `AF-xx` alternatives. |
| [Development Workflow Document](docs/requirements/Development%20Workflow%20Document.md) | The normative branch pattern, issue lifecycle, and Definition of Done. |
| [Testing Specification Document](docs/requirements/Testing%20Specification%20Document.md) | How tests are written, named, and run. |
| [Technology Stack Document](docs/requirements/Technology%20Stack%20Document.md) | The single source of truth for every technology and version. |
| [Operations & Infrastructure Document](docs/requirements/Operations%20%26%20Infrastructure%20Document.md) | Layout, configuration, logging, CI, and the `IR-xx` platform requirements. |

## Installation

Prerequisites: the .NET SDK listed in the [Technology Stack
Document](docs/requirements/Technology%20Stack%20Document.md).

Once `0.1.0` is published, add the package from nuget.org:

```bash
dotnet add package ArturRios.Billing.Stripe
```

Register it at start-up with the app's own settings prefix. With the prefix `MYAPP`, the settings
are read as `MYAPP_STRIPE_*`:

```csharp
services.AddStripeBilling(Environment.GetEnvironmentVariable, "MYAPP");
```

| Setting | Meaning |
|---|---|
| `{PREFIX}_STRIPE_API_KEY` | The secret key, `sk_test_` or `sk_live_`; its prefix sets the mode. |
| `{PREFIX}_STRIPE_WEBHOOK_SECRET` | The webhook endpoint's signing secret, `whsec_…`. |
| `{PREFIX}_STRIPE_PRICE_IDS` | The plan map: each plan code and cycle, and each one-off product, to its Stripe price id. |
| `{PREFIX}_STRIPE_MERCHANT_MODEL` | `direct` (the app's owner sells) or `managed` (Stripe's Managed Payments sells). |
| `{PREFIX}_STRIPE_TAX` | Optional: whether Stripe Tax calculates tax in the direct model. |
| `{PREFIX}_STRIPE_COUPON_IDS` | Optional: the coupon map, from the app's coupon codes to Stripe coupon or promotion-code ids. |
| `{PREFIX}_STRIPE_SUCCESS_URL` | Optional: where the hosted checkout returns the customer; needed for the hosted style. |
| `{PREFIX}_STRIPE_RETURN_URL` | Optional: where the embedded checkout returns the customer; needed for the embedded style. |

Managed Payments is open only to the seller locations and digital products Stripe lists; on
2026-12-10 Brazil was not among those locations. Eligibility is Stripe's decision, and an app's
terms and refund policy differ between the two models. The [System Requirements
Document](docs/requirements/System%20Requirements%20Document.md) gives every setting's format and
the overload that takes a ready options object.

## Testing

To work on the package itself, clone it from Forgejo:

```bash
git clone https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe.git
cd dotnet-billing-stripe
```

`dotnet test src/ArturRios.Billing.Stripe.sln` runs the suite described in the [Testing
Specification Document](docs/requirements/Testing%20Specification%20Document.md):

```bash
dotnet test src/ArturRios.Billing.Stripe.sln
```

Every test carries a `Category` trait, so each kind can be run on its own:

| Kind | Command |
|---|---|
| Unit | `dotnet test src/ArturRios.Billing.Stripe.sln --filter "Category=Unit"` |

The suite covers unit tests, the conformance kit included, run once under each merchant model
against a stubbed Stripe API; manual tests use test-mode keys only. Every use case is expected to
ship with its tests before its pull request is opened.

## Roadmap

| Milestone | Delivers | Depends on | Issues | Status |
|---|---|---|---|---|
| [M-01 — Foundation](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/119) | The repository, solution, test project wired to the conformance kit, CI scripts, `yggdrasil.yml` and documentation site. | — | 1 | 0 / 1 closed |
| [M-02 — Registration and checkouts](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/120) | An app can register the provider and sell through a checkout: start one, read its state, and cancel it. | M-01 | 4 | 0 / 4 closed |
| [M-03 — Webhooks](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/121) | The provider reads its signed webhooks into neutral subscription and purchase events. | M-01, M-02 | 1 | 0 / 1 closed |
| [M-04 — Subscription management](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/122) | An app can change a subscription's plan or quantity, cancel it, and ask whether the provider canceled it. | M-01, M-02 | 4 | 0 / 4 closed |
| [M-05 — Portal and prices](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/123) | An app can open the customer portal and read the prices of its plans and products. | M-01, M-02 | 2 | 0 / 2 closed |

The counts are as of when the milestones were created. The milestone pages on Forgejo are the live
view.

## Backlog

### M-01 — Foundation

| Issue | Work | Spec | Status |
|---|---|---|---|
| [#1](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/1) | Project scaffold and initial infrastructure | [Operations & Infrastructure](docs/requirements/Operations%20%26%20Infrastructure%20Document.md) | open |

### M-02 — Registration and checkouts

| Issue | Work | Spec | Status |
|---|---|---|---|
| [#2](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/2) | UC-01 — Register the provider | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#3](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/3) | UC-02 — Start a checkout | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#4](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/4) | UC-03 — Read a checkout's state | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#5](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/5) | UC-04 — Cancel a checkout | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |

### M-03 — Webhooks

| Issue | Work | Spec | Status |
|---|---|---|---|
| [#6](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/6) | UC-11 — Read a webhook | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |

### M-04 — Subscription management

| Issue | Work | Spec | Status |
|---|---|---|---|
| [#7](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/7) | UC-05 — Change a subscription's plan | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#8](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/8) | UC-06 — Change a subscription's quantity | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#9](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/9) | UC-07 — Cancel a subscription | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#10](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/10) | UC-08 — Read whether a subscription is canceled | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |

### M-05 — Portal and prices

| Issue | Work | Spec | Status |
|---|---|---|---|
| [#11](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/11) | UC-09 — Open the customer portal | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#12](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/12) | UC-10 — Read prices | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |

## Contributing

One use case = one branch = one issue = one pull request. The full process — branch naming, issue
status lifecycle, the testing gate, and the Definition of Done — is in the [Development Workflow
Document](docs/requirements/Development%20Workflow%20Document.md).

The home of this repository is Forgejo, at
https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe. A GitHub mirror, when there is one,
is read-only.

## Versioning

Releases follow [Semantic Versioning](https://semver.org/), starting at `0.1.0`, and notable changes
are recorded in `CHANGELOG.md` ([Keep a Changelog](https://keepachangelog.com/)). A release is
published to nuget.org as `ArturRios.Billing.Stripe` by the owner's version tag.

## Legal Details

This project is licensed under the Artur Rios Attribution License, whose `LICENSE` file arrives with
the foundation issue. It is free and open source: you may view, use, fork, modify, and extend it,
provided you credit the author, Artur Rios, with a link to
[artur-rios.tech](https://artur-rios.tech) or
[github.com/artur-rios](https://github.com/artur-rios).
