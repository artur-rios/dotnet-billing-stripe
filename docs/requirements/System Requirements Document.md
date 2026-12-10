# System Requirements Document — ArturRios.Billing.Stripe

## 1. Introduction

### 1.1 Purpose

This document specifies the functional and non-functional requirements for
**ArturRios.Billing.Stripe**.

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

### 1.3 Definitions

| Term | Definition |
| --- | --- |
| **Provider call** | Any `IBillingProvider` member that calls Stripe: every member except `Name` and `ReadWebhook`. |
| **Library error code** | A `BillingErrorCodes` value (`billing.…`), used when the package refuses a request before calling Stripe. |
| **Stripe error code** | The `code` of Stripe's error object, carried by a Rejected result. |
| **Raw status** | The status text Stripe reported, kept beside the neutral state. |
| **Mapped price** | A price id present in the plan map. |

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
```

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

### 3.4 Subscription Management (SU)

| ID | Requirement |
| --- | --- |
| FR-SU-01 | The system shall change a subscription's plan by updating its item's price to the plan map's price id for the new plan code and cycle, answering Rejected with `billing.unknown_plan`, without calling Stripe, when the map has none. |
| FR-SU-02 | The system shall send `proration_behavior` `always_invoice` with a plan change. |
| FR-SU-03 | The system shall change a subscription's quantity by updating its item's quantity, with `proration_behavior` `always_invoice`. |
| FR-SU-04 | The system shall answer Rejected with `billing.quantity_invalid`, without calling Stripe, for a quantity below one. |
| FR-SU-05 | The system shall read the subscription to find its item before a plan or quantity change, and answer Unavailable when the subscription holds other than exactly one item. |
| FR-SU-06 | The system shall cancel a subscription immediately through Stripe's cancel endpoint, with Stripe's defaults of no final invoice and no proration. |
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
| FR-PR-01 | The system shall read every mapped price, one read per price id. |
| FR-PR-02 | The system shall return each as a `Price` with its plan or product code, its cycle (none for a one-off product), its `unit_amount` and its currency in upper case. |
| FR-PR-03 | The system shall answer Unavailable when a mapped price has no `unit_amount`. |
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

---

## 4. Data Model

### 4.0 Identifier Strategy

The package stores nothing and creates no identifiers of its own. It addresses everything by **Stripe's
own ids** — `cs_…` sessions, `sub_…` subscriptions, `si_…` items, `cus_…` customers, `price_…` prices,
`promo_…` promotion codes, coupon ids, `evt_…` events — carried as opaque strings. The app's side is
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
states. Their fields are defined by `ArturRios.Billing`.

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

Every provider call above is also bound by FR-CA-01 through FR-CA-10.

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

---

## 7. Authorization Matrix

The package has no users or roles: the app that registers it holds every operation. What stands in for
authorization is a set of cryptographic and configuration checks:

| Operation | Webhook signature | Reference proof | Key mode |
| --- | --- | --- | --- |
| Registration | ❌ | ❌ | ✅ checked at start-up |
| Provider calls | ❌ | ⚠️ signed into checkouts | ✅ the key's mode is the mode used |
| `ReadWebhook` | ✅ required | ⚠️ reference reported only when it verifies | ❌ |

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
| F-02 Stripe call results | FR-CA-01 through FR-CA-10 |
| F-03 Checkouts | FR-CK-01 through FR-CK-23 |
| F-04 Subscription management | FR-SU-01 through FR-SU-14 |
| F-05 Customer portal | FR-PO-01 through FR-PO-03 |
| F-06 Prices | FR-PR-01 through FR-PR-04 |
| F-07 Webhook reading | FR-WH-01 through FR-WH-12 |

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
