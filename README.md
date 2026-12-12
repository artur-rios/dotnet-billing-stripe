# ArturRios.Billing.Stripe

`ArturRios.Billing.Stripe` implements `ArturRios.Billing`'s `IBillingProvider` with **Stripe
Billing** (<https://stripe.com>): Checkout Sessions, subscriptions and the customer portal.

Unlike Paddle and Polar, plain Stripe is not a merchant of record: the app's owner is the seller.
Stripe also offers a merchant-of-record service of its own, **Managed Payments**. The package
supports both models, and the app chooses one in its settings. It is new code, written against the
contract the Paddle extraction settles.

The repository also ships **`ArturRios.Billing.Stripe.Gateway`**, which puts Stripe behind
`ArturRios.Billing.Gateway`'s `IPaymentGateway`: the contract Moneta, the owner's billing engine,
charges cards through (Pix through Stripe comes in a later release). It is built first (see
[Roadmap](#roadmap)).

> **Status:** the foundation is in place: the solution, both packages' projects, their test
> projects, CI and the documentation site. Neither package has code yet, and neither is on nuget.org
> until their first release, `0.1.0`.

## What it does

- Implements every operation of `IBillingProvider` over Stripe's API, through Stripe's official .NET
  library, Stripe.net: Checkout Sessions, subscription changes and cancellation (at once or at the
  end of the period), subscription reads, billing portal sessions, prices, and webhooks.
- Sends the app's idempotency key as Stripe's `Idempotency-Key` on every call that creates or
  changes something, and a first-time customer's email as Checkout's `customer_email`.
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

In `ArturRios.Billing.Stripe.Gateway`:

- Takes a card with Stripe's Payment Element and confirms it on the server, to pay, pay and save, or
  save; charges saved cards off-session; reads a confirmation back after 3-D Secure; finds a payment by
  its reference; refunds; reads payments; removes saved cards; starts Pix payments (later release);
  and reads Stripe's events as neutral gateway notifications.
- Refuses to charge a card issued in Brazil in anything but BRL (`billing.card_currency_mismatch`),
  checking the card's country before Stripe is asked, since Stripe charges Brazilian cards in BRL only.
- Registers one account from settings, or one gateway per seller account through
  `StripePaymentGatewayFactory`.
- Never throws for a Stripe answer, and answers Unavailable only when a retry with the same
  idempotency key is safe.

## What it doesn't do

- Store anything, act on events, or hold billing policy: those stay in each app.
- Provide the UI. A Flutter checkout for Stripe belongs in the app or a future Dart package.
- Register for, calculate or file taxes in the direct model: that is the owner's business, not code.
  Stripe Tax, if used, is switched on through the package's settings; the filing stays the owner's.
- Write the apps' terms of service and refund policy, which differ between the two models.
- In the gateway: hold subscriptions, schedules or retries (Moneta does), or offer Pix Automático,
  which Stripe does not offer to Brazilian accounts.

## Family

Both packages belong to the `ArturRios.Billing` family, on Forgejo:

| Repository | Package | Role |
|---|---|---|
| [`dotnet-billing`](https://git.techcraftsmen.net/artur-rios/dotnet-billing) | `ArturRios.Billing` | The provider contract: interface, neutral types, null provider and shared helpers |
| [`dotnet-billing`](https://git.techcraftsmen.net/artur-rios/dotnet-billing) | `ArturRios.Billing.Gateway` | The payment-gateway contract a billing engine (Moneta) uses to move money |
| [`dotnet-billing-testing`](https://git.techcraftsmen.net/artur-rios/dotnet-billing-testing) | `ArturRios.Billing.Testing` | The conformance kit every provider's and gateway's tests run, and the fake gateway |
| [`dotnet-billing-paddle`](https://git.techcraftsmen.net/artur-rios/dotnet-billing-paddle) | `ArturRios.Billing.Paddle` | Paddle Billing, merchant of record; extracted from Heimdall |
| [`dotnet-billing-polar`](https://git.techcraftsmen.net/artur-rios/dotnet-billing-polar) | `ArturRios.Billing.Polar` | Polar, merchant of record |
| [`dotnet-billing-stripe`](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe) | `ArturRios.Billing.Stripe` | Stripe Billing, as the seller or with Managed Payments |
| [`dotnet-billing-stripe`](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe) | `ArturRios.Billing.Stripe.Gateway` | Stripe behind the payment-gateway contract |
| [`dotnet-billing-moneta`](https://git.techcraftsmen.net/artur-rios/dotnet-billing-moneta) | `ArturRios.Billing.Moneta` | Moneta, the owner's billing engine, behind the provider contract |

They are built in this order (decided on 2026-12-12, see the
[Stripe-first billing design](https://git.techcraftsmen.net/artur-rios/moneta-docs/src/branch/develop/docs/superpowers/specs/2026-12-12-stripe-first-billing-design.md)):

1. `dotnet-billing`'s two packages;
2. the conformance kit;
3. this repository's gateway package (M-01, M-06 and M-07 below);
4. Moneta;
5. `ArturRios.Billing.Moneta`;
6. Heimdall.

The Paddle, Polar and Stripe Billing provider packages (M-02 to M-05 here) come after.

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

Stripe has a test mode and a live mode, each with its own keys, prices, coupons and webhook
endpoints. The package takes its mode from the API key: an `sk_test_` key works in test mode, an
`sk_live_` key in live mode. Try it in test mode first, then create the same prices, coupons and
webhook endpoint in live mode, whose ids differ, for production.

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

The price map takes `plan:monthlyPriceId:yearlyPriceId` for each plan and `product:priceId` for
each one-off product, comma-separated; the coupon map takes `code:stripeId` entries, where a
`promo_…` id is a promotion code and any other a coupon.

**The webhook endpoint.** Register one at Stripe, in the key's mode, at the API version the package
pins (the [Technology Stack Document](docs/requirements/Technology%20Stack%20Document.md) names it),
with these events: `checkout.session.completed`, `checkout.session.async_payment_succeeded`,
`checkout.session.async_payment_failed`, `customer.subscription.created`,
`customer.subscription.updated` and `customer.subscription.deleted` (the package reads every
`customer.subscription.*` event it is sent). Its signing secret is `_WEBHOOK_SECRET`, which also keys
the proof that a session's reference is the app's own.

**Checkout styles.** A hosted checkout sends the customer to Stripe's page and back to
`_SUCCESS_URL`; an embedded checkout shows Stripe's checkout in the app's page, which comes back to
`_RETURN_URL`. A checkout in a style whose address is not set is refused with
`billing.style_not_configured`.

**Merchant models and tax.** In the direct model the app's owner is the seller, and Stripe Tax
calculates tax when `_TAX` is `true`. In the managed model Stripe is the merchant of record and
handles tax itself, so `_TAX` must not be `true`. As Stripe documented Managed Payments on
2026-12-10, it is open only to sellers in the locations Stripe lists (Brazil was not one), for
digital products only, each with an eligible tax code, and through Checkout only. **Eligibility for
Managed Payments is Stripe's decision**, not the package's, and an app's terms and refund policy
differ between the two models. The [System Requirements
Document](docs/requirements/System%20Requirements%20Document.md) gives every setting's format and
the overload that takes a ready options object.

### The gateway package

```bash
dotnet add package ArturRios.Billing.Stripe.Gateway
```

```csharp
// One account, from settings read as MYAPP_STRIPE_GATEWAY_*:
services.AddStripePaymentGateway(Environment.GetEnvironmentVariable, "MYAPP");
// Or one gateway per seller account, created from stored credentials:
services.AddStripePaymentGatewayFactory();
```

| Setting | Factory field | Meaning |
|---|---|---|
| `{PREFIX}_STRIPE_GATEWAY_API_KEY` | `api_key` | The secret key, `sk_test_` or `sk_live_`. |
| `{PREFIX}_STRIPE_GATEWAY_PUBLISHABLE_KEY` | `publishable_key` | The publishable key, `pk_test_` or `pk_live_`, in the same mode; the browser's Payment Element uses it. |
| `{PREFIX}_STRIPE_GATEWAY_WEBHOOK_SECRET` | `webhook_secret` | The gateway endpoint's signing secret, `whsec_…`. |
| `{PREFIX}_STRIPE_GATEWAY_CURRENCIES` | `currencies` | The currencies to charge, such as `BRL,USD`. |

The gateway's webhook endpoint is its own, with its own signing secret, registered at the pinned
API version with these events: `payment_intent.succeeded`, `payment_intent.payment_failed`,
`payment_intent.requires_action`, `setup_intent.succeeded`, `setup_intent.setup_failed`,
`refund.created`, `refund.updated`, `refund.failed`, `charge.dispute.created`,
`charge.dispute.updated`, `charge.dispute.closed`, `payment_method.updated`,
`payment_method.automatically_updated` and `payment_method.detached`. Pix, in a later release, must
be activated on the Stripe account. As
Stripe documented on 2026-12-12, a Brazilian account:

- charges cards in about 135 currencies, but Brazilian cards in BRL only;
- takes Visa and Mastercard, but not American Express;
- has a minimum charge of 0.50 BRL, and settles in BRL only;
- pays out 30 days after a domestic card payment, 5 days after an international one, and 2 business
  days after Pix;
- cannot use Pix Automático.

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
against a stubbed Stripe API, and the kit's gateway suites against the gateway package. Before each
release, the gateway is also tried by hand against Stripe's test mode, with the Stripe CLI forwarding
events; manual tests use test-mode keys only. [CONTRIBUTING.md](CONTRIBUTING.md#the-by-hand-test-mode-run)
has the checklist. Every use case is expected to
ship with its tests before its pull request is opened.

## Roadmap

| Milestone | Delivers | Depends on | Issues | Status |
|---|---|---|---|---|
| [M-01 — Foundation](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/119) | The repository, solution, test project wired to the conformance kit, CI scripts, `yggdrasil.yml` and documentation site. | — | 1 | 1 / 1 closed |
| [M-02 — Registration and checkouts](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/120) | An app can register the provider and sell through a checkout: start one, read its state, and cancel it. | M-01 | 4 | 0 / 4 closed |
| [M-03 — Webhooks](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/121) | The provider reads its signed webhooks into neutral subscription and purchase events. | M-01, M-02 | 1 | 0 / 1 closed |
| [M-04 — Subscription management](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/122) | An app can change a subscription's plan or quantity, cancel it, and ask whether the provider canceled it. | M-01, M-02 | 4 | 0 / 4 closed |
| [M-05 — Portal and prices](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/123) | An app can open the customer portal and read the prices of its plans and products. | M-01, M-02 | 2 | 0 / 2 closed |
| [M-06 — Gateway: cards and saved methods](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/133) | A billing engine can register the gateway, take a card with the Payment Element (paying, saving or both, refusing Brazilian cards outside BRL), charge saved cards off-session, read payments and remove saved cards. | M-01 | 4 | 0 / 4 closed |
| [M-07 — Gateway: refunds and notifications](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/134) | A billing engine can refund payments and read Stripe's events as gateway notifications, card-saving and dispute events included. | M-01, M-06 | 2 | 0 / 2 closed |
| [Later releases](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/milestone/136) | Pix through Stripe (UC-15), once Stripe enables Pix on the account. | M-01, M-06 | 1 | 0 / 1 closed |

Build order: M-01, then M-06 and M-07, which Moneta waits on; then M-02 to M-05, the Stripe Billing
provider. The counts are as of when the milestones were created. The milestone pages on Forgejo are the live
view.

## Backlog

### M-01 — Foundation

| Issue | Work | Spec | Status |
|---|---|---|---|
| [#1](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/1) | Project scaffold and initial infrastructure | [Operations & Infrastructure](docs/requirements/Operations%20%26%20Infrastructure%20Document.md) | done |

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

### M-06 — Gateway: cards and saved methods

| Issue | Work | Spec | Status |
|---|---|---|---|
| [#14](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/14) | UC-12 — Register the gateway | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#15](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/15) | UC-13 — Take a card | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#16](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/16) | UC-14 — Charge a saved card | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#17](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/17) | UC-17 — Read a payment and remove a saved card | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |

### M-07 — Gateway: refunds and notifications

| Issue | Work | Spec | Status |
|---|---|---|---|
| [#19](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/19) | UC-16 — Refund a payment | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |
| [#20](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/20) | UC-18 — Read a gateway notification | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |

### Later releases

| Issue | Work | Spec | Status |
|---|---|---|---|
| [#18](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/issues/18) | UC-15 — Start a Pix payment | [Use Case Specification](docs/requirements/Use%20Case%20Specification%20Document.md) | open |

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
published to nuget.org as `ArturRios.Billing.Stripe` and `ArturRios.Billing.Stripe.Gateway`, at one
version, by the owner's version tag. [CONTRIBUTING.md](CONTRIBUTING.md) has the release flow.

## Legal Details

This project is licensed under the [Artur Rios Attribution License](LICENSE). It is free and open source: you may view, use, fork, modify, and extend it,
provided you credit the author, Artur Rios, with a link to
[artur-rios.tech](https://artur-rios.tech) or
[github.com/artur-rios](https://github.com/artur-rios).
