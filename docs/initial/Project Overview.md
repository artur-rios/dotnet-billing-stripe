# Project Overview — ArturRios.Billing.Stripe

## What This Is

`ArturRios.Billing.Stripe` implements `ArturRios.Billing`'s `IBillingProvider` with **Stripe Billing**
(<https://stripe.com>): Checkout Sessions, subscriptions and the customer portal.

Unlike Paddle and Polar, plain Stripe is **not** a merchant of record: the app's owner is the seller.
Stripe also offers a merchant-of-record service of its own, **Managed Payments**. The package supports
**both models**, and the app chooses one in its settings.

Since 2026-12-12 the repository also holds a second package, **`ArturRios.Billing.Stripe.Gateway`**,
which puts Stripe behind `ArturRios.Billing.Gateway`'s `IPaymentGateway`: the contract Moneta, the
owner's billing engine, charges through. The owner sells as an individual on a Stripe Brasil account, in
BRL to customers in Brazil and USD to everyone else. That package is built first.

Unlike the Paddle package, this is **new code**, written against the contract the Paddle extraction
settles, and following the Paddle package's pattern for settings, results, logging and tests.

## The Problem

An app with only merchant-of-record providers (Paddle, Polar) depends on their reviews. Stripe is the
most widely accepted payment platform, it supports accounts based in Brazil, and through Managed
Payments it can also act as merchant of record. Having it behind the same interface gives an app a
third option, under either legal model.

## Who It's For

| Consumer | What it needs |
|---|---|
| **The owner's .NET APIs** (Heimdall, Fortuna, Cerberus and the ones after them) | Stripe behind `IBillingProvider`, under their own setting prefix, as the seller or with Stripe as merchant of record. |
| **Moneta** | Stripe behind `IPaymentGateway`: take a card in the browser, charge it, save it and charge it again off-session, Pix, refunds, disputes and notifications, per seller account through a factory. |
| **App authors** | A README that says how to set up Stripe in test mode and live, register the webhook endpoint, and what each model means for them. |

## What It Does

- Implements every operation of `IBillingProvider` over Stripe's API, through Stripe's official .NET
  library, Stripe.net: Checkout Sessions, subscription changes and cancellation, subscription reads,
  billing portal sessions, prices, and webhooks.
- Supports both merchant models: **direct** — the app's owner is the seller, with Stripe Tax as an
  option — and **Managed Payments** — Stripe is the merchant of record. Managed Payments is open only to
  sellers in the locations Stripe lists (Brazil was not one on 2026-12-10) and to digital products; the
  package supports it anyway, since it is public on nuget.org and its users decide.
- Sells subscriptions and one-off purchases, with trials, quantities and coupons.
- Offers both checkout styles: **hosted** — Stripe Checkout's page — and **embedded** — Stripe's
  Embedded Checkout opened in the app's own page.
- Verifies the `Stripe-Signature` header against the `now` the caller passes, and maps every documented
  Stripe status to the neutral states.
- Carries the app's reference and its proof in metadata, and reports the reference only when the proof
  verifies.
- Reads its settings under a prefix the app chooses; checks the key's mode; never logs ids, secrets or
  bodies.
- In `ArturRios.Billing.Stripe.Gateway`: takes a card with Stripe's Payment Element and confirms it on
  the server (pay, pay and save, or save), charges saved cards off-session, starts Pix payments,
  refunds, reads payments, removes saved cards, and reads Stripe's events as neutral gateway events,
  refusing to charge a Brazilian card in anything but BRL.
- Ships a README covering test mode and live mode, the API key and webhook signing secret, the price-id
  map, the webhook events to register, and what each merchant model means for the app's owner.

## What It Doesn't Do

- Store anything, act on events, or hold billing policy: those stay in each app.
- Provide the UI. A Flutter checkout for Stripe belongs in the app or a future Dart package.
- Register for, calculate or file taxes in the direct model: that is the owner's business, not code.
  Stripe Tax, if used, is switched on through the package's settings; the filing stays the owner's.
- Write the apps' terms of service and refund policy, which differ between the two models.
- Hold subscriptions, schedules or retries in the gateway package: Moneta does; the gateway only moves
  money when asked.
- Offer Pix Automático, which Stripe does not offer to Brazilian accounts.

## How Success Is Measured

- Every fact about Stripe's API that the design rests on — including Managed Payments' availability and
  terms — is checked against Stripe's current documentation before the code is written, and the
  differences recorded.
- Stripe.net's types never appear in the neutral contract.
- The package passes the `ArturRios.Billing.Testing` conformance kit, under both merchant models.
- Manual tests use test-mode keys only.
- `0.1.0` is published on nuget.org with every capability above.
