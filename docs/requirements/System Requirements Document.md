# System Requirements Document — ArturRios.Billing.Stripe

## 1. Introduction

### 1.1 Purpose

This document specifies the functional and non-functional requirements for the two packages of this
repository: **ArturRios.Billing.Stripe**, the Stripe Billing provider (§3.1 to §3.7), and
**ArturRios.Billing.Stripe.Gateway**, Stripe behind the payment-gateway contract (§3.8 to §3.13).

The concrete technology stack — platform and language versions, libraries, the Stripe API version, and
tooling — is defined in the [Technology Stack Document](Technology%20Stack%20Document.md). This
document states requirements and refers to that one for specific technologies and versions rather than
restating them.

The rules of `ArturRios.Billing` (its `docs/initial/Business Rules.md`, cited here as *core BR-xx*)
apply to this package as well as its own
[Business Rules](../initial/Business%20Rules.md) (cited as *BR-xx*).

### 1.2 Scope

The package covers: registration and settings; the mapping of Stripe answers to billing results;
checkouts (start, read, cancel) in both styles and both merchant models; subscription management
(plan, quantity, cancellation, cancellation state); the customer portal; prices; and webhook reading.
The gateway package covers: registration from settings or per account; the mapping of Stripe answers
to gateway results; taking a card with the Payment Element; off-session charges, reading payments and
removing saved cards; Pix; refunds; and reading Stripe's events as gateway notifications.

### 1.3 Definitions

| Term | Definition |
| --- | --- |
| **Provider call** | Any `IBillingProvider` member that calls Stripe: every member except `Name` and `ReadWebhook`. |
| **Library error code** | A `BillingErrorCodes` value (`billing.…`), used when the package refuses a request before calling Stripe. |
| **Stripe error code** | The `code` of Stripe's error object, carried by a Rejected result. |
| **Raw status** | The status text Stripe reported, kept beside the neutral state. |
| **Mapped price** | A price id present in the plan map. |
| **Gateway call** | Any member of the gateway package's `IPaymentGateway`, `ICardGateway` or `IPixGateway` that calls Stripe. |
| **Card preview** | The card details a confirmation token carries (`payment_method_preview.card`): brand, last four digits, expiry and issuing country. |
| **Client secret** | A PaymentIntent's or SetupIntent's `client_secret`: what Stripe.js needs to run a customer's step. Never logged. |

The domain terms (merchant model, Checkout Session, plan map, coupon map, reference, reference proof,
signing secret) are defined in [Vision §1.3](Vision%20Document.md#13-definitions-and-acronyms).

---

## 2. System Overview

```mermaid
graph LR
    subgraph Clients
        APP[Consuming app]
    end

    subgraph ArturRios.Billing.Stripe
        REG[Registration and StripeOptions]
        PROV[StripeBillingProvider]
        GW[Stripe gateway]
        WH[Webhook reader]
    end

    subgraph Infrastructure
        CORE[ArturRios.Billing]
        SNET[Stripe.net]
        STRIPE[Stripe API]
    end

    APP --> REG
    APP --> PROV
    APP --> WH
    PROV --> GW
    GW --> SNET
    SNET --> STRIPE
    REG --> CORE
    PROV --> CORE
    WH --> SNET
    WH --> CORE
    ENG[Billing engine: Moneta] --> SPG[StripePaymentGateway<br/>and its factory]
    SPG --> GWC[ArturRios.Billing.Gateway]
    SPG --> SNET
```

`StripePaymentGateway` is the second package's; it shares nothing with the provider but Stripe.net.

---

## 3. Functional Requirements

### 3.1 Registration and Settings (RG)

| ID | Requirement |
| --- | --- |
| FR-RG-01 | The system shall register the provider through `AddStripeBilling(read, prefix, options)`, reading each setting as `{PREFIX}_STRIPE_<NAME>` through the core's `PrefixedSettings`. |
| FR-RG-02 | The system shall also register the provider from a ready `StripeOptions` object, validated by the same rules as settings read by name. |
| FR-RG-03 | The system shall refuse an API key that starts with neither `sk_test_` nor `sk_live_`. |
| FR-RG-04 | The system shall take its mode, test or live, from the API key's prefix. |
| FR-RG-05 | The system shall refuse a webhook signing secret that does not start with `whsec_`. |
| FR-RG-06 | The system shall read `_PRICE_IDS` with the core's `PlanMap`, refusing a repeated plan code, product code or price id, and requiring every plan code the app passes in its registration options. |
| FR-RG-07 | The system shall read the optional `_COUPON_IDS` with the core's `CouponMap`, refusing a repeated coupon code or Stripe id. |
| FR-RG-08 | The system shall accept `_MERCHANT_MODEL` only as `direct` or `managed`, case-insensitively. |
| FR-RG-09 | The system shall accept the optional `_TAX` only as `true` or `false`, and shall refuse `true` when the merchant model is `managed`. |
| FR-RG-10 | The system shall accept `_SUCCESS_URL` and `_RETURN_URL`, when given, only as absolute `https` addresses, or `http` on localhost. |
| FR-RG-11 | The system shall fail registration for a missing or wrong setting with a message naming the setting and never its value. |
| FR-RG-12 | The system shall make no network call while registering. |
| FR-RG-13 | The system shall give Stripe.net an `HttpClient` from `IHttpClientFactory`, with the factory's default loggers removed. |
| FR-RG-14 | The system shall send every request at the Stripe API version named in the Technology Stack Document. |
| FR-RG-15 | The system shall name the provider `stripe`. |
| FR-RG-16 | The system shall sign and verify references with the `ReferenceProofOptions` given in the registration options, or the core's defaults when none are given. |

### 3.2 Stripe Call Results (CA)

| ID | Requirement |
| --- | --- |
| FR-CA-01 | The system shall answer Ok, with the operation's value, when Stripe accepts a provider call. |
| FR-CA-02 | The system shall answer Rejected, carrying Stripe's error code, when Stripe answers a provider call with a 4xx-class error. |
| FR-CA-03 | The system shall answer Unavailable when Stripe answers a provider call with a 5xx-class error. |
| FR-CA-04 | The system shall answer Unavailable when a provider call times out or fails at the network. |
| FR-CA-05 | The system shall answer Unavailable when Stripe's answer is not what the call asked for. |
| FR-CA-06 | The system shall catch every Stripe.net exception and never throw from a provider call. |
| FR-CA-07 | The system shall bound each provider call by a 15-second timeout, as the Paddle package does. |
| FR-CA-08 | The system shall not retry a failed call itself, leaving retries to the app. |
| FR-CA-09 | The system shall log a failed call with the operation's name, the HTTP status and Stripe's error code only, never an id, key, secret, body or real path. |
| FR-CA-10 | The system shall expose no Stripe.net type in any public member. |
| FR-CA-11 | The system shall check a creating or changing call's idempotency key with the core's `IdempotencyKeys` before anything else, answering Rejected with its code without calling Stripe, and shall send the key unchanged as the `Idempotency-Key` of the call's one writing request: creating or expiring a Checkout Session, updating or cancelling a subscription. The reads a call makes first carry no key. |

### 3.3 Checkouts (CK)

| ID | Requirement |
| --- | --- |
| FR-CK-01 | The system shall check every checkout request with the core's `CheckoutRequestValidator` before calling Stripe, answering Rejected with its library error code on refusal. |
| FR-CK-02 | The system shall resolve a subscription checkout's plan code and cycle to its recurring price id through the plan map, answering Rejected with `billing.unknown_plan` when the map has none. |
| FR-CK-03 | The system shall resolve a purchase checkout's product code to its one-time price id through the plan map, answering Rejected with `billing.unknown_product` when the map has none. |
| FR-CK-04 | The system shall create the Checkout Session in `subscription` mode for a subscription checkout and in `payment` mode for a purchase. |
| FR-CK-05 | The system shall send one line item, with the resolved price id and the request's quantity. |
| FR-CK-06 | The system shall create a hosted-style session with the `hosted_page` UI mode and return the session's `url`. |
| FR-CK-07 | The system shall send `_SUCCESS_URL` as a hosted-style session's success address, and answer Rejected with `billing.style_not_configured` when it is not set. |
| FR-CK-08 | The system shall create an embedded-style session with the `embedded_page` UI mode and `_RETURN_URL` as its return address, return the session's `client_secret`, and answer Rejected with `billing.style_not_configured` when `_RETURN_URL` is not set. |
| FR-CK-09 | The system shall return the session's id, style and `expires_at` in the `CheckoutSession`. |
| FR-CK-10 | The system shall put the reference and its proof in the session's metadata, under the field names of the `ReferenceProofOptions`. |
| FR-CK-11 | The system shall put the same reference and proof in `subscription_data.metadata` for a subscription checkout. |
| FR-CK-12 | The system shall put the product code and the quantity in the session's metadata for a purchase checkout. |
| FR-CK-13 | The system shall send the request's customer id as the session's customer when one is given. |
| FR-CK-14 | The system shall resolve the request's coupon code through the coupon map and send it as a promotion-code discount when the Stripe id starts with `promo_`, and as a coupon discount otherwise, answering Rejected with `billing.unknown_coupon` when the map has none. |
| FR-CK-15 | The system shall set `allow_promotion_codes` when the request allows the customer to enter coupons. |
| FR-CK-16 | The system shall enable Managed Payments (`managed_payments[enabled]`) on every session when the merchant model is `managed`. |
| FR-CK-17 | The system shall enable Stripe Tax's automatic tax on every session when the merchant model is `direct` and `_TAX` is `true`. |
| FR-CK-18 | The system shall send no trial parameter on a session, leaving trials to the Stripe price. |
| FR-CK-19 | The system shall not check the seller's Managed Payments eligibility before calling Stripe. |
| FR-CK-20 | The system shall read a session's state as Open for `open`, Paid for `complete` with `payment_status` `paid` or `no_payment_required`, Processing for `complete` with `payment_status` `unpaid`, and Expired for `expired`, with the raw status `"{status}/{payment_status}"`. |
| FR-CK-21 | The system shall answer Unavailable for a session `status` or `payment_status` Stripe does not document. |
| FR-CK-22 | The system shall read a session before cancelling it, answering AlreadyExpired for an `expired` session and AlreadyPaid for a `complete` one without asking Stripe to expire it. |
| FR-CK-23 | The system shall cancel an `open` session by expiring it, and answer Canceled. |
| FR-CK-24 | The system shall send the request's customer email as the session's `customer_email` when the request has no customer id, and no email when it has one. |

### 3.4 Subscription Management (SU)

| ID | Requirement |
| --- | --- |
| FR-SU-01 | The system shall change a subscription's plan by updating its item's price to the plan map's price id for the new plan code and cycle, answering Rejected with `billing.unknown_plan`, without calling Stripe, when the map has none. |
| FR-SU-02 | The system shall send `proration_behavior` `always_invoice` with a plan change. |
| FR-SU-03 | The system shall change a subscription's quantity by updating its item's quantity, with `proration_behavior` `always_invoice`. |
| FR-SU-04 | The system shall answer Rejected with `billing.quantity_invalid`, without calling Stripe, for a quantity below one. |
| FR-SU-05 | The system shall read the subscription to find its item before a plan or quantity change, and answer Unavailable when the subscription holds other than exactly one item. |
| FR-SU-06 | The system shall cancel a subscription asked Immediately through Stripe's cancel endpoint, with Stripe's defaults of no final invoice and no proration. |
| FR-SU-15 | The system shall cancel a subscription asked AtPeriodEnd by updating it with `cancel_at_period_end` set to true, and answer Ok with true. |
| FR-SU-07 | The system shall answer Canceled, when asked whether a subscription is canceled, only for Stripe's `canceled` status. |
| FR-SU-08 | The system shall answer NotCanceled for every other status Stripe documents. |
| FR-SU-09 | The system shall answer Unavailable for a status Stripe does not document. |
| FR-SU-10 | The system shall map each subscription status one to one — `incomplete` Incomplete, `incomplete_expired` IncompleteExpired, `trialing` Trialing, `active` Active, `past_due` PastDue, `unpaid` Unpaid, `paused` Paused, `canceled` Canceled — and any other status to Unknown, keeping the raw status. |
| FR-SU-11 | The system shall report `cancel_at_period_end` as `CancelsAtPeriodEnd` and `cancel_at` as `CancelsAt`. |
| FR-SU-12 | The system shall report the subscription's `trial_end` as `TrialEndsAt` and its item's current period end as `PeriodEndsAt`. |
| FR-SU-13 | The system shall map the item's price id back to its plan code and cycle through the plan map, and report no plan code for a price id the map does not hold. |
| FR-SU-14 | The system shall report the item's quantity and the subscription's customer id. |

### 3.5 Customer Portal (PO)

| ID | Requirement |
| --- | --- |
| FR-PO-01 | The system shall create a billing portal session for the given customer and return its `url`. |
| FR-PO-02 | The system shall open the customer's general portal page, accepting a subscription id without sending it to Stripe. |
| FR-PO-03 | The system shall send no return address, so the portal's own configured default applies. |

### 3.6 Prices (PR)

| ID | Requirement |
| --- | --- |
| FR-PR-01 | The system shall read every mapped price, one read per price id, with its `currency_options` expanded. |
| FR-PR-02 | The system shall return each as a `Price` with its plan or product code, its cycle (none for a one-off product), and one `PriceAmount` per currency: the price's `unit_amount` in its currency, and each currency option's `unit_amount` in that option's currency, every currency in upper case. |
| FR-PR-03 | The system shall answer Unavailable when a mapped price, or one of its currency options, has no `unit_amount`. |
| FR-PR-04 | The system shall answer the outcome of the first failed read for the whole call when any read fails. |

### 3.7 Webhook Reading (WH)

| ID | Requirement |
| --- | --- |
| FR-WH-01 | The system shall find the `Stripe-Signature` header whatever the case of its name. |
| FR-WH-02 | The system shall verify the signature with Stripe.net's `EventUtility` overload that takes the current time, given the caller's `now` in Unix seconds and a 300-second tolerance. |
| FR-WH-03 | The system shall read a request as Invalid when the header is missing, no `v1` signature matches, or the timestamp is outside the tolerance, and shall never throw. |
| FR-WH-04 | The system shall read an authentic request as Unreadable when its body is not an event with an id, a type and a creation time. |
| FR-WH-05 | The system shall not refuse an authentic event because its API version differs from the pinned one. |
| FR-WH-06 | The system shall report the event's id, type and creation time as `EventId`, `EventType` and `OccurredAt`. |
| FR-WH-07 | The system shall read every `customer.subscription.*` event's subscription into a `ProviderSubscription`, by the rules of FR-SU-10 through FR-SU-14. |
| FR-WH-08 | The system shall report a purchase for `checkout.session.completed` in `payment` mode with `payment_status` `paid`, and for `checkout.session.async_payment_succeeded` in `payment` mode, taking the product code and quantity from the session's metadata and the amount and currency from its totals. |
| FR-WH-09 | The system shall report the reference from the event object's metadata only when its proof verifies. |
| FR-WH-10 | The system shall report neither a subscription nor a purchase for any other authentic event. |
| FR-WH-11 | The system shall make no network call while reading a webhook. |
| FR-WH-12 | The system shall report no purchase for `checkout.session.completed` with `payment_status` `unpaid`, nor for `checkout.session.async_payment_failed`. |

### 3.8 Gateway Registration and Results (GR)

These requirements, and those of §3.9 to §3.13, are `ArturRios.Billing.Stripe.Gateway`'s. A *gateway
call* is any `IPaymentGateway`, `ICardGateway` or `IPixGateway` member that calls Stripe.

| ID | Requirement |
| --- | --- |
| FR-GR-01 | The system shall register `StripePaymentGateway` as `IPaymentGateway` and `ICardGateway` (and, in a later release, `IPixGateway`) through `AddStripePaymentGateway(read, prefix)`, reading each setting as `{PREFIX}_STRIPE_GATEWAY_<NAME>` through the core's `PrefixedSettings`: `_API_KEY`, `_PUBLISHABLE_KEY`, `_WEBHOOK_SECRET` and `_CURRENCIES`. |
| FR-GR-02 | The system shall register `StripePaymentGatewayFactory` as `IPaymentGatewayFactory` through `AddStripePaymentGatewayFactory()`, its `CredentialFields` being `api_key` and `webhook_secret` (secret) and `publishable_key` and `currencies` (not secret), and its `Create` building a `StripePaymentGateway` for those credentials. |
| FR-GR-03 | The system shall refuse a secret key that starts with neither `sk_test_` nor `sk_live_`, a publishable key that starts with neither `pk_test_` nor `pk_live_`, and two keys of different modes. |
| FR-GR-04 | The system shall refuse a webhook signing secret that does not start with `whsec_`. |
| FR-GR-05 | The system shall read the currencies as comma-separated three-letter ASCII codes, at least one and none twice, stored upper-case, and report them as `Currencies`. |
| FR-GR-06 | The system shall fail registration for a missing or wrong setting with a message naming the setting, and answer `Create` with Declined and `billing.credentials_invalid` naming the field, never its value in either case; neither shall make a network call. |
| FR-GR-07 | The system shall name the company `stripe` in `StripePaymentGateway.Company`, `StripePaymentGatewayFactory.Company` and every `CardEntry`. |
| FR-GR-08 | The system shall give Stripe.net an `HttpClient` from `IHttpClientFactory` with the factory's default loggers removed, turn Stripe.net's own retries off, and send every request at the API version the Technology Stack Document names. |
| FR-GR-09 | The system shall bound each request of a gateway call by a 15-second timeout. |
| FR-GR-10 | The system shall answer Succeeded, with the operation's value, when Stripe accepts every request of a gateway call. |
| FR-GR-11 | The system shall answer NeedsCustomer, with the PaymentIntent's client secret as the customer action, when Stripe answers a card error with the code `authentication_required`. |
| FR-GR-12 | The system shall answer Declined, carrying Stripe's decline code, or its error code when there is none, when Stripe answers any other card error. |
| FR-GR-13 | The system shall answer Declined, carrying Stripe's error code, or its error type when there is none, when Stripe answers a 400 or 404, or a 409 with the code `idempotency_error`. |
| FR-GR-14 | The system shall answer Unavailable with `OutcomeUnknown` false when Stripe answers a 401 or 403, a 409 with the code `lock_timeout`, or a 429, or when the connection could not be opened; and Unavailable with `OutcomeUnknown` true when Stripe answers a 409 with the code `idempotency_key_in_use` or a 5xx-class error, when a request times out or fails at the network after it was sent, and when Stripe's answer is not what the call asked for. |
| FR-GR-15 | The system shall catch every Stripe.net exception and never throw from a gateway call, except `OperationCanceledException` when the caller's own token is canceled. |
| FR-GR-16 | The system shall log a failed request with the operation's name, the HTTP status and Stripe's error code only, never a key, secret, client secret, confirmation token, id, reference, card detail, body or real path. |
| FR-GR-17 | The system shall expose no Stripe.net type in any public member of the gateway package. |
| FR-GR-18 | The system shall check every request with the core's `GatewayRequestValidator` against `Currencies` before any request to Stripe, answering Declined with the validator's code when it refuses. |
| FR-GR-19 | `CheckCredentialsAsync` shall read `GET /v1/balance` and answer Succeeded with true when Stripe accepts the key, and otherwise by FR-GR-13 and FR-GR-14. |
| FR-GR-20 | The gateway package's test project shall derive the kit's `PaymentGatewayConformance<TFixture>` and `GatewayNotificationConformance<TFixture>` with a fixture, a stub of Stripe's API, a signer built on `EventUtility.GenerateSignatureHeader` and the declaration of the Testing Specification §7, and shall run with no call to Stripe. |
| FR-GR-21 | The release checklist in `CONTRIBUTING.md` shall include a run by hand against Stripe's test mode, with test-mode keys only: a card paid, paid and saved, and saved; a Brazilian test card in USD refused; a 3-D Secure card; an off-session charge; a refund; Pix in a later release; and the events of FR-GN-07 forwarded by the Stripe CLI. |
| FR-GR-22 | The README shall state the Brazilian account's limits of BR-38, and, for the later release that takes Pix, that Pix must be activated on the account. |

### 3.9 Card Entry and Confirmation (GC)

| ID | Requirement |
| --- | --- |
| FR-GC-01 | `PrepareCardEntryAsync` shall make no request to Stripe and answer a `CardEntry` with the publishable key as `ClientKey` and the Payment Element's options of §4.8 as `ClientData`. |
| FR-GC-02 | `ConfirmCardAsync` shall first read the confirmation token (`GET /v1/confirmation_tokens/{id}`), answering by FR-GR-12 to FR-GR-14 when Stripe refuses it, as for an unknown, used or expired token. |
| FR-GC-03 | The system shall answer Unavailable when the confirmation token's payment method preview is not a card. |
| FR-GC-04 | The system shall answer Declined with `billing.card_currency_mismatch`, and make no further request, when the preview's card country is `BR` and the request's currency is not BRL, in every mode. |
| FR-GC-05 | In the PayAndSave and Save modes with no `CustomerToken`, the system shall create a customer (`POST /v1/customers`) with the reference in its metadata and the idempotency key of BR-30, and use it; otherwise it shall use the `CustomerToken` given. |
| FR-GC-06 | In the Pay and PayAndSave modes, the system shall create one PaymentIntent (`POST /v1/payment_intents`) with the amount, the currency in lower case, `confirm=true`, the confirmation token, `payment_method_types[]=card`, the reference in its metadata, the customer when there is one, `setup_future_usage=off_session` in PayAndSave only, its payment method expanded, and the request's idempotency key. |
| FR-GC-07 | In the Save mode, the system shall create one SetupIntent (`POST /v1/setup_intents`) with `confirm=true`, the confirmation token, the customer, `usage=off_session`, `payment_method_types[]=card`, the reference in its metadata, its payment method expanded, and the request's idempotency key. |
| FR-GC-08 | The system shall answer Succeeded with a `CardConfirmation` carrying the intent's id as `ConfirmationId` (BR-40), the payment, read by BR-31, in Pay and PayAndSave, and the saved card in PayAndSave and Save: its `pm_…` id as token, its customer, brand, last four digits, expiry and issuing country in upper case. |
| FR-GC-09 | The system shall answer NeedsCustomer, with the intent's client secret as the customer action, when the PaymentIntent or SetupIntent is `requires_action`, carrying a pending `CardConfirmation` with the intent's id as `ConfirmationId`, the payment in the NeedsCustomer state in Pay and PayAndSave, and no saved card; and Unavailable for a SetupIntent in any status but `succeeded` and `requires_action`. |
| FR-GC-10 | `GetCardConfirmationAsync` shall read the PaymentIntent (`pi_…`) or SetupIntent (`seti_…`) the id names, with its payment method expanded, taking the mode from the intent (a SetupIntent is Save; a PaymentIntent with `setup_future_usage` is PayAndSave, otherwise Pay), and answer by FR-GC-08 when it succeeded or is `processing`, NeedsCustomer by FR-GC-09 while it is `requires_action`, Declined with the code of its last payment or setup error when the customer's step failed, and Declined with `resource_missing` for an id Stripe does not know or of any other prefix. |

### 3.10 Saved Methods and Payments (GS)

| ID | Requirement |
| --- | --- |
| FR-GS-01 | `ChargeSavedMethodAsync` shall first read the saved PaymentMethod (`GET /v1/payment_methods/{id}`) and answer Declined with `billing.card_currency_mismatch`, creating no PaymentIntent, when it is a card whose country is `BR` and the currency is not BRL. |
| FR-GS-02 | The system shall then create one PaymentIntent with the amount, the currency in lower case, the customer, the payment method, `off_session=true`, `confirm=true`, `payment_method_types[]=card`, the reference in its metadata and the request's idempotency key. |
| FR-GS-03 | The system shall answer Succeeded with the `GatewayPayment`, read by BR-31, carrying the method charged as `MethodToken`. |
| FR-GS-04 | The system shall answer NeedsCustomer by FR-GR-11 when the issuer asks for authentication, with the payment in the NeedsCustomer state taken from the error's PaymentIntent. |
| FR-GS-05 | `GetPaymentAsync` shall read the PaymentIntent (`GET /v1/payment_intents/{id}`) and answer Succeeded with the `GatewayPayment` read by BR-31, or Declined with `resource_missing` for an id Stripe does not know. |
| FR-GS-06 | `RemoveSavedMethodAsync` shall read the PaymentMethod and answer Succeeded with false when Stripe answers `resource_missing` or the method is attached to no customer; otherwise it shall detach it (`POST /v1/payment_methods/{id}/detach`) and answer Succeeded with true. |
| FR-GS-07 | The system shall map a PaymentIntent's status to `GatewayPaymentStates` by BR-31 wherever a payment is read, and its amount and currency to `Money` with the currency in upper case. |
| FR-GS-08 | `FindPaymentAsync` shall search PaymentIntents (`GET /v1/payment_intents/search`) with the query `metadata['reference']:'<reference>'`, quoting the reference as Stripe's search syntax requires, and answer Succeeded with the most recently created match, read by BR-31, or with null when there is none; its documentation shall say that Stripe makes an object searchable in under a minute under normal conditions, so a null within a minute of the request, or longer during an outage, settles nothing. |

### 3.11 Pix (GX)

| ID | Requirement |
| --- | --- |
| FR-GX-01 | **(later release)** `StartPixPaymentAsync` shall create one PaymentIntent with the amount, the currency `brl`, `payment_method_types[]=pix`, `payment_method_data[type]=pix`, `confirm=true`, `payment_method_options[pix][expires_at]` set to the request's `ExpiresAt` in Unix seconds, the reference in its metadata and the request's idempotency key. |
| FR-GX-02 | **(later release)** The system shall answer Succeeded with a `PixCharge` whose payload, image and expiry are the `data`, `image_url_png` and `expires_at` of the PaymentIntent's `pix_display_qr_code` next action. |
| FR-GX-03 | **(later release)** The system shall answer Unavailable when the PaymentIntent carries no `pix_display_qr_code` next action. |
| FR-GX-04 | **(later release)** The system shall answer a refusal from Stripe, such as Pix not activated on the account or an expiry outside the range Stripe accepts, as Declined with Stripe's code by FR-GR-13. |
| FR-GX-05 | **(later release)** The system shall document that a Pix payment awaiting the customer is Pending, and is settled only by a gateway event or `GetPaymentAsync`; an expired code ends as Failed. |
| FR-GX-06 | The system shall not implement `IPixAutomaticoGateway`. |

### 3.12 Refunds (GF)

| ID | Requirement |
| --- | --- |
| FR-GF-01 | `RefundAsync` shall first read the PaymentIntent, and answer Declined with `resource_missing` for an id Stripe does not know, and with `billing.currency_not_supported` when the refund's currency is not the payment's. |
| FR-GF-02 | The system shall then create one refund (`POST /v1/refunds`) for the PaymentIntent and the amount, with the request's idempotency key. |
| FR-GF-03 | The system shall answer Succeeded with a `GatewayRefund` carrying the refund's id, the payment's id, the amount and the state read by BR-32. |
| FR-GF-04 | The system shall answer Stripe's refusal of a refund beyond what is left to refund as Declined with Stripe's code, by FR-GR-13. |

### 3.13 Gateway Notifications (GN)

| ID | Requirement |
| --- | --- |
| FR-GN-01 | `ReadNotificationAsync` shall find the `Stripe-Signature` header whatever the case of its name, and verify it with Stripe.net's `EventUtility` overload that takes the current time, given the caller's `now` in Unix seconds, a 300-second tolerance, and the gateway's signing secret, never refusing an event for its API version. |
| FR-GN-02 | The system shall answer Refused when the header is missing, no `v1` signature matches, the timestamp is outside the tolerance, or the verified body is not an event with an id, a type and a creation time, and shall never throw. |
| FR-GN-03 | The system shall answer Accepted, with the event type of BR-34, for each event BR-34 maps. |
| FR-GN-04 | An Accepted event shall carry Stripe's event id, the id of the object BR-34 names, the `reference` metadata of the PaymentIntent or SetupIntent it names when there is one, the dispute's id as `DisputeId` for a dispute event, and the event's creation time. |
| FR-GN-05 | The system shall answer Ignored for every verified event BR-34 does not map, and for those it ignores. |
| FR-GN-06 | The system shall make no network call while reading a notification and never answer Unavailable from it. |
| FR-GN-07 | The README shall list the events to register on the gateway's webhook endpoint, at the pinned API version: `payment_intent.succeeded`, `payment_intent.payment_failed`, `payment_intent.requires_action`, `setup_intent.succeeded`, `setup_intent.setup_failed`, `refund.created`, `refund.updated`, `refund.failed`, `charge.dispute.created`, `charge.dispute.updated`, `charge.dispute.closed`, `payment_method.updated`, `payment_method.automatically_updated` and `payment_method.detached`. |

---

## 4. Data Model

### 4.0 Identifier Strategy

The package stores nothing and creates no identifiers of its own. It addresses everything by **Stripe's
own ids** — `cs_…` sessions, `sub_…` subscriptions, `si_…` items, `cus_…` customers, `price_…` prices,
`promo_…` promotion codes, coupon ids, `evt_…` events, and in the gateway package `ctoken_…`
confirmation tokens, `pi_…` PaymentIntents, `seti_…` SetupIntents, `pm_…` PaymentMethods, `re_…`
refunds and `dp_…` disputes — carried as opaque strings. The app's side is
addressed by **the app's codes** (plan, product and coupon codes, translated by the plan and coupon
maps) and by **the reference**, which travels in metadata beside Stripe's ids.

### 4.1 Entity Relationship Diagram

```mermaid
erDiagram
    STRIPE_OPTIONS ||--|{ PLAN_MAP_ENTRY : holds
    STRIPE_OPTIONS ||--o{ COUPON_MAP_ENTRY : holds
    CHECKOUT_SESSION }o--|| PLAN_MAP_ENTRY : "line item price"
    CHECKOUT_SESSION ||--|| SESSION_METADATA : carries
    CHECKOUT_SESSION ||--o| SUBSCRIPTION : creates
    SUBSCRIPTION ||--|| SUBSCRIPTION_METADATA : carries
    SUBSCRIPTION ||--|| SUBSCRIPTION_ITEM : holds
    SUBSCRIPTION_ITEM }o--|| PLAN_MAP_ENTRY : "price"
```

### 4.2 StripeOptions Fields

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| ApiKey | string | required; `sk_test_` or `sk_live_` | Stripe secret key, read from `_API_KEY`. Never logged. |
| Mode | enum Test / Live | derived | Taken from the key's prefix. |
| WebhookSecret | string | required; `whsec_` | Endpoint signing secret, read from `_WEBHOOK_SECRET`. Never logged. |
| Prices | `PlanMap` | required; unique codes and ids | Read from `_PRICE_IDS`. |
| Coupons | `CouponMap` | optional; unique codes and ids | Read from `_COUPON_IDS`. |
| MerchantModel | enum Direct / Managed | required | Read from `_MERCHANT_MODEL`. |
| Tax | bool | optional, default false; not true with Managed | Read from `_TAX`. |
| SuccessUrl | Uri? | absolute `https`, or `http` on localhost | Read from `_SUCCESS_URL`; required by the hosted style. |
| ReturnUrl | Uri? | absolute `https`, or `http` on localhost | Read from `_RETURN_URL`; required by the embedded style. |

### 4.3 Session Metadata Fields

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| reference field (default `billing_reference`) | string | 1–200 characters | The app's reference. |
| proof field (default `billing_reference_proof`) | string | 64 lowercase hex characters | The reference's proof. |
| `billing_product` | string | purchase checkouts only | The app's product code. |
| `billing_quantity` | string | purchase checkouts only; whole number ≥ 1 | The quantity bought. |

Every value fits Stripe's metadata limits (keys up to 40 characters, values up to 500, at most 50 keys).

### 4.4 Subscription Metadata Fields

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| reference field | string | 1–200 characters | Copied from the checkout through `subscription_data.metadata`. |
| proof field | string | 64 lowercase hex characters | Copied likewise. |

### 4.5 Neutral Records Returned

The package returns the core's records (`CheckoutSession`, `CheckoutStatus`, `CheckoutCancellation`,
`ProviderSubscription`, `ProviderPurchase`, `BillingProviderEvent`, `Price`) and fills them as §3
states. Their fields are defined by `ArturRios.Billing`. The gateway package returns
`ArturRios.Billing.Gateway`'s records (`CardEntry`, `CardConfirmation`, `SavedMethod`,
`GatewayPayment`, `GatewayRefund`, `PixCharge`, `NotificationResult`, `GatewayEvent`), defined there.

### 4.6 Gateway Settings and Credentials

| Setting | Credential field | Constraints | Description |
| --- | --- | --- | --- |
| `_GATEWAY_API_KEY` | `api_key` (secret) | required; `sk_test_` or `sk_live_` | The account's secret key. Never logged. |
| `_GATEWAY_PUBLISHABLE_KEY` | `publishable_key` | required; `pk_test_` or `pk_live_`, the secret key's mode | Sent to the browser as `CardEntry.ClientKey`. |
| `_GATEWAY_WEBHOOK_SECRET` | `webhook_secret` (secret) | required; `whsec_` | The gateway endpoint's signing secret. Never logged. |
| `_GATEWAY_CURRENCIES` | `currencies` | required; comma-separated three-letter codes, at least one, none twice | Reported upper-case as `Currencies`. |

### 4.7 Gateway Metadata Fields

| Object | Field | Constraints | Description |
| --- | --- | --- | --- |
| PaymentIntent, SetupIntent, Customer created by the gateway | `reference` | 1–200 characters | The engine's reference, unsigned (BR-35). |

### 4.8 Payment Element Options (`CardEntry.ClientData`)

| Key | Value | Present |
| --- | --- | --- |
| `mode` | `payment` in Pay and PayAndSave, `setup` in Save | always |
| `amount` | the amount in minor units | Pay and PayAndSave |
| `currency` | the currency in lower case | always |
| `setupFutureUsage` | `off_session` | PayAndSave |
| `paymentMethodTypes` | `card` | always |

---

## 5. Public API Surface

### 5.1 Registration

| Member | Stripe call | Requirement |
| --- | --- | --- |
| `AddStripeBilling(read, prefix, options)` | none | FR-RG-01, FR-RG-03 through FR-RG-16 |
| `AddStripeBilling(StripeOptions, options)` | none | FR-RG-02 |

### 5.2 IBillingProvider Members

| Member | Stripe call | Requirement |
| --- | --- | --- |
| `Name` | none | FR-RG-15 |
| `CreateCheckoutAsync` | `POST /v1/checkout/sessions` | FR-CK-01 through FR-CK-19 |
| `GetCheckoutStateAsync` | `GET /v1/checkout/sessions/{id}` | FR-CK-20, FR-CK-21 |
| `CancelCheckoutAsync` | `GET /v1/checkout/sessions/{id}`, then `POST /v1/checkout/sessions/{id}/expire` | FR-CK-22, FR-CK-23 |
| `ChangePlanAsync` | `GET /v1/subscriptions/{id}`, then `POST /v1/subscriptions/{id}` | FR-SU-01, FR-SU-02, FR-SU-05 |
| `ChangeQuantityAsync` | `GET /v1/subscriptions/{id}`, then `POST /v1/subscriptions/{id}` | FR-SU-03 through FR-SU-05 |
| `CancelSubscriptionAsync` | `DELETE /v1/subscriptions/{id}` | FR-SU-06 |
| `GetSubscriptionStateAsync` | `GET /v1/subscriptions/{id}` | FR-SU-07 through FR-SU-09 |
| `CreatePortalSessionAsync` | `POST /v1/billing_portal/sessions` | FR-PO-01 through FR-PO-03 |
| `GetPricesAsync` | `GET /v1/prices/{id}` per mapped price | FR-PR-01 through FR-PR-04 |
| `ReadWebhook` | none | FR-WH-01 through FR-WH-12 |

Every provider call above is also bound by FR-CA-01 through FR-CA-10, and every creating or changing call by FR-CA-11.

### 5.3 Gateway Registration

| Member | Stripe call | Requirement |
| --- | --- | --- |
| `AddStripePaymentGateway(read, prefix)` | none | FR-GR-01, FR-GR-03 to FR-GR-08 |
| `AddStripePaymentGatewayFactory()` | none | FR-GR-02, FR-GR-07, FR-GR-08 |
| `StripePaymentGatewayFactory.Create(credentials)` | none | FR-GR-02 to FR-GR-06 |

### 5.4 Gateway Members

| Member | Stripe call | Requirement |
| --- | --- | --- |
| `Company`, `Currencies` | none | FR-GR-05, FR-GR-07 |
| `CheckCredentialsAsync` | `GET /v1/balance` | FR-GR-19 |
| `PrepareCardEntryAsync` | none | FR-GC-01 |
| `ConfirmCardAsync` | `GET /v1/confirmation_tokens/{id}`; when saving with no customer, `POST /v1/customers`; then `POST /v1/payment_intents` or `POST /v1/setup_intents` | FR-GC-02 to FR-GC-09 |
| `ChargeSavedMethodAsync` | `GET /v1/payment_methods/{id}`, then `POST /v1/payment_intents` | FR-GS-01 to FR-GS-04 |
| `GetPaymentAsync` | `GET /v1/payment_intents/{id}` | FR-GS-05, FR-GS-07 |
| `FindPaymentAsync` | `GET /v1/payment_intents/search` | FR-GS-08 |
| `GetCardConfirmationAsync` | `GET /v1/payment_intents/{id}` or `GET /v1/setup_intents/{id}` | FR-GC-10 |
| `RemoveSavedMethodAsync` | `GET /v1/payment_methods/{id}`, then `POST /v1/payment_methods/{id}/detach` | FR-GS-06 |
| `StartPixPaymentAsync` *(later release)* | `POST /v1/payment_intents` | FR-GX-01 to FR-GX-05 |
| `RefundAsync` | `GET /v1/payment_intents/{id}`, then `POST /v1/refunds` | FR-GF-01 to FR-GF-04 |
| `ReadNotificationAsync` | none | FR-GN-01 to FR-GN-06 |

Every gateway call above is also bound by FR-GR-08 to FR-GR-18.

### 5.5 Card Confirmation

```mermaid
flowchart TD
    A[ConfirmCardAsync] --> V{GatewayRequestValidator}
    V -->|refuses| D1[Declined with its billing. code]
    V --> T[Read the confirmation token]
    T -->|refused or fails| R[By FR-GR-12 to FR-GR-14]
    T --> K{card preview?}
    K -->|not a card| U[Unavailable]
    K --> B{country BR and currency not BRL?}
    B -->|yes| M[Declined: billing.card_currency_mismatch, no intent created]
    B -->|no| C{saving with no customer?}
    C -->|yes| CU[Create the customer] --> I
    C -->|no| I[Create and confirm the PaymentIntent or SetupIntent]
    I -->|succeeded or processing| S[Succeeded]
    I -->|requires_action| N[NeedsCustomer with the client secret]
    I -->|card error| R
```

---

## 6. Non-Functional Requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Security | The system shall never write the API key, the signing secret, a reference, a proof, a Stripe id, a request or response body, or a real request path to a log. |
| NFR-02 | Security | The system shall compare signatures and proofs in constant time. |
| NFR-03 | Security | The test suite shall use no live-mode key and make no call to Stripe's real API. |
| NFR-04 | Maintainability | The system shall keep every Stripe.net type internal to the package. |
| NFR-05 | Maintainability | Every public member shall carry XML documentation, generated into the package. |
| NFR-06 | Compatibility | The package shall target the framework the Technology Stack Document names. |
| NFR-07 | Performance | No latency or throughput targets are set for `0.1.0`; the only time bound is the call timeout of FR-CA-07. This is a recorded decision, revisited if an app needs one. |
| NFR-08 | Security | The gateway package shall never write a client secret, a confirmation token, a card detail, a publishable or secret key, a signing secret, a reference or a Stripe id to a log. |
| NFR-09 | Security | The gateway package's tests shall use no live-mode key and make no call to Stripe's real API; the by-hand run before a release uses test mode only. |

---

## 7. Authorization Matrix

The package has no users or roles: the app that registers it holds every operation. What stands in for
authorization is a set of cryptographic and configuration checks:

| Operation | Webhook signature | Reference proof | Key mode |
| --- | --- | --- | --- |
| Registration | ❌ | ❌ | ✅ checked at start-up |
| Provider calls | ❌ | ⚠️ signed into checkouts | ✅ the key's mode is the mode used |
| `ReadWebhook` | ✅ required | ⚠️ reference reported only when it verifies | ❌ |
| Gateway registration and `Create` | ❌ | ❌ | ✅ both keys, same mode |
| Gateway calls | ❌ | ❌ (references are unsigned) | ✅ the key's mode is the mode used |
| `ReadNotificationAsync` | ✅ required | ❌ | ❌ |

Legend: ✅ applies · ⚠️ applies under the stated condition · ❌ does not apply.

---

## 8. Checkout Cancellation Strategy

```mermaid
flowchart TD
    A[CancelCheckoutAsync] --> B[Read the session]
    B -->|call fails| F[Rejected or Unavailable]
    B --> C{status}
    C -->|expired| D[AlreadyExpired]
    C -->|complete| E[AlreadyPaid]
    C -->|open| G[Expire the session]
    C -->|undocumented| U[Unavailable]
    G -->|accepted| H[Canceled]
    G -->|call fails| F
```

A session is never deleted: Stripe keeps it, expired, and later reads report it as Expired. The
package keeps nothing, so there is no cascade. Subscriptions follow Stripe's own lifecycle, shown in
the [Use Case Specification Document §4](Use%20Case%20Specification%20Document.md#4-state-diagrams).

---

## 9. Traceability

| Feature | Requirements |
| --- | --- |
| F-01 Registration and settings | FR-RG-01 through FR-RG-16 |
| F-02 Stripe call results | FR-CA-01 through FR-CA-11 |
| F-03 Checkouts | FR-CK-01 through FR-CK-24 |
| F-04 Subscription management | FR-SU-01 through FR-SU-15 |
| F-05 Customer portal | FR-PO-01 through FR-PO-03 |
| F-06 Prices | FR-PR-01 through FR-PR-04 |
| F-07 Webhook reading | FR-WH-01 through FR-WH-12 |
| F-08 Gateway registration and results | FR-GR-01 through FR-GR-22 |
| F-09 Card entry and confirmation | FR-GC-01 through FR-GC-10 |
| F-10 Saved methods and payments | FR-GS-01 through FR-GS-08 |
| F-11 Pix *(later release)* | FR-GX-01 through FR-GX-06 |
| F-12 Refunds | FR-GF-01 through FR-GF-04 |
| F-13 Gateway notifications | FR-GN-01 through FR-GN-07 |

| Business Rule | Realized by |
| --- | --- |
| BR-01 | FR-RG-08, FR-RG-14, FR-CK-16 |
| BR-02 | FR-RG-03, FR-RG-04 |
| BR-03 | FR-RG-05 |
| BR-04 | FR-RG-01 |
| BR-05 | FR-RG-06, FR-CK-02, FR-CK-03 |
| BR-06 | FR-CA-01, FR-CA-02, FR-CA-03, FR-CA-04, FR-CA-05, FR-CA-06 |
| BR-07 | FR-WH-02, FR-WH-03 |
| BR-08 | FR-SU-10 |
| BR-09 | FR-SU-11 |
| BR-10 | FR-CK-20, FR-CK-21 |
| BR-11 | FR-CK-22, FR-CK-23 |
| BR-12 | FR-SU-01, FR-SU-02, FR-SU-03 |
| BR-13 | FR-SU-06 |
| BR-14 | FR-SU-07, FR-SU-08, FR-SU-09 |
| BR-15 | FR-CK-10, FR-CK-11, FR-WH-09 |
| BR-16 | FR-WH-07, FR-WH-08, FR-WH-10, FR-WH-12 |
| BR-17 | FR-CK-06, FR-CK-07, FR-CK-08 |
| BR-18 | FR-CA-10 |
| BR-19 | FR-RG-11, FR-RG-12 |
| BR-20 | FR-CK-19 |
| BR-21 | FR-RG-07, FR-CK-14, FR-CK-15 |
| BR-22 | FR-CK-18, FR-SU-12 |
| BR-23 | FR-CK-06, FR-CK-08 |
| BR-24 | FR-WH-02 |
| BR-25 | FR-GR-01, FR-GR-02, FR-GR-07, FR-GX-06 |
| BR-26 | FR-GR-01, FR-GR-02, FR-GR-03, FR-GR-04, FR-GR-05, FR-GR-06 |
| BR-27 | FR-GC-01, FR-GC-02, FR-GC-05, FR-GC-06, FR-GC-07, FR-GC-08 |
| BR-28 | FR-GC-04, FR-GS-01 |
| BR-29 | FR-GR-10, FR-GR-11, FR-GR-12, FR-GR-13, FR-GR-14, FR-GR-15, FR-GC-09, FR-GS-04 |
| BR-30 | FR-GR-08, FR-GC-05, FR-GC-06, FR-GC-07, FR-GS-02, FR-GX-01, FR-GF-02 |
| BR-31 | FR-GS-03, FR-GS-05, FR-GS-07, FR-GX-05 |
| BR-32 | FR-GF-01, FR-GF-03 |
| BR-33 | FR-GX-01, FR-GX-02, FR-GX-03, FR-GX-04, FR-GX-05 |
| BR-34 | FR-GN-01, FR-GN-02, FR-GN-03, FR-GN-04, FR-GN-05, FR-GN-07 |
| BR-35 | FR-GC-05, FR-GC-06, FR-GC-07, FR-GS-02, FR-GX-01, FR-GN-04 |
| BR-36 | FR-GS-06 |
| BR-37 | FR-GR-20, FR-GR-21 |
| BR-38 | FR-GR-22 |
| BR-39 | FR-PR-01, FR-PR-02, FR-PR-03 |
| BR-40 | FR-GC-08, FR-GC-09, FR-GC-10, FR-GS-08 |
| BR-41 | FR-CA-11, FR-CK-24, FR-SU-06, FR-SU-15 |
