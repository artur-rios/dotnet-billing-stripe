# Business Rules — ArturRios.Billing.Stripe

The rules of `ArturRios.Billing` (its `docs/initial/Business Rules.md`) all apply here. These are the
rules specific to Stripe. The Stripe facts below come from the brainstorm and are re-checked against
Stripe's documentation (<https://docs.stripe.com>) before each becomes a requirement.

## Domain Entities

| Entity | What it represents |
|---|---|
| **Merchant model** | Who sells to the customer: **Direct** (the app's owner, with Stripe Tax optional) or **Managed Payments** (Stripe, as merchant of record). |
| **Stripe settings** | API key, webhook signing secret, price-id map, merchant model and whether Stripe Tax is on, read under the app's prefix. |
| **Price** | Stripe's `price_…`: a recurring price with a `month` or `year` interval for a plan and cycle, or a one-time price for a one-off product. |
| **Checkout Session** | Stripe's checkout, in `subscription` or `payment` mode, hosted or embedded. |
| **Subscription** | Stripe's subscription and its item, read and changed by id. |
| **Billing portal session** | A Stripe customer portal link for a customer. |
| **Coupon / promotion code** | Stripe's discount, applied at checkout. |
| **Event** | Stripe's signed webhook event. |
| **Metadata** | Key-value data on the session and on the subscription it creates, carrying the reference and its proof. |

## Relationships

| From | To | Cardinality |
|---|---|---|
| Plan code + cycle, or product code | Stripe price id | exactly one, each way |
| Checkout Session | Price | one line item; a quantity |
| Checkout Session | Subscription | zero (`payment` mode) or one (`subscription` mode), once complete |
| Subscription | Customer | one |
| Event | Subscription, session or invoice | zero or one |

## Rules

| ID | Rule | Rationale |
|---|---|---|
| BR-01 | The merchant model is a setting, `direct` or `managed`; the app chooses it, and the package supports both from the first version. Managed Payments is turned on per Checkout Session (`managed_payments[enabled]`), needs Stripe API version `2025-03-31.basil` or later, and works only through Checkout. | The owner's decision: the package is public, and its users decide. |
| BR-02 | The API key starts `sk_test_` or `sk_live_`, and its mode is the package's mode; any other key is refused at start-up. | Key-prefix checks like the Paddle package's. |
| BR-03 | The webhook signing secret starts `whsec_`. | A wrong secret fails at start-up, not at the first webhook. |
| BR-04 | Settings are read under the app's prefix: `{PREFIX}_STRIPE_API_KEY`, `_WEBHOOK_SECRET`, `_PRICE_IDS`, `_COUPON_IDS`, `_MERCHANT_MODEL`, `_TAX`, `_SUCCESS_URL` and `_RETURN_URL`. | The core's prefix rule. |
| BR-05 | Each plan code and cycle maps to one recurring price id, and each one-off product code to one one-time price id; a price id appears once in the map. | The core's plan-map rule. |
| BR-06 | A Stripe answer maps to the contract's outcomes as the Paddle package's does: success Ok; a 4xx-class error Rejected with Stripe's error code; a 5xx-class error, a timeout, a network failure, or an answer that is not what was asked Unavailable. Stripe.net's exceptions are caught and mapped, never thrown. | The Paddle package is the pattern; the contract never throws. |
| BR-07 | A webhook is authentic only when `Stripe-Signature` carries some `v1` equal to the HMAC-SHA256 of `"{t}.{body}"` under the signing secret, and `t` is within 300 seconds of the `now` the caller passes. The check uses `now`, never the system clock. | Stripe's default tolerance (Stripe.net's `DefaultTimeTolerance`); the contract passes `now` so tests control the clock. |
| BR-08 | Every subscription status Stripe documents maps one to one: `incomplete` Incomplete, `incomplete_expired` IncompleteExpired, `trialing` Trialing, `active` Active, `past_due` PastDue, `unpaid` Unpaid, `paused` Paused, `canceled` Canceled; any other status Unknown. The raw status is kept. | The core's full state set, with nothing left out. |
| BR-09 | A subscription set to cancel at period end is reported with its state and canceling at period end, with the date. | Stripe keeps it `active` until the period ends. |
| BR-10 | A Checkout Session maps: `open` Open; `complete` with `payment_status` `paid` or `no_payment_required` Paid; `complete` with `payment_status` `unpaid` Processing; `expired` Expired. | Delayed payment methods complete before they pay; a trial needs no payment. |
| BR-11 | Cancelling a checkout expires the session and answers Canceled; an already expired one answers AlreadyExpired; a complete one AlreadyPaid. | Stripe can expire an open session explicitly. |
| BR-12 | A plan or quantity change updates the subscription's item, prorated and invoiced at once (`proration_behavior: always_invoice`), the closest match to the Paddle package's immediate proration. | The Paddle package is the pattern. |
| BR-13 | Cancelling a subscription cancels it at once. | The contract's cancel is immediate. |
| BR-14 | Only a documented `canceled` status answers Canceled when the app asks whether a subscription is canceled. | The core's BR-13. |
| BR-15 | The reference and its proof travel in the session's metadata and in the metadata of the subscription it creates, so every subscription event carries them; the reference is reported only when its proof verifies. | Subscription events don't carry the session's metadata. |
| BR-16 | A `checkout.session.completed` event in `payment` mode is reported as a purchase; `customer.subscription.*` events carry the subscription; any other event carries neither. | One-off purchases are part of the first version. |
| BR-17 | In the hosted style the checkout address is the session's URL, and the customer returns to `_SUCCESS_URL`; in the embedded style the session carries the client secret Stripe's Embedded Checkout needs, and the customer returns to `_RETURN_URL`. | Both styles, chosen by the app. |
| BR-18 | Stripe.net's types are used inside the package only and never appear in the neutral contract. | The contract stays provider-neutral. |
| BR-19 | A setting that is missing or wrong fails start-up, naming the setting and never its value. Registering makes no network call. | Same as the Paddle package. |
| BR-20 | The README states Managed Payments' limits as Stripe documents them (checked 2026-12-10): eligible seller locations (Brazil is not one), digital products only, each with an eligible tax code. The package does not check eligibility; Stripe refuses an ineligible account, and that is Rejected. | Eligibility is Stripe's and the seller's, not the code's. |
| BR-21 | A coupon is applied by its Stripe coupon or promotion-code id, looked up in the coupon map (`{PREFIX}_STRIPE_COUPON_IDS`); a checkout may also allow promotion codes on Stripe's page (`allow_promotion_codes`). | Stripe's API takes ids, not the customer-facing code. |
| BR-22 | Trials come from the Stripe price; the package reports them and sets none per checkout. | The core's trial rule. |
| BR-23 | The hosted style is Checkout's `hosted_page` UI mode, returning the session's `url`; the embedded style is `embedded_page`, returning its `client_secret`. | Stripe's current UI mode names. |
| BR-24 | Webhooks are verified with Stripe.net's `EventUtility` overload that takes the current time (`utcNow`, in Unix seconds), fed from the `now` the caller passes. | Stripe.net offers a clock-free check, so no hand-written verifier is needed. |

## Validation Constraints

| Field | Constraints |
|---|---|
| `_API_KEY` | Required; `sk_test_` or `sk_live_`; never logged. |
| `_WEBHOOK_SECRET` | Required; `whsec_`; never logged. |
| `_PRICE_IDS` | Required; well-formed entries; no repeated plan code or price id; covers the app's plan codes when given. |
| `_MERCHANT_MODEL` | Required; `direct` or `managed`. |
| `_TAX` | Optional; whether Stripe Tax calculates tax in the direct model. |
| `_COUPON_IDS` | Optional; well-formed entries; no repeated code or id. |
| `_SUCCESS_URL` | Required for the hosted style; absolute `https`, or `http` on localhost. |
| `_RETURN_URL` | Required for the embedded style; absolute `https`, or `http` on localhost. |

## Permissions

None beyond the core's: the webhook signature, the reference proof, and the key's mode.

## Lifecycle

- **Checkout Session:** `open` → `complete` (paid, or awaiting a delayed payment) or `expired`, by
  timeout or by the app's cancel.
- **Subscription:** `incomplete` → `active` or `incomplete_expired`; `trialing` → `active`; `active` ⇄
  `past_due` → `unpaid` or `canceled`; `active` ⇄ `paused`; any → `canceled`. Each is reported, never
  acted on, by the package.
- **Deletion:** not applicable; the package stores nothing.

## Prohibitions

- Never log the API key, the signing secret, a body, or a real path with ids.
- Never let a Stripe.net type into the neutral contract.
- Never verify a webhook against the system clock.
- Never use a live key in tests; manual tests use test mode.
