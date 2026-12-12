# ArturRios.Billing.Stripe — brainstorm

> Status: **idea only, no code yet.** Written on 2026-12-10, at the start of the project, so that a later session
> (human or Claude) can pick the work up. Nothing here is decided until the owner confirms it. Read
> `dotnet-billing/docs/initial/Brainstorm.md` first: it describes the whole family and the contract this package
> implements.

## The idea

`ArturRios.Billing.Stripe` implements `ArturRios.Billing`'s `IBillingProvider` with **Stripe Billing**
(<https://stripe.com>): Checkout Sessions, subscriptions and the customer portal.

**The big difference from Paddle and Polar: by default Stripe is *not* a merchant of record.** With plain Stripe,
the app's owner is the seller:
- they collect and file sales tax and VAT where required, possibly with **Stripe Tax** doing the calculation;
- their name is on the invoice;
- the apps' terms of service and refund policy must say so, instead of naming a merchant of record.

That's a business and legal decision for the owner, not a code detail. Stripe has also announced a merchant-of-record
offer of its own (**Managed Payments**). Check its current availability and terms. If it's usable, it could keep
the merchant-of-record model with Stripe.

Unlike the Paddle package, this is **new code**, written against the contract that the Paddle extraction settles.

## What needs verifying first

From memory at the time of writing. Check each against Stripe's current API reference (<https://docs.stripe.com>):

- **SDK:** Stripe publishes an official .NET library, **Stripe.net** (NuGet `Stripe.net`). Prefer it over a
  hand-written client. Pin its API version.
- **Catalogue:** products with recurring prices (`month` or `year` interval), so "plan code + cycle" maps to a
  price id (`price_…`), as with Paddle.
- **Checkout:** a Checkout Session in `mode=subscription`, returning a hosted URL. Embedded Checkout is the
  alternative. `client_reference_id` or metadata carry the app's reference. Sessions can be expired explicitly.
- **Customer portal:** a billing portal session for the customer, which returns a URL.
- **Subscriptions:** a plan change updates the subscription item's price, with `proration_behavior`. Cancel
  immediately with a subscription delete, or at period end. Statuses: `incomplete`, `incomplete_expired`,
  `trialing`, `active`, `past_due`, `canceled`, `unpaid`, `paused`.
- **Webhooks:** the `Stripe-Signature` header (`t=…,v1=…`) holds an HMAC-SHA256 of `"{t}.{body}"`, with a tolerance
  (default 300 seconds). Stripe.net's `EventUtility.ConstructEvent` verifies it. Note that it uses the system clock:
  the contract passes `now`, so testing may need the manual check. Relevant events:
  `checkout.session.completed`, `customer.subscription.created/updated/deleted`, `invoice.paid` and
  `invoice.payment_failed`.
- **Account:** Stripe supports accounts based in Brazil. The owner should confirm that payouts and currencies fit.

## Mapping the contract onto Stripe (to confirm)

| `IBillingProvider` | Stripe (likely) |
|---|---|
| `CreateCheckoutAsync` | Create a Checkout Session (`mode=subscription`, the plan and cycle's price, the reference); return its id and URL |
| `GetCheckoutStateAsync` | Read the session: `open` is Open; `complete` with `payment_status` paid is Paid; `expired` is Closed |
| `CancelCheckoutAsync` | Expire the session |
| `ChangePlanAsync` | Update the subscription's item to the new price |
| `CancelSubscriptionAsync` | Cancel the subscription immediately |
| `GetSubscriptionStateAsync` | Read the subscription; only `canceled` answers Canceled |
| `CreatePortalSessionAsync` | Create a billing portal session for the customer |
| `GetPricesAsync` | Read the configured prices: `unit_amount` and `currency` |
| `ReadWebhook` | Verify `Stripe-Signature` against `now`, then map `customer.subscription.*` events |

## Scope

**In:**
- The provider, its options under a prefix the app chooses:
  - secret API key, test or live, with key-prefix checks like Paddle's: `sk_test_` and `sk_live_`;
  - the webhook signing secret (`whsec_…`);
  - the price-id map.
- Stripe.net wired through `IHttpClientFactory`, never logging ids.
- The webhook verifier and reader.
- Unit tests with recorded payloads and a stubbed HTTP client.
- A README for setting up Stripe in test mode and live, and for registering the webhook endpoint.

**Out:**
- The UI: a Flutter `HostedCheckout` for Stripe (a redirect, or Stripe.js Embedded Checkout) belongs in the app or
  the future Dart package.
- Tax registration and filing, which is the owner's business, not code.

## Open questions

1. **Merchant of record or not:** plain Stripe (the owner is the seller, and Stripe Tax is an option), or Stripe's
   own merchant-of-record offer if available? This changes each app's legal texts.
2. The core package's open questions (correlation id, one-time payments, trials) apply here.
3. Hosted Checkout redirect, or Embedded Checkout over the app?
4. Use Stripe.net types inside the provider only. Never let them leak into the neutral contract.

## Instructions for the next session

1. Read `dotnet-billing/docs/initial/Brainstorm.md` first, and its "Instructions for the next session": the
   conventions, Forgejo, the API token rules and CI all apply here too. This repository's home is
   <https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe>. Only `main` exists, holding this file. Create
   `develop` before the first feature.
2. Build after `ArturRios.Billing` and `ArturRios.Billing.Paddle` have first versions. The Paddle package is the
   pattern to follow for options, results, logging and tests.
3. **Ask open question 1 before anything else:** it decides whether this package is worth building now.
4. **Verify the "What needs verifying first" section** against Stripe's live docs before writing code, and record
   the differences.
5. Use **test mode** keys only for any manual test. Never use live keys in tests.

## Decided on 2026-12-12

The owner chose to bill through Stripe as the seller, on a personal (CPF) Stripe Brasil account, with
prices in BRL for customers in Brazil and USD for everyone else, and Moneta, the owner's billing engine,
taking over every payment for the owner's apps. Moneta charges through a payment-gateway contract,
`IPaymentGateway`, added to `ArturRios.Billing` as the package `ArturRios.Billing.Gateway`. So:

- **This repository gains a second package, `ArturRios.Billing.Stripe.Gateway`**: `IPaymentGateway`
  over Stripe's PaymentIntents, SetupIntents, the Payment Element, off-session charges, refunds,
  disputes and Pix. It is **built first**, right after `ArturRios.Billing` and the conformance kit,
  because Moneta waits on it.
- **The Stripe Billing provider (`ArturRios.Billing.Stripe`) moves after it**, unchanged except that a
  `Price` now carries one amount per currency.
- **Managed Payments is unchanged**: still supported by the provider, still not open to sellers in
  Brazil.
- Stripe's documentation was checked on 2026-12-12 (the sources are cited in the Technology Stack
  Document). Brazilian cards can only be charged in BRL, and Stripe documents no error code for trying,
  so the gateway checks the card's issuing country itself. Pix Automático is not available to Brazilian
  accounts, so the gateway does not offer it.
