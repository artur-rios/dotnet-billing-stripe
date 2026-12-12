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
| **Stripe** | The external payment provider: answers the API calls and sends the webhooks the app passes to `ReadWebhook`, and the engine to `ReadNotificationAsync`. |
| **Billing engine** | A .NET service, Moneta first, that registers the gateway package and calls `IPaymentGateway`; it holds every gateway operation. |
| **Customer's browser** | Runs Stripe.js and the Payment Element on the engine's page, and returns the confirmation token. |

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

    subgraph "Gateway"
        UC12[UC-12: Register the gateway]
        UC13[UC-13: Take a card]
        UC14[UC-14: Charge a saved card]
        UC15[UC-15: Start a Pix payment]
        UC16[UC-16: Refund a payment]
        UC17[UC-17: Read a payment and remove a saved card]
        UC18[UC-18: Read a gateway notification]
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
    ENG(("Billing engine")) --> UC12
    OPS --> UC12
    ENG --> UC13
    BRW(("Customer's browser")) --> UC13
    ENG --> UC14
    ENG --> UC15
    ENG --> UC16
    ENG --> UC17
    ENG --> UC18
    STRIPE --> UC18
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
| **Requirements** | FR-CK-01, FR-CK-02, FR-CK-03, FR-CK-04, FR-CK-05, FR-CK-06, FR-CK-07, FR-CK-08, FR-CK-09, FR-CK-10, FR-CK-11, FR-CK-12, FR-CK-13, FR-CK-14, FR-CK-15, FR-CK-16, FR-CK-17, FR-CK-18, FR-CK-19, FR-CK-24, FR-CA-01 through FR-CA-11 |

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
| AF-08 | The idempotency key is missing or longer than 255 characters | Rejected with `billing.idempotency_key_missing` or `billing.idempotency_key_too_long`; Stripe is not called. |
| AF-09 | The app repeats the call with the same key after a timeout | Stripe replays its first answer, so no second session is opened. |
| AF-10 | The request carries a customer email and no customer id | The session is created with that `customer_email`; with a customer id, no email is sent. |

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
| **Requirements** | FR-CK-22, FR-CK-23, FR-CA-01 through FR-CA-11 |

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
| AF-06 | The idempotency key is missing or longer than 255 characters | Rejected with the core's code; Stripe is not called. |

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
| **Requirements** | FR-SU-01, FR-SU-02, FR-SU-05, FR-CA-01 through FR-CA-11 |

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
| AF-06 | The idempotency key is missing or longer than 255 characters | Rejected with the core's code; Stripe is not called. |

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
| **Requirements** | FR-SU-03, FR-SU-04, FR-SU-05, FR-CA-01 through FR-CA-11 |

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
| AF-06 | The idempotency key is missing or longer than 255 characters | Rejected with the core's code; Stripe is not called. |

---

### UC-07: Cancel a subscription

| Field | Value |
| --- | --- |
| **ID** | UC-07 |
| **Name** | Cancel a subscription |
| **Actors** | Consuming app, Stripe |
| **Description** | The app cancels a subscription at once, so Stripe takes no further payment, or at the end of its period, so the customer keeps what was paid for. |
| **Preconditions** | The provider is registered; the app holds a subscription id. |
| **Postconditions** | The subscription is `canceled` at Stripe. |
| **Requirements** | FR-SU-06, FR-SU-15, FR-CA-01 through FR-CA-11 |

**Main Flow**

1. The app calls `CancelSubscriptionAsync` with the subscription id, Immediately, and an idempotency key.
2. The system cancels it through Stripe's cancel endpoint, with no final invoice and no proration,
   sending the key as `Idempotency-Key`.
3. The system returns Ok with `true`.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Stripe knows no such subscription, or refuses because it is already canceled | Rejected with Stripe's error code; the app may confirm with UC-08. |
| AF-02 | Stripe fails, times out or is unreachable | Unavailable. |
| AF-03 | The app asks AtPeriodEnd | The system updates the subscription with `cancel_at_period_end` true and answers Ok with `true`; Stripe keeps it `active` until the period ends. |
| AF-04 | The idempotency key is missing or longer than 255 characters | Rejected with the core's code; Stripe is not called. |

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
| **Description** | The app reads the amounts and currencies of every mapped plan and product, to show them. |
| **Preconditions** | The provider is registered. |
| **Postconditions** | The app has one `Price` per plan map entry and cycle. |
| **Requirements** | FR-PR-01, FR-PR-02, FR-PR-03, FR-PR-04, FR-CA-01 through FR-CA-10 |

**Main Flow**

1. The app calls `GetPricesAsync`.
2. The system reads each mapped price id, with its currency options.
3. The system returns Ok with a `Price` per id: its code, its cycle (none for a one-off product), and
   one `PriceAmount` for the price's own currency and one for each of its currency options, each
   currency in upper case.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A mapped price, or one of its currency options, has no `unit_amount` | Unavailable for the whole call. |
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

### UC-12: Register the gateway

| Field | Value |
| --- | --- |
| **ID** | UC-12 |
| **Name** | Register the gateway |
| **Actors** | Billing engine, App operator, Stripe |
| **Description** | The engine registers Stripe behind the gateway contract, either one account from settings or a factory that creates one gateway per seller account from its credentials, and checks the credentials with Stripe. |
| **Preconditions** | The engine references `ArturRios.Billing.Stripe.Gateway`; the operator holds a Stripe account's keys, signing secret and currencies. |
| **Postconditions** | `IPaymentGateway`, `ICardGateway` and `IPixGateway` resolve to a `StripePaymentGateway`, or `IPaymentGatewayFactory` to `StripePaymentGatewayFactory`; the credentials are known good. |
| **Requirements** | FR-GR-01 through FR-GR-09, FR-GR-17, FR-GR-19 through FR-GR-22 |

**Main Flow**

1. The engine calls `AddStripePaymentGateway(read, prefix)`, or `AddStripePaymentGatewayFactory()`.
2. From settings, the system reads `{PREFIX}_STRIPE_GATEWAY_API_KEY`, `_PUBLISHABLE_KEY`,
   `_WEBHOOK_SECRET` and `_CURRENCIES`, checks each, and registers the gateway, with no network call.
3. Through the factory, the engine reads `CredentialFields`, asks the seller for them, and calls
   `Create`; the system checks them the same way and answers Succeeded with the account's gateway.
4. The engine calls `CheckCredentialsAsync`; the system reads Stripe's balance and answers Succeeded
   with true.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | A setting is missing or malformed, or the two keys are of different modes. | Registration fails, naming the setting and never its value. |
| AF-02 | A credential field is missing or malformed. | `Create` answers Declined with `billing.credentials_invalid`, naming the field, with no call to Stripe. |
| AF-03 | Stripe refuses the secret key. | `CheckCredentialsAsync` answers Declined with Stripe's code. |
| AF-04 | Stripe fails, times out or is unreachable. | `CheckCredentialsAsync` answers Unavailable. |

---

### UC-13: Take a card

| Field | Value |
| --- | --- |
| **ID** | UC-13 |
| **Name** | Take a card |
| **Actors** | Billing engine, Customer's browser, Stripe |
| **Description** | The engine shows Stripe's Payment Element, and the customer types a card; the system confirms it on the server, paying, paying and saving, or saving it, and refuses a Brazilian card in any currency but BRL before Stripe is asked. |
| **Preconditions** | UC-12 is done. |
| **Postconditions** | A payment exists at Stripe, a card is saved to a customer, or both; or nothing was created. |
| **Requirements** | FR-GC-01 through FR-GC-10, FR-GS-07, FR-GS-08, FR-GR-10 through FR-GR-16, FR-GR-18 |

**Main Flow**

1. The engine calls `PrepareCardEntryAsync` with the amount, the mode and its reference; the system
   answers the publishable key and the Element's options, with no call to Stripe.
2. The browser shows the Payment Element, the customer types a card, and Stripe.js returns a
   confirmation token, which the engine passes to `ConfirmCardAsync` with its idempotency key.
3. The system reads the token's card preview; the card is not Brazilian, or the currency is BRL.
4. Saving with no customer, the system creates one; then it creates and confirms the PaymentIntent, or
   the SetupIntent in Save mode.
5. The system answers Succeeded with the payment and, when saving, the saved card with its issuing
   country.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The card's issuing country is `BR` and the currency is not BRL. | Declined with `billing.card_currency_mismatch`; no intent is created. |
| AF-02 | The issuer asks for 3-D Secure. | NeedsCustomer with the client secret and a pending confirmation whose `ConfirmationId` is the intent's id; the browser runs `handleNextAction`, and the engine reads the confirmation back with `GetCardConfirmationAsync`, or learns it from `payment_intent.*` or `setup_intent.*` events, getting the saved card once it succeeded. |
| AF-03 | The card is declined. | Declined with Stripe's decline code. |
| AF-04 | The token is unknown, used or expired. | Declined with Stripe's code. |
| AF-05 | The token's preview is not a card. | Unavailable. |
| AF-06 | The request is invalid, such as a zero amount to pay or a currency the gateway does not list. | Declined with the validator's `billing.` code, with no call to Stripe. |
| AF-07 | Stripe could not have acted: the connection was refused, or Stripe answered 401, 403, 429 or `lock_timeout`. | Unavailable with `OutcomeUnknown` false; the engine may retry or fall back. |
| AF-08 | The PaymentIntent is still `processing`. | Succeeded with the payment Pending. |
| AF-09 | Stripe answered a 5xx or `idempotency_key_in_use`, or the request timed out after it was sent. | Unavailable with `OutcomeUnknown` true; the engine settles it from the events, a repeat with the same key, or `FindPaymentAsync`, before taking the card anywhere else. |
| AF-10 | The engine reads back a confirmation whose customer step failed. | Declined with the intent's last error code. |

---

### UC-14: Charge a saved card

| Field | Value |
| --- | --- |
| **ID** | UC-14 |
| **Name** | Charge a saved card |
| **Actors** | Billing engine, Stripe |
| **Description** | The engine charges a saved card with the customer absent, for a renewal or a retry; the system refuses a Brazilian card in any currency but BRL before charging. |
| **Preconditions** | UC-12 is done; a card was saved by UC-13. |
| **Postconditions** | A payment exists at Stripe, or none was created. |
| **Requirements** | FR-GS-01, FR-GS-02, FR-GS-03, FR-GS-04, FR-GS-07, FR-GR-10 through FR-GR-16, FR-GR-18 |

**Main Flow**

1. The engine calls `ChargeSavedMethodAsync` with the card, its customer, the amount, its reference and
   an idempotency key.
2. The system reads the saved card: not Brazilian, or the currency is BRL.
3. The system creates and confirms an off-session PaymentIntent.
4. The system answers Succeeded with the payment, carrying the card charged.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The card's issuing country is `BR` and the currency is not BRL. | Declined with `billing.card_currency_mismatch`; no PaymentIntent is created. |
| AF-02 | The issuer asks for authentication (`authentication_required`). | NeedsCustomer with the client secret, the payment NeedsCustomer; the engine brings the customer back. |
| AF-03 | The card is declined. | Declined with Stripe's decline code. |
| AF-04 | Stripe could not have acted (connection refused, 401, 403, 429, `lock_timeout`). | Unavailable with `OutcomeUnknown` false; the engine may charge the backup method. |
| AF-05 | Stripe answered a 5xx or `idempotency_key_in_use`, or the request timed out after it was sent. | Unavailable with `OutcomeUnknown` true; the engine finds the payment by its reference (`FindPaymentAsync`) or waits for its event before charging anything else. |

---

### UC-15: Start a Pix payment

| Field | Value |
| --- | --- |
| **ID** | UC-15 |
| **Name** | Start a Pix payment |
| **Actors** | Billing engine, Stripe |
| **Description** | The engine starts a Pix payment in BRL; the system answers the QR code and its copy-and-paste payload, which the customer pays in their bank app before it expires. |
| **Preconditions** | UC-12 is done; Pix is activated on the Stripe account. |
| **Release** | Later release: the first release takes cards only (decided 2026-12-12). |
| **Postconditions** | A Pix PaymentIntent awaits the customer, Pending. |
| **Requirements** | FR-GX-01 through FR-GX-06, FR-GR-10 through FR-GR-16, FR-GR-18 |

**Main Flow**

1. The engine calls `StartPixPaymentAsync` with the amount in BRL, its reference, the expiry and an
   idempotency key.
2. The system creates and confirms a Pix PaymentIntent expiring then.
3. The system answers Succeeded with the payment id, the payload, the QR code image and the expiry.
4. The customer pays; the payment settles by a notification (UC-18) or `GetPaymentAsync` (UC-17).

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The currency is not BRL. | Declined with `billing.pix_currency_invalid`, with no call to Stripe. |
| AF-02 | Pix is not activated on the account, or Stripe refuses the expiry. | Declined with Stripe's code. |
| AF-03 | The answer carries no QR code. | Unavailable. |
| AF-04 | The code expires unpaid. | The payment ends Failed, reported by `payment_intent.payment_failed`. |
| AF-05 | Stripe fails, times out or is unreachable. | Unavailable. |

---

### UC-16: Refund a payment

| Field | Value |
| --- | --- |
| **ID** | UC-16 |
| **Name** | Refund a payment |
| **Actors** | Billing engine, Stripe |
| **Description** | The engine refunds a payment, whole or in part, in the payment's currency. |
| **Preconditions** | UC-12 is done; the payment succeeded. |
| **Postconditions** | A refund exists at Stripe, or none was created. |
| **Requirements** | FR-GF-01 through FR-GF-04, FR-GR-10 through FR-GR-16, FR-GR-18 |

**Main Flow**

1. The engine calls `RefundAsync` with the payment id, the amount and an idempotency key.
2. The system reads the payment: the currency is the payment's.
3. The system creates the refund and answers Succeeded with its id, amount and state.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The currency is not the payment's. | Declined with `billing.currency_not_supported`; no refund is created. |
| AF-02 | Stripe does not know the payment. | Declined with `resource_missing`. |
| AF-03 | The amount is beyond what is left to refund. | Declined with Stripe's code. |
| AF-04 | The refund is still pending. | Succeeded with the refund Pending; it settles by a notification. |
| AF-05 | Stripe fails, times out or is unreachable. | Unavailable. |

---

### UC-17: Read a payment and remove a saved card

| Field | Value |
| --- | --- |
| **ID** | UC-17 |
| **Name** | Read a payment and remove a saved card |
| **Actors** | Billing engine, Stripe |
| **Description** | The engine reads a payment's current state, to settle one a notification has not, and removes a saved card the customer no longer wants. |
| **Preconditions** | UC-12 is done. |
| **Postconditions** | The engine knows the payment's state; the card is detached. |
| **Requirements** | FR-GS-05, FR-GS-06, FR-GS-07, FR-GR-10 through FR-GR-16, FR-GR-18 |

**Main Flow**

1. The engine calls `GetPaymentAsync`; the system reads the PaymentIntent and answers its state.
2. The engine calls `RemoveSavedMethodAsync`; the system reads the card, finds it attached, detaches it
   and answers Succeeded with true.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | Stripe does not know the payment. | Declined with `resource_missing`. |
| AF-02 | Stripe no longer knows the card, or it is attached to no customer. | Succeeded with false. |
| AF-03 | A Pix payment awaits the customer. | Pending. |
| AF-04 | Stripe fails, times out or is unreachable. | Unavailable. |
| AF-05 | The engine holds only its reference, after an unknown outcome. | `FindPaymentAsync` searches PaymentIntents by `reference` and answers the latest, or null; a null within a minute of the request settles nothing. |

---

### UC-18: Read a gateway notification

| Field | Value |
| --- | --- |
| **ID** | UC-18 |
| **Name** | Read a gateway notification |
| **Actors** | Billing engine, Stripe |
| **Description** | The engine passes a webhook Stripe sent to its gateway endpoint; the system verifies it against the engine's `now` and reads it as a neutral gateway event, never acting on it. |
| **Preconditions** | UC-12 is done; the endpoint is registered with the events of FR-GN-07. |
| **Postconditions** | The engine holds an Accepted event, or knows to refuse or ignore the request. |
| **Requirements** | FR-GN-01 through FR-GN-07 |

**Main Flow**

1. The engine calls `ReadNotificationAsync` with the headers, the body and `now`.
2. The system verifies `Stripe-Signature` within 300 seconds of `now`.
3. The system maps the event and answers Accepted with its type, Stripe's event id, the object's id,
   the reference and the time it occurred.

**Alternative Flows**

| ID | Condition | Outcome |
| --- | --- | --- |
| AF-01 | The header is missing, no signature matches, or the timestamp is outside the tolerance. | Refused. |
| AF-02 | The verified body is not an event. | Refused. |
| AF-03 | The event is one the gateway does not map, or a Pix code to show, or a refund still pending. | Ignored. |
| AF-04 | A dispute event. | Accepted, naming the disputed payment, the dispute's id in `DisputeId`. |
| AF-06 | `setup_intent.succeeded` or `setup_intent.setup_failed`. | Accepted as MethodSaved or MethodSaveFailed, naming the SetupIntent, its `reference` metadata carried. |
| AF-05 | The event's API version differs from the pinned one. | Read as usual. |

---

## 3. Use Case — Requirements Traceability

| Use Case | Requirements |
| --- | --- |
| UC-01: Register the provider | FR-RG-01 through FR-RG-16 |
| UC-02: Start a checkout | FR-CK-01 through FR-CK-19, FR-CK-24, FR-CA-01 through FR-CA-11 |
| UC-03: Read a checkout's state | FR-CK-20, FR-CK-21, FR-CA-01 through FR-CA-10 |
| UC-04: Cancel a checkout | FR-CK-22, FR-CK-23, FR-CA-01 through FR-CA-11 |
| UC-05: Change a subscription's plan | FR-SU-01, FR-SU-02, FR-SU-05, FR-CA-01 through FR-CA-11 |
| UC-06: Change a subscription's quantity | FR-SU-03, FR-SU-04, FR-SU-05, FR-CA-01 through FR-CA-11 |
| UC-07: Cancel a subscription | FR-SU-06, FR-SU-15, FR-CA-01 through FR-CA-11 |
| UC-08: Read whether a subscription is canceled | FR-SU-07, FR-SU-08, FR-SU-09, FR-CA-01 through FR-CA-10 |
| UC-09: Open the customer portal | FR-PO-01, FR-PO-02, FR-PO-03, FR-CA-01 through FR-CA-10 |
| UC-10: Read prices | FR-PR-01, FR-PR-02, FR-PR-03, FR-PR-04, FR-CA-01 through FR-CA-10 |
| UC-11: Read a webhook | FR-WH-01 through FR-WH-12, FR-SU-10 through FR-SU-14 |
| UC-12: Register the gateway | FR-GR-01 through FR-GR-09, FR-GR-17, FR-GR-19 through FR-GR-22 |
| UC-13: Take a card | FR-GC-01 through FR-GC-10, FR-GS-07, FR-GS-08, FR-GR-10 through FR-GR-16, FR-GR-18 |
| UC-14: Charge a saved card | FR-GS-01 through FR-GS-04, FR-GS-07, FR-GR-10 through FR-GR-16, FR-GR-18 |
| UC-15: Start a Pix payment *(later release)* | FR-GX-01 through FR-GX-06, FR-GR-10 through FR-GR-16, FR-GR-18 |
| UC-16: Refund a payment | FR-GF-01 through FR-GF-04, FR-GR-10 through FR-GR-16, FR-GR-18 |
| UC-17: Read a payment and remove a saved card | FR-GS-05, FR-GS-06, FR-GS-07, FR-GS-08, FR-GR-10 through FR-GR-16, FR-GR-18 |
| UC-18: Read a gateway notification | FR-GN-01 through FR-GN-07 |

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

### 4.3 Gateway PaymentIntent Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Processing : confirmed, card accepted, settling
    [*] --> RequiresAction : 3-D Secure, or a Pix code to pay
    [*] --> Succeeded : confirmed and paid
    [*] --> RequiresPaymentMethod : declined
    Processing --> Succeeded
    RequiresAction --> Succeeded : customer completes the step, or pays the Pix code
    RequiresAction --> RequiresPaymentMethod : step fails, or the Pix code expires
    RequiresPaymentMethod --> Canceled : canceled
    Succeeded --> [*]
    Canceled --> [*]
```

The gateway reports each as BR-31 maps it — Processing Pending, RequiresAction NeedsCustomer (Pending
for a Pix code), Succeeded Succeeded, RequiresPaymentMethod Failed, Canceled Canceled — and never
causes a transition except by UC-13 to UC-16.
