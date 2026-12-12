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
| **Gateway settings** | The gateway package's secret key, publishable key, webhook signing secret and currencies, read under the app's prefix, or given per account to the gateway factory. |
| **Confirmation token** | Stripe's `ctoken_…`, made by the Payment Element in the browser; it carries a preview of the card the customer typed, its issuing country included. |
| **PaymentIntent** | Stripe's `pi_…`: one payment, by card or Pix, and its status. |
| **SetupIntent** | Stripe's `seti_…`: saving a card for later off-session charges, with no payment. |
| **Customer** | Stripe's `cus_…`, to which saved cards are attached. |
| **PaymentMethod** | Stripe's `pm_…`: a card, saved to a customer when attached. |
| **Refund** | Stripe's `re_…`: money returned on a PaymentIntent, whole or in part. |
| **Dispute** | Stripe's `dp_…`: a chargeback the customer's bank opened on a payment. |

## Relationships

| From | To | Cardinality |
|---|---|---|
| Plan code + cycle, or product code | Stripe price id | exactly one, each way |
| Checkout Session | Price | one line item; a quantity |
| Checkout Session | Subscription | zero (`payment` mode) or one (`subscription` mode), once complete |
| Subscription | Customer | one |
| Event | Subscription, session or invoice | zero or one |
| Confirmation token | PaymentIntent or SetupIntent | used once, by one |
| PaymentIntent | Customer, PaymentMethod | zero or one each |
| PaymentIntent | Refund, Dispute | zero or more |
| Customer | PaymentMethod | zero or more attached |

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
| BR-25 | The repository ships a second package, `ArturRios.Billing.Stripe.Gateway`, implementing `ArturRios.Billing.Gateway`'s `IPaymentGateway` and `ICardGateway` (and, in a later release, `IPixGateway`) as `StripePaymentGateway`, and `IPaymentGatewayFactory` as `StripePaymentGatewayFactory`, under the company name `stripe`. It does not implement `IPixAutomaticoGateway`. Both packages are packed from one tag, at one version. | Moneta needs Stripe behind the gateway contract; Pix Automático is not available to Brazilian accounts (checked 2026-12-12). |
| BR-26 | The gateway's settings are read under the app's prefix as `{PREFIX}_STRIPE_GATEWAY_API_KEY`, `_PUBLISHABLE_KEY`, `_WEBHOOK_SECRET` and `_CURRENCIES`; the factory takes the same four as the credential fields `api_key` and `webhook_secret` (secret), `publishable_key` and `currencies`. Both keys must be in the same mode. | The core's BR-44 and BR-45; a separate `GATEWAY_` segment keeps them apart from the provider's settings. |
| BR-27 | A card is taken with Stripe's Payment Element and a confirmation token. Preparing the entry makes no call: it answers the publishable key and the Element's options (mode, amount, currency, whether the card is kept for later). Confirming reads the confirmation token first, then creates and confirms one PaymentIntent (Pay, PayAndSave) or SetupIntent (Save) with it, attaching the card to a customer when it is kept. | Stripe's server-side finalization flow, the one that lets the server see the card before charging it. |
| BR-28 | A card whose issuing country is `BR` is charged only in BRL. When the currency is any other, the gateway answers Declined with `billing.card_currency_mismatch` and creates no PaymentIntent or SetupIntent: at confirmation from the confirmation token's card preview, and before an off-session charge from the saved PaymentMethod's card. | Stripe: "You can only charge Brazilian cards in BRL", with no documented error code (the core's BR-37). |
| BR-29 | A Stripe answer maps to the gateway outcomes: success Succeeded; a card error with code `authentication_required` NeedsCustomer, with the PaymentIntent's client secret; any other card error Declined with Stripe's decline code, or its error code when there is none; any other 400, 404 or 409 `idempotency_error` Declined with Stripe's error code (its error type when there is none); a 401 or 403 (a revoked or under-privileged key: the seller's account, not the customer's card), a 409 `lock_timeout`, a 429, and a connection that could not be opened, Unavailable with the outcome known (Stripe did not act); a 409 `idempotency_key_in_use` (the same key still in progress), a 5xx, a timeout after the request was sent, a network failure mid-request, or an answer that is not what was asked for, Unavailable with the outcome unknown. | The core's BR-31 and BR-32: the engine falls back at once only when Stripe surely did not act. |
| BR-30 | Every request's idempotency key is sent as Stripe's `Idempotency-Key`. A customer the gateway creates on the way uses a key derived from it (the SHA-256 hex of `customer:` and the key). Stripe.net's own retries are off; the engine retries. A repeat with the same key replays Stripe's saved answer, a 500 included, so after an unknown outcome the engine settles it from the events or by finding the payment by its reference. | Stripe keeps keys at least 24 hours; a retry with the same key never moves money twice (the core's BR-34). |
| BR-31 | A PaymentIntent's status maps: `succeeded` Succeeded; `processing`, `requires_confirmation`, and `requires_action` with a Pix code to show, Pending; any other `requires_action` NeedsCustomer; `requires_payment_method` Failed after a failed attempt, Pending before one; `canceled` Canceled. `requires_capture` is never asked for, and is read as not what was asked for. | One mapping for every operation that reads a payment. |
| BR-32 | A refund is a Stripe Refund on the PaymentIntent, in the payment's currency: the gateway reads the payment first and answers Declined with `billing.currency_not_supported` for any other currency. Its status maps: `pending` and `requires_action` Pending, `succeeded` Succeeded, `failed` and `canceled` Failed. | Stripe refunds take no currency, and would refund in the payment's. |
| BR-33 | **(later release)** A Pix payment is a PaymentIntent of type `pix`, in BRL, confirmed at once with the request's expiry (`payment_method_options.pix.expires_at`); the QR code's payload, image and expiry come from its `pix_display_qr_code` next action. Pix must be activated on the Stripe account; until it is, Stripe's refusal is answered as Declined. | Stripe's Pix through the API; whether individual accounts may use it is not documented, so the owner asks Stripe. |
| BR-34 | Gateway notifications are Stripe events verified as BR-07 and BR-24, never refused for their API version, and read as: `payment_intent.succeeded` PaymentSucceeded; `payment_intent.payment_failed` PaymentFailed; `payment_intent.requires_action` PaymentNeedsCustomer, unless it shows a Pix code (Ignored); `refund.created` and `refund.updated` by the refund's status, Succeeded or Failed (Ignored while Pending); `refund.failed` RefundFailed; `setup_intent.succeeded` MethodSaved and `setup_intent.setup_failed` MethodSaveFailed, naming the SetupIntent; `charge.dispute.created`, `.updated`, `.closed` DisputeOpened, DisputeUpdated, DisputeClosed, naming the disputed PaymentIntent, with the dispute's id as `DisputeId`; `payment_method.updated` and `payment_method.automatically_updated` MethodUpdated; `payment_method.detached` MethodRemoved; any other event Ignored. | The core's BR-39 and BR-40; the engine holds payments, not disputes, and reading makes no call. |
| BR-35 | The request's reference is stored in the metadata of the PaymentIntent, SetupIntent and customer the gateway creates, under `reference`, unsigned, and reported from a PaymentIntent's metadata in its events. | Gateway references are not signed (the core's gateway contract); a notification is already verified by its signature. |
| BR-36 | Removing a saved card reads the PaymentMethod, then detaches it: true when it was attached, false when Stripe no longer knows it or it is attached to no customer. | Stripe documents no error code for detaching a detached card. |
| BR-37 | The gateway package's tests run the conformance kit's gateway suites offline, against a stub; before each release, the owner's checklist adds a run by hand against Stripe's test mode (cards, a Brazilian card in USD, 3-D Secure, refunds, webhooks through the Stripe CLI). Live keys are never used. | The real services' sandboxes need accounts CI cannot hold (Moneta's design §5.6). |
| BR-38 | The README states the Brazilian account's limits as Stripe documents them (checked 2026-12-12): cards from about 135 currencies, Brazilian cards in BRL only, Visa and Mastercard but not American Express, a minimum charge of 0.50 BRL, settlement in BRL only, payouts after 30 days for domestic cards, 5 for international and 2 business days for Pix, and Pix Automático unavailable. | The owner and Moneta's users plan around them. |
| BR-39 | A provider price carries one amount per currency: its own `unit_amount` and currency, and each of its `currency_options`, read in the same request. | The core's BR-42. |
| BR-40 | A card confirmation's id is its intent's id: the PaymentIntent's (`pi_…`) in Pay and PayAndSave, the SetupIntent's (`seti_…`) in Save. Reading it back reads that intent with its payment method expanded; finding a payment by reference searches PaymentIntents on their `reference` metadata, which Stripe makes searchable in under a minute under normal conditions. | The core's BR-33 and BR-34; Stripe's search is not for reading right after a write. |
| BR-41 | Every creating or changing call sends the app's idempotency key unchanged as Stripe's `Idempotency-Key` on its one writing request (creating or expiring a session, updating or cancelling a subscription); the reads a call makes first carry none. A checkout with a customer email and no customer id sends it as `customer_email`. A subscription is cancelled at once through Stripe's cancel endpoint, or at the end of its period by setting `cancel_at_period_end`. | The core's BR-47, BR-48 and BR-49, on Stripe's own mechanisms. |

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
| `_GATEWAY_API_KEY` / `api_key` | Required; `sk_test_` or `sk_live_`; never logged. |
| `_GATEWAY_PUBLISHABLE_KEY` / `publishable_key` | Required; `pk_test_` or `pk_live_`, in the same mode as the secret key. |
| `_GATEWAY_WEBHOOK_SECRET` / `webhook_secret` | Required; `whsec_`; never logged. |
| `_GATEWAY_CURRENCIES` / `currencies` | Required; comma-separated three-letter codes, at least one, none twice; stored upper-case. |

## Permissions

None beyond the core's: the webhook signature, the reference proof, and the key's mode.

## Lifecycle

- **Checkout Session:** `open` → `complete` (paid, or awaiting a delayed payment) or `expired`, by
  timeout or by the app's cancel.
- **Subscription:** `incomplete` → `active` or `incomplete_expired`; `trialing` → `active`; `active` ⇄
  `past_due` → `unpaid` or `canceled`; `active` ⇄ `paused`; any → `canceled`. Each is reported, never
  acted on, by the package.
- **PaymentIntent (gateway):** created confirmed; `processing` → `succeeded`; `requires_action` →
  `succeeded` once the customer completes the step or scans the Pix code; `requires_payment_method`
  after a decline or a Pix code's expiry; `canceled`. The gateway reports each (BR-31), never acts on it.
- **Refund:** `pending` → `succeeded`, `failed` or `canceled`; `requires_action` while Stripe waits.
- **Saved card:** attached to a customer when saved; detached when removed, by the engine or by Stripe.
- **Deletion:** not applicable; the package stores nothing.

## Prohibitions

- Never log the API key, the signing secret, a body, or a real path with ids.
- Never let a Stripe.net type into the neutral contract.
- Never verify a webhook against the system clock.
- Never use a live key in tests; manual tests use test mode.
- Never charge a Brazilian card in a currency other than BRL: the gateway refuses before Stripe is asked.
- Never log a client secret, a confirmation token, a card detail or a reference.
- Never let Stripe.net retry a gateway call on its own: the engine retries, with the same key.
