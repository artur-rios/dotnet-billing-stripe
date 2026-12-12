# Vision Document — ArturRios.Billing.Stripe

## 1. Introduction

### 1.1 Purpose

This document establishes why `ArturRios.Billing.Stripe` exists and what it does, at altitude. The
package implements `ArturRios.Billing`'s provider-neutral `IBillingProvider` with **Stripe Billing**:
Checkout Sessions, subscriptions, the customer portal, prices and webhooks. An app that codes against
`ArturRios.Billing` registers this package at start-up to sell through Stripe, under either merchant
model Stripe offers.

The repository's second package, **`ArturRios.Billing.Stripe.Gateway`**, implements
`ArturRios.Billing.Gateway`'s `IPaymentGateway` with Stripe's PaymentIntents, SetupIntents, the Payment
Element, off-session charges, refunds, disputes and Pix. A billing engine, Moneta first, registers it to
move money through Stripe while keeping subscriptions, schedules and retries itself. It is built first.

### 1.2 Scope

**In scope:**

- Every operation of `IBillingProvider` over Stripe's API, through Stripe.net.
- Both merchant models: **direct**, where the app's owner is the seller (with Stripe Tax as an option),
  and **Managed Payments**, where Stripe is the merchant of record. The app chooses one in its settings.
- Subscriptions and one-off purchases, with quantities and coupons; trials configured on Stripe prices
  and reported by the package.
- Both checkout styles: **hosted** (Stripe Checkout's page) and **embedded** (Stripe's Embedded Checkout
  in the app's page), chosen on each checkout.
- Webhook verification against the caller's `now`, and mapping of every documented Stripe status to the
  neutral states.
- The app's reference and its proof carried in Stripe metadata.
- A README for setting up Stripe in test mode and live, registering the webhook endpoint, and
  understanding each merchant model.
- In the gateway package: taking a card with the Payment Element and confirming it on the server, to
  pay, pay and save, or save; charging saved cards off-session; Pix; refunds; reading payments; removing
  saved cards; reading Stripe's events as gateway notifications; one account from settings, or one per
  seller through a factory; and refusing to charge a Brazilian card in anything but BRL.

**Out of scope:**

- Storing anything, acting on events, or holding billing policy: those stay in each app.
- The UI: a Flutter checkout for Stripe belongs in the app or a future Dart package.
- Registering for, calculating or filing taxes in the direct model; the package can switch Stripe Tax on,
  and the filing stays the owner's.
- The apps' terms of service and refund policy, which differ between the two models.
- Checking whether a seller is eligible for Managed Payments: Stripe decides that.
- In the gateway: subscriptions, schedules, retries, dunning and receipts, which Moneta holds; Pix
  Automático, which Stripe does not offer to Brazilian accounts; and the payment page itself, which is
  Moneta's.

### 1.3 Definitions and Acronyms

| Term | Definition |
| --- | --- |
| **Merchant of record** | The party that legally sells to the customer, collects and remits tax, and issues the invoice. |
| **Merchant model** | Who the merchant of record is: **direct** (the app's owner) or **managed** (Stripe, through Managed Payments). |
| **Managed Payments** | Stripe's merchant-of-record service, switched on per Checkout Session. |
| **Stripe Tax** | Stripe's tax calculation, used in the direct model when the app turns it on. |
| **Checkout Session** | Stripe's checkout object, in `subscription` or `payment` mode, with a `hosted_page` or `embedded_page` UI mode. |
| **Price id** | Stripe's `price_…` id: a recurring price for a plan and cycle, or a one-time price for a one-off product. |
| **Plan map** | The `_PRICE_IDS` setting: each plan code and cycle, and each product code, to its Stripe price id. |
| **Coupon map** | The `_COUPON_IDS` setting: each of the app's coupon codes to a Stripe coupon or promotion-code id. |
| **Reference** | The app's own identifier for whoever pays, an opaque string of at most 200 characters. |
| **Reference proof** | The HMAC that proves the app itself opened the checkout carrying a reference. |
| **Signing secret** | The webhook endpoint's `whsec_…` secret; it authenticates webhooks and keys the reference proof. |
| **Test mode / live mode** | Stripe's two modes, chosen by the API key: `sk_test_` or `sk_live_`. |
| **Conformance kit** | `ArturRios.Billing.Testing`: the contract tests every provider package runs. |
| **Billing result** | `BillingResult<T>`: Ok with a value, Rejected with an error code, or Unavailable. |

---

## 2. Problem Statement

An app selling through merchant-of-record providers only (Paddle, Polar) depends on their domain
reviews: Paddle has rejected Heimdall's repeatedly. Stripe is the most widely accepted payment platform,
supports accounts based in Brazil, and through Managed Payments can also act as merchant of record, for
sellers in the locations it lists. Without a Stripe implementation behind the same contract, an app
that wants Stripe must write its own integration, outside the contract, and lose the ability to switch
provider by configuration.

---

## 3. Product Position Statement

| Attribute | Description |
| --- | --- |
| **For** | .NET apps that sell subscriptions or one-off purchases through `ArturRios.Billing` |
| **Who** | need Stripe as their payment provider, as the seller themselves or with Stripe as merchant of record |
| **The ArturRios.Billing.Stripe** | Is a provider package for a provider-neutral billing contract |
| **That** | puts Stripe behind `IBillingProvider`, so the app's billing code does not change with the provider |
| **Unlike** | a hand-written Stripe integration inside each app, tied to Stripe's types |
| **Our product** | supports both merchant models and both checkout styles, never throws, never logs ids, and passes the same conformance kit as the Paddle and Polar packages |

---

## 4. Stakeholders

| Stakeholder | Role | Concern |
| --- | --- | --- |
| The owner (Artur Rios) | Maintainer and first user | A third provider option under either legal model, consistent with the rest of the family. |
| App authors (the owner's .NET APIs, and anyone using the package from nuget.org) | Consumers | Registering Stripe under their own setting prefix and switching provider without code changes. |
| The apps' customers | Payers | Being charged what the checkout showed, with coupons and quantities applied. |
| Stripe | External payment provider | Receives the calls and sends the webhooks; decides Managed Payments eligibility. |
| The other provider packages (Paddle, Polar) | Siblings | Behaving alike, as checked by the shared conformance kit. |
| Moneta, the owner's billing engine | Consumer of the gateway package | Charging cards and Pix through Stripe per seller account, with outcomes it can retry safely. |
| The owner as seller | An individual on a Stripe Brasil account | Selling in BRL to Brazil and USD elsewhere, with no Brazilian card charged in USD. |

---

## 5. High-Level Architecture

```mermaid
C4Context
    title ArturRios.Billing.Stripe — Context Diagram

    System_Ext(app, "Consuming app", "A .NET API coding against IBillingProvider")
    System(pkg, "ArturRios.Billing.Stripe", "IBillingProvider over Stripe, through Stripe.net")
    System_Ext(core, "ArturRios.Billing", "The neutral contract and helpers")
    System_Ext(stripe, "Stripe", "Checkout, subscriptions, portal, prices, webhooks")

    Rel(app, pkg, "Registers and calls")
    Rel(pkg, core, "Implements")
    Rel(pkg, stripe, "Calls the API")
    Rel(stripe, app, "Sends webhooks, which the app passes to ReadWebhook")
    System_Ext(engine, "Billing engine", "Moneta, coding against IPaymentGateway")
    System(gwp, "ArturRios.Billing.Stripe.Gateway", "IPaymentGateway over Stripe, through Stripe.net")
    System_Ext(gwc, "ArturRios.Billing.Gateway", "The payment-gateway contract")
    Rel(engine, gwp, "Registers, creates per account, and calls")
    Rel(gwp, gwc, "Implements")
    Rel(gwp, stripe, "Calls the API")
```

---

## 6. Core Features

| ID | Feature | Description |
| --- | --- | --- |
| F-01 | Registration and settings | Read Stripe's settings under the app's prefix, check the key's mode and the secret's form, parse the plan and coupon maps, and register the provider without a network call. |
| F-02 | Stripe call results | Turn every Stripe answer into Ok, Rejected or Unavailable, never throw, and never log ids or secrets. |
| F-03 | Checkouts | Start subscription and purchase checkouts in either style and either merchant model, with quantities and coupons; read and cancel them. |
| F-04 | Subscription management | Change a subscription's plan or quantity, cancel it, read whether it is canceled, and map its status to the neutral states. |
| F-05 | Customer portal | Open Stripe's billing portal for a customer. |
| F-06 | Prices | Read every mapped price's amount in each of its currencies. |
| F-07 | Webhook reading | Authenticate a webhook against `now`, and read subscriptions and one-off purchases from it, with the verified reference. |
| F-08 | Gateway registration and results | Register the gateway from settings or per account through a factory, check the keys, and turn every Stripe answer into Succeeded, Declined, NeedsCustomer or Unavailable, never throwing or logging secrets. |
| F-09 | Card entry and confirmation | Give the Payment Element what it needs, and confirm the typed card on the server to pay, pay and save, or save, refusing Brazilian cards outside BRL. |
| F-10 | Saved methods and payments | Charge saved cards off-session, read payments, and remove saved cards. |
| F-11 | Pix *(later release)* | Start a Pix payment and answer its QR code. |
| F-12 | Refunds | Refund a payment, whole or in part. |
| F-13 | Gateway notifications | Verify Stripe's events against `now` and read them as neutral gateway events. |

---

## 7. Domain Model Overview

```mermaid
erDiagram
    STRIPE_OPTIONS ||--|{ PLAN_MAP_ENTRY : "maps codes"
    STRIPE_OPTIONS ||--o{ COUPON_MAP_ENTRY : "maps coupons"
    PLAN_MAP_ENTRY ||--|| STRIPE_PRICE : "names"
    CHECKOUT_SESSION }o--|| STRIPE_PRICE : "sells"
    CHECKOUT_SESSION ||--o| SUBSCRIPTION : "creates"
    SUBSCRIPTION ||--|| SUBSCRIPTION_ITEM : "holds"
    SUBSCRIPTION_ITEM }o--|| STRIPE_PRICE : "bills"
    SUBSCRIPTION }o--|| CUSTOMER : "belongs to"
    EVENT ||--o| SUBSCRIPTION : "is about"
    EVENT ||--o| CHECKOUT_SESSION : "is about"
    STRIPE_OPTIONS {
        string ApiKey
        string WebhookSecret
        string MerchantModel
        bool Tax
    }
    CHECKOUT_SESSION {
        string Id
        string Mode
        string UiMode
        string Status
        string PaymentStatus
    }
    SUBSCRIPTION {
        string Id
        string Status
        bool CancelAtPeriodEnd
    }
```

A subscription the package creates holds exactly one item, whose price names the plan and cycle. The
package keeps no record of any of these: Stripe holds them, and the app holds whatever it needs. Every
id is Stripe's own (`cs_…`, `sub_…`, `cus_…`, `price_…`, `evt_…`); the app's codes and reference travel
beside them in metadata.

---

## 8. Roles Hierarchy

The package has no roles: the app that registers it holds every operation. Authenticity is checked
cryptographically instead — the webhook signature, the reference proof and the key's mode — as
[System Requirements §7](System%20Requirements%20Document.md#7-authorization-matrix) lists.

---

## 9. Constraints

- The platform is fixed by the [Technology Stack Document](Technology%20Stack%20Document.md): .NET, and
  Stripe.net for every Stripe call.
- Stripe.net's types never appear in the neutral contract.
- The package never throws for a Stripe answer or a network failure, and never logs an id, key, secret,
  body or real path.
- Webhooks are verified against the `now` the caller passes, never the system clock.
- Managed Payments needs a Stripe API version no earlier than the one the Technology Stack Document
  names, works only through Checkout, and is open only to the sellers and products Stripe lists; the
  package does not check eligibility.
- Tests never use live keys; manual tests use test mode.
- The gateway charges a Brazilian card only in BRL, checking the card's country itself before Stripe
  is asked to charge it.
- The gateway's reference travels unsigned in metadata; notifications are trusted by their signature.
- The core's business rules (`ArturRios.Billing`'s `docs/initial/Business Rules.md`) all apply.

---

## 10. Success Criteria

- Every fact about Stripe's API the design rests on was checked against Stripe's documentation, and the
  points left open are confirmed at implementation time, before the code that depends on them.
- No public member of the package exposes a Stripe.net type.
- The package passes the `ArturRios.Billing.Testing` conformance kit under both merchant models.
- Every use case's main flow and alternative flows have passing tests.
- The gateway package passes the kit's gateway suites, and its by-hand run against Stripe's test mode
  passes before each release.
- `0.1.0` is published on nuget.org with every feature above, and the README covers setup in test and
  live mode, the webhook endpoint, and both merchant models with Managed Payments' limits.
