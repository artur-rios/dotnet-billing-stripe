---
title: Setting up the provider
weight: 30
description: What ArturRios.Billing.Stripe reads, and what to configure at Stripe for it.
---

`ArturRios.Billing.Stripe` is registered at start-up with the app's own settings prefix. With the prefix `MYAPP`,
every setting is read as `MYAPP_STRIPE_<NAME>`:

```csharp
services.AddStripeBilling(Environment.GetEnvironmentVariable, "MYAPP");
```

A missing or wrong setting fails registration with a message naming the setting, never its value.

## Test mode and live mode

Stripe has a test mode and a live mode, each with its own keys, prices and webhook endpoints. The package takes its
mode from the API key: an `sk_test_` key works in test mode, an `sk_live_` key in live mode. Create the prices,
coupons and webhook endpoint in the mode the key is for; ids from one mode are unknown in the other.

| Setting | Meaning |
| --- | --- |
| `_API_KEY` | **Secret.** The secret key, `sk_test_` or `sk_live_`. |
| `_WEBHOOK_SECRET` | **Secret.** The webhook endpoint's signing secret, `whsec_…`. |
| `_PRICE_IDS` | The price map: `plan:monthlyPriceId:yearlyPriceId` for each plan and `product:priceId` for each one-off product, comma-separated. |
| `_COUPON_IDS` | Optional. The coupon map: `code:stripeId` entries; a `promo_…` id is a promotion code, any other a coupon. |
| `_MERCHANT_MODEL` | `direct` or `managed`. |
| `_TAX` | Optional, `true` or `false`: Stripe Tax's automatic tax, with `direct` only. |
| `_SUCCESS_URL` | Optional: where the hosted checkout sends the customer back. |
| `_RETURN_URL` | Optional: where the embedded checkout sends the customer back. |

## The webhook endpoint

Register a webhook endpoint at Stripe, in the key's mode, at the API version the package pins (the [Technology Stack
Document](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/src/branch/develop/docs/requirements/Technology%20Stack%20Document.md)
names it), so event payloads match what the package reads. Send it these events:

- `checkout.session.completed`, `checkout.session.async_payment_succeeded` and `checkout.session.async_payment_failed`;
- `customer.subscription.created`, `customer.subscription.updated` and `customer.subscription.deleted` (the package
  reads every `customer.subscription.*` event it is sent).

Its signing secret is `_WEBHOOK_SECRET`. It also keys the proof that the reference in a session's metadata is the
app's own.

## Checkout styles

A checkout opens in one of two styles, and each needs its own address:

- **Hosted:** the customer goes to Stripe's page, and comes back to `_SUCCESS_URL`.
- **Embedded:** the app shows Stripe's checkout in its own page, which comes back to `_RETURN_URL`.

A checkout in a style whose address is not set is refused with `billing.style_not_configured`. Both addresses must be
absolute `https` addresses, or `http` on localhost.

## Merchant models

- **Direct** (`direct`): the app's owner is the seller, and Stripe processes the payments. Stripe Tax calculates tax
  when `_TAX` is `true`.
- **Managed Payments** (`managed`): Stripe is the merchant of record and handles tax itself, so `_TAX` must not be
  `true`.

As Stripe documented Managed Payments on 2026-12-10, it is open only to sellers in the locations Stripe lists (Brazil
was not one), for digital products only, each with an eligible tax code, and through Checkout only.

**Eligibility for Managed Payments is Stripe's decision**, not the package's: the package does not check it, and a
checkout Stripe refuses for it is Rejected with Stripe's error code. The app's terms and refund policy differ between
the two models, because under Managed Payments Stripe, not the app's owner, is the seller.
