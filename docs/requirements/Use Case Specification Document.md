# Use Case Specification Document — ArturRios.Billing.Stripe

## 1. Introduction

### 1.1 Purpose

This document specifies the use cases for **ArturRios.Billing.Stripe**. Each use case describes actor
interactions, preconditions, postconditions, main flows, and alternative/exception flows.

Every id in these flows is **Stripe's own id** (see
[System Requirements §4.0](System%20Requirements%20Document.md#40-identifier-strategy)); the app's plan,
product and coupon codes are translated through the plan and coupon maps.

Every use case that calls Stripe (UC-02 through UC-10) also follows the result rules of
FR-CA-01 through FR-CA-10: a 4xx-class answer is Rejected with Stripe's error code, a 5xx-class
answer, a timeout, a network failure or an unexpected answer is Unavailable, and nothing throws. Those
outcomes appear as alternative flows below where they matter.

### 1.2 Actors

| Actor | Description |
| --- | --- |
| **Consuming app** | A .NET app that registers the package and calls `IBillingProvider`. It holds every operation. |
| **App operator** | Whoever supplies the app's settings: the API key, signing secret, maps and choices. |
| **Stripe** | The external payment provider: answers the API calls and sends the webhooks the app passes to `ReadWebhook`. |

### 1.3 Use Case Overview

```mermaid
graph LR
    subgraph Actors
        APP(("Consuming app"))
        OPS(("App operator"))
        STRIPE(("Stripe"))
    end

    subgraph "Registration"
        UC01[UC-01: Register the provider]
    end

    subgraph "Checkouts"
        UC02[UC-02: Start a checkout]
        UC03[UC-03: Read a checkout's state]
        UC04[UC-04: Cancel a checkout]
    end

    subgraph "Subscriptions"
        UC05[UC-05: Change a subscription's plan]
        UC06[UC-06: Change a subscription's quantity]
        UC07[UC-07: Cancel a subscription]
        UC08[UC-08: Read whether a subscription is canceled]
    end

    subgraph "Portal and prices"
        UC09[UC-09: Open the customer portal]
        UC10[UC-10: Read prices]
    end

    subgraph "Webhooks"
        UC11[UC-11: Read a webhook]
    end

    OPS --> UC01
    APP --> UC01
    APP --> UC02
    APP --> UC03
    APP --> UC04
    APP --> UC05
    APP --> UC06
    APP --> UC07
    APP --> UC08
    APP --> UC09
    APP --> UC10
    APP --> UC11
    STRIPE --> UC11
```

---

## 2. Use Case Specifications

---

### UC-01: Register the provider

| Field | Value |
| --- | --- |
| **ID** | UC-01 |
| **Name** | Register the provider |
| **Actors** | Consuming app, App operator |
| **Description** | The app registers Stripe as its `IBillingProvider` at start-up, from settings read under its own prefix or from a ready `StripeOptions`. |
| **Preconditions** | The app has an `IServiceCollection` and a function that reads its settings. |
| **Postconditions** | `IBillingProvider` resolves to the Stripe provider, named `stripe`, with validated options; no network call was made. |
| **Requirements** | FR-RG-01, FR-RG-02, FR-RG-03, FR-RG-04, FR-RG-05, FR-RG-06, FR-RG-07, FR-RG-08, FR-RG-09, FR-RG-10, FR-RG-11, FR-RG-12, FR-RG-13, FR-RG-14, FR-RG-15, FR-RG-16 |

**Main Flow**

1. The app calls `AddStripeBilling(read, prefix, options)`.
2. The system reads `{PREFIX}_STRIPE_API_KEY`, `_WEBHOOK_SECRET`, `_PRICE_IDS`, `_COUPON_IDS`,
   `_MERCHANT_MODEL`, `_TAX`, `_SUCCESS_URL` and `_RETURN_URL`.
3. The system checks the key's prefix and takes its mode, checks the secret's prefix, parses the plan
   and coupon maps, and checks the merchant model, the tax flag and the addresses.
4. The system registers Stripe.net over an `IHttpClientFactory` client with its default loggers
   removed, at the pinned API version.
5. The system registers the provider with the reference proof options given, or the core's defaults.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The app passes a ready `StripeOptions` | The system validates it by the same rules and registers it. |
| AF-02 | A required setting is missing | Registration fails, naming the missing settings, never a value. |
| AF-03 | The API key starts with neither `sk_test_` nor `sk_live_` | Registration fails, naming `_API_KEY`. |
| AF-04 | The signing secret does not start with `whsec_` | Registration fails, naming `_WEBHOOK_SECRET`. |
| AF-05 | The plan map is malformed, repeats a code or a price id, or lacks a plan code the app requires | Registration fails, naming `_PRICE_IDS` and the repeated price id or missing code. |
| AF-06 | The coupon map is malformed or repeats a code or id | Registration fails, naming `_COUPON_IDS`. |
| AF-07 | The merchant model is neither `direct` nor `managed` | Registration fails, naming `_MERCHANT_MODEL`. |
| AF-08 | `_TAX` is not `true` or `false`, or is `true` with the `managed` model | Registration fails, naming `_TAX`. |
| AF-09 | `_SUCCESS_URL` or `_RETURN_URL` is not absolute, or is `http` outside localhost | Registration fails, naming the setting. |

---

### UC-02: Start a checkout

| Field | Value |
| --- | --- |
| **ID** | UC-02 |
| **Name** | Start a checkout |
| **Actors** | Consuming app, Stripe |
| **Description** | The app opens a Stripe Checkout Session for a subscription or a one-off purchase, in the style it chooses, under the merchant model it configured. |
| **Preconditions** | The provider is registered (UC-01). |
| **Postconditions** | An open Checkout Session exists at Stripe, carrying the reference and its proof; the app has its id, style, expiry, and the `url` (hosted) or `client_secret` (embedded). |
| **Requirements** | FR-CK-01, FR-CK-02, FR-CK-03, FR-CK-04, FR-CK-05, FR-CK-06, FR-CK-07, FR-CK-08, FR-CK-09, FR-CK-10, FR-CK-11, FR-CK-12, FR-CK-13, FR-CK-14, FR-CK-15, FR-CK-16, FR-CK-17, FR-CK-18, FR-CK-19, FR-CA-01 through FR-CA-10 |

**Main Flow**

1. The app calls `CreateCheckoutAsync` with a `CheckoutRequest`.
2. The system validates the request with the core's `CheckoutRequestValidator`.
3. The system resolves the plan code and cycle, or the product code, to a Stripe price id, and the
   coupon code, if any, to a Stripe coupon or promotion-code id.
4. The system creates a Checkout Session: `subscription` or `payment` mode; one line item with the
   price and quantity; `hosted_page` with `_SUCCESS_URL` or `embedded_page` with `_RETURN_URL`; the
   reference and proof in the session's metadata, and in `subscription_data.metadata` for a
   subscription; the product code and quantity in the metadata for a purchase; the customer, the
   discount and `allow_promotion_codes` when asked; Managed Payments when the model is `managed`, or
   automatic tax when the model is `direct` with `_TAX` on; no trial parameter.
5. The system returns Ok with the session's id, style, expiry, and its `url` or `client_secret`.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The reference is missing or longer than 200 characters, the quantity is below one, or the kind and cycle disagree | Rejected with the validator's `billing.` code; Stripe is not called. |
| AF-02 | The plan code and cycle are not in the plan map | Rejected with `billing.unknown_plan`; Stripe is not called. |
| AF-03 | The product code is not in the plan map | Rejected with `billing.unknown_product`; Stripe is not called. |
| AF-04 | The coupon code is not in the coupon map | Rejected with `billing.unknown_coupon`; Stripe is not called. |
| AF-05 | The hosted style is asked and `_SUCCESS_URL` is not set, or the embedded style and `_RETURN_URL` is not set | Rejected with `billing.style_not_configured`; Stripe is not called. |
| AF-06 | Stripe refuses the session: an unknown or inactive price, an expired coupon, a discount together with `allow_promotion_codes`, an account not eligible for Managed Payments | Rejected with Stripe's error code. |
| AF-07 | Stripe fails, times out or is unreachable, or answers without a session id | Unavailable. |

---

### UC-03: Read a checkout's state

| Field | Value |
| --- | --- |
| **ID** | UC-03 |
| **Name** | Read a checkout's state |
| **Actors** | Consuming app, Stripe |
| **Description** | The app asks where a Checkout Session stands, to decide whether the customer can still pay or a new checkout may start. |
| **Preconditions** | The provider is registered; the app holds a session id. |
| **Postconditions** | The app has the neutral state and the raw `"{status}/{payment_status}"`. |
| **Requirements** | FR-CK-20, FR-CK-21, FR-CA-01 through FR-CA-10 |

**Main Flow**

1. The app calls `GetCheckoutStateAsync` with the session id.
2. The system reads the session.
3. The system maps `open` to Open, `complete` with `paid` or `no_payment_required` to Paid,
   `complete` with `unpaid` to Processing, and `expired` to Expired.
4. The system returns Ok with the state and the raw status.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Stripe knows no such session | Rejected with Stripe's error code. |
| AF-02 | The session's `status` or `payment_status` is one Stripe does not document | Unavailable, logged with the operation's name only. |
| AF-03 | Stripe fails, times out or is unreachable | Unavailable. |

---

### UC-04: Cancel a checkout

| Field | Value |
| --- | --- |
| **ID** | UC-04 |
| **Name** | Cancel a checkout |
| **Actors** | Consuming app, Stripe |
| **Description** | The app cancels a Checkout Session so it can no longer be paid, and learns how the cancel ended. |
| **Preconditions** | The provider is registered; the app holds a session id. |
| **Postconditions** | The session is expired at Stripe, or the app knows it was already expired or complete. |
| **Requirements** | FR-CK-22, FR-CK-23, FR-CA-01 through FR-CA-10 |

**Main Flow**

1. The app calls `CancelCheckoutAsync` with the session id.
2. The system reads the session; it is `open`.
3. The system asks Stripe to expire it.
4. The system returns Ok with Canceled.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The session is already `expired` | Ok with AlreadyExpired; expire is not called. |
| AF-02 | The session is `complete`, paid or still processing | Ok with AlreadyPaid; expire is not called. |
| AF-03 | Stripe knows no such session | Rejected with Stripe's error code. |
| AF-04 | Stripe refuses the expire because the session left `open` in between | Rejected with Stripe's error code. |
| AF-05 | The session's status is undocumented, or Stripe fails, times out or is unreachable | Unavailable. |

---

### UC-05: Change a subscription's plan

| Field | Value |
| --- | --- |
| **ID** | UC-05 |
| **Name** | Change a subscription's plan |
| **Actors** | Consuming app, Stripe |
| **Description** | The app moves a subscription to another plan and cycle, prorated and invoiced at once. |
| **Preconditions** | The provider is registered; the subscription exists at Stripe with one item. |
| **Postconditions** | The subscription's item bills the new plan and cycle's price; the difference is invoiced. |
| **Requirements** | FR-SU-01, FR-SU-02, FR-SU-05, FR-CA-01 through FR-CA-10 |

**Main Flow**

1. The app calls `ChangePlanAsync` with the subscription id, the plan code and the cycle.
2. The system resolves the plan code and cycle to a price id.
3. The system reads the subscription and finds its single item.
4. The system updates the item to the new price with `proration_behavior` `always_invoice`.
5. The system returns Ok with `true`.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The plan code and cycle are not in the plan map | Rejected with `billing.unknown_plan`; Stripe is not called. |
| AF-02 | Stripe knows no such subscription | Rejected with Stripe's error code. |
| AF-03 | The subscription holds other than exactly one item | Unavailable; no update is sent. |
| AF-04 | Stripe refuses the update, for instance for a canceled subscription | Rejected with Stripe's error code. |
| AF-05 | Stripe fails, times out or is unreachable | Unavailable. |

---

### UC-06: Change a subscription's quantity

| Field | Value |
| --- | --- |
| **ID** | UC-06 |
| **Name** | Change a subscription's quantity |
| **Actors** | Consuming app, Stripe |
| **Description** | The app changes how many seats a subscription bills, prorated and invoiced at once. |
| **Preconditions** | The provider is registered; the subscription exists at Stripe with one item. |
| **Postconditions** | The subscription's item bills the new quantity; the difference is invoiced. |
| **Requirements** | FR-SU-03, FR-SU-04, FR-SU-05, FR-CA-01 through FR-CA-10 |

**Main Flow**

1. The app calls `ChangeQuantityAsync` with the subscription id and the quantity.
2. The system checks the quantity is at least one.
3. The system reads the subscription and finds its single item.
4. The system updates the item's quantity with `proration_behavior` `always_invoice`.
5. The system returns Ok with `true`.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The quantity is below one | Rejected with `billing.quantity_invalid`; Stripe is not called. |
| AF-02 | Stripe knows no such subscription | Rejected with Stripe's error code. |
| AF-03 | The subscription holds other than exactly one item | Unavailable; no update is sent. |
| AF-04 | Stripe refuses the update | Rejected with Stripe's error code. |
| AF-05 | Stripe fails, times out or is unreachable | Unavailable. |

---

### UC-07: Cancel a subscription

| Field | Value |
| --- | --- |
| **ID** | UC-07 |
| **Name** | Cancel a subscription |
| **Actors** | Consuming app, Stripe |
| **Description** | The app cancels a subscription at once, so Stripe takes no further payment. |
| **Preconditions** | The provider is registered; the app holds a subscription id. |
| **Postconditions** | The subscription is `canceled` at Stripe. |
| **Requirements** | FR-SU-06, FR-CA-01 through FR-CA-10 |

**Main Flow**

1. The app calls `CancelSubscriptionAsync` with the subscription id.
2. The system cancels it through Stripe's cancel endpoint, with no final invoice and no proration.
3. The system returns Ok with `true`.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Stripe knows no such subscription, or refuses because it is already canceled | Rejected with Stripe's error code; the app may confirm with UC-08. |
| AF-02 | Stripe fails, times out or is unreachable | Unavailable. |

---

### UC-08: Read whether a subscription is canceled

| Field | Value |
| --- | --- |
| **ID** | UC-08 |
| **Name** | Read whether a subscription is canceled |
| **Actors** | Consuming app, Stripe |
| **Description** | The app asks whether Stripe has canceled a subscription, typically after a refused cancel. |
| **Preconditions** | The provider is registered; the app holds a subscription id. |
| **Postconditions** | The app knows Canceled or NotCanceled, on Stripe's documented word only. |
| **Requirements** | FR-SU-07, FR-SU-08, FR-SU-09, FR-CA-01 through FR-CA-10 |

**Main Flow**

1. The app calls `GetSubscriptionStateAsync` with the subscription id.
2. The system reads the subscription.
3. The system answers Canceled for `canceled`, and NotCanceled for any other documented status.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The status is one Stripe does not document | Unavailable, never a guess. |
| AF-02 | Stripe knows no such subscription | Rejected with Stripe's error code. |
| AF-03 | Stripe fails, times out or is unreachable | Unavailable. |

---

### UC-09: Open the customer portal

| Field | Value |
| --- | --- |
| **ID** | UC-09 |
| **Name** | Open the customer portal |
| **Actors** | Consuming app, Stripe |
| **Description** | The app opens Stripe's billing portal for a customer, to manage payment methods and subscriptions. |
| **Preconditions** | The provider is registered; the customer exists at Stripe; the portal is configured in the Stripe account. |
| **Postconditions** | The app has the portal session's address. |
| **Requirements** | FR-PO-01, FR-PO-02, FR-PO-03, FR-CA-01 through FR-CA-10 |

**Main Flow**

1. The app calls `CreatePortalSessionAsync` with the customer id and, optionally, a subscription id.
2. The system creates a billing portal session for the customer, with no return address and no
   subscription focus.
3. The system returns Ok with the session's `url`.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Stripe knows no such customer, or the portal is not configured | Rejected with Stripe's error code. |
| AF-02 | Stripe fails, times out or is unreachable, or answers without a `url` | Unavailable. |

---

### UC-10: Read prices

| Field | Value |
| --- | --- |
| **ID** | UC-10 |
| **Name** | Read prices |
| **Actors** | Consuming app, Stripe |
| **Description** | The app reads the amount and currency of every mapped plan and product, to show them. |
| **Preconditions** | The provider is registered. |
| **Postconditions** | The app has one `Price` per plan map entry and cycle. |
| **Requirements** | FR-PR-01, FR-PR-02, FR-PR-03, FR-PR-04, FR-CA-01 through FR-CA-10 |

**Main Flow**

1. The app calls `GetPricesAsync`.
2. The system reads each mapped price id.
3. The system returns Ok with a `Price` per id: its code, its cycle (none for a one-off product), its
   `unit_amount` and its currency in upper case.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A mapped price has no `unit_amount` | Unavailable for the whole call. |
| AF-02 | Stripe knows no such price | Rejected with Stripe's error code, for the whole call. |
| AF-03 | Stripe fails, times out or is unreachable on any read | Unavailable for the whole call. |

---

### UC-11: Read a webhook

| Field | Value |
| --- | --- |
| **ID** | UC-11 |
| **Name** | Read a webhook |
| **Actors** | Consuming app, Stripe |
| **Description** | The app passes a webhook request Stripe sent; the system authenticates it against `now` and reads it into a neutral event. |
| **Preconditions** | The provider is registered; the app received a request on its webhook route. |
| **Postconditions** | The app has an Invalid, Unreadable or Event reading; nothing was acted on and no network call was made. |
| **Requirements** | FR-WH-01, FR-WH-02, FR-WH-03, FR-WH-04, FR-WH-05, FR-WH-06, FR-WH-07, FR-WH-08, FR-WH-09, FR-WH-10, FR-WH-11, FR-WH-12, FR-SU-10, FR-SU-11, FR-SU-12, FR-SU-13, FR-SU-14 |

**Main Flow**

1. The app calls `ReadWebhook` with the headers, the raw body and `now`.
2. The system finds `Stripe-Signature` in any case and verifies it with `EventUtility`, at `now`,
   within 300 seconds.
3. The system parses the event, without refusing a differing API version.
4. For a `customer.subscription.*` event, the system reads the subscription: neutral state and raw
   status, plan code and cycle from the item's price, quantity, trial end, period end, cancel-at-period
   end and cancel date, customer, and the reference when its proof verifies.
5. The system returns an Event reading with the event's id, type and time.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The signature header is missing, no `v1` matches, or the timestamp is outside 300 seconds of `now` | Invalid; nothing throws. |
| AF-02 | The request is authentic but its body is not an event with an id, a type and a time | Unreadable. |
| AF-03 | `checkout.session.completed` in `payment` mode with `paid`, or `checkout.session.async_payment_succeeded` | Event carrying a purchase: session id, customer, product code and quantity from metadata, amount and currency from the totals, the verified reference. |
| AF-04 | `checkout.session.completed` with `unpaid`, or `checkout.session.async_payment_failed` | Event carrying neither a subscription nor a purchase. |
| AF-05 | Any other event type | Event carrying neither a subscription nor a purchase. |
| AF-06 | The metadata's proof is missing, malformed or wrong | The event is read without a reference. |
| AF-07 | The subscription's status is undocumented | The subscription reads Unknown, with its raw status. |
| AF-08 | The item's price id is not in the plan map | The subscription is read with no plan code and no cycle. |

---

## 3. Use Case — Requirements Traceability

| Use Case | Requirements |
| --- | --- |
| UC-01: Register the provider | FR-RG-01 through FR-RG-16 |
| UC-02: Start a checkout | FR-CK-01 through FR-CK-19, FR-CA-01 through FR-CA-10 |
| UC-03: Read a checkout's state | FR-CK-20, FR-CK-21, FR-CA-01 through FR-CA-10 |
| UC-04: Cancel a checkout | FR-CK-22, FR-CK-23, FR-CA-01 through FR-CA-10 |
| UC-05: Change a subscription's plan | FR-SU-01, FR-SU-02, FR-SU-05, FR-CA-01 through FR-CA-10 |
| UC-06: Change a subscription's quantity | FR-SU-03, FR-SU-04, FR-SU-05, FR-CA-01 through FR-CA-10 |
| UC-07: Cancel a subscription | FR-SU-06, FR-CA-01 through FR-CA-10 |
| UC-08: Read whether a subscription is canceled | FR-SU-07, FR-SU-08, FR-SU-09, FR-CA-01 through FR-CA-10 |
| UC-09: Open the customer portal | FR-PO-01, FR-PO-02, FR-PO-03, FR-CA-01 through FR-CA-10 |
| UC-10: Read prices | FR-PR-01, FR-PR-02, FR-PR-03, FR-PR-04, FR-CA-01 through FR-CA-10 |
| UC-11: Read a webhook | FR-WH-01 through FR-WH-12, FR-SU-10 through FR-SU-14 |

---

## 4. State Diagrams

### 4.1 Checkout Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open : session created
    Open --> Paid : complete, paid or no payment required
    Open --> Processing : complete, delayed payment unpaid
    Processing --> Paid : async payment succeeded
    Open --> Expired : expires_at passed, or the app cancels
    Paid --> [*]
    Processing --> [*] : async payment failed
    Expired --> [*]
```

A completed session stays `complete` at Stripe even when its delayed payment fails; the purchase is
then never reported (UC-11 AF-04).

### 4.2 Subscription Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Incomplete : first payment pending
    [*] --> Trialing : trial on the price
    [*] --> Active : first payment made
    Incomplete --> Active : payment succeeds
    Incomplete --> IncompleteExpired : first payment never made
    Trialing --> Active : trial ends, payment succeeds
    Active --> PastDue : renewal fails
    PastDue --> Active : retry succeeds
    PastDue --> Unpaid : retries exhausted
    PastDue --> Canceled : retries exhausted
    Active --> Paused : paused
    Paused --> Active : resumed
    Active --> Canceled : canceled now, or at period end
    Unpaid --> Canceled : canceled
    IncompleteExpired --> [*]
    Canceled --> [*]
```

The package reports these transitions as Stripe sends them and never causes one except through UC-05,
UC-06 and UC-07.
