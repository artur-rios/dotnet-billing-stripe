---
title: Setting up the gateway
weight: 40
description: What ArturRios.Billing.Stripe.Gateway reads, and what to configure at Stripe for it.
---

`ArturRios.Billing.Stripe.Gateway` puts a Stripe account behind `ArturRios.Billing.Gateway`'s `IPaymentGateway`. It is
registered for one account, from settings read as `{PREFIX}_STRIPE_GATEWAY_<NAME>`, or as a factory that creates one
gateway per seller account from credentials the engine stores:

```csharp
// One account, from settings read as MYAPP_STRIPE_GATEWAY_*:
services.AddStripePaymentGateway(Environment.GetEnvironmentVariable, "MYAPP");
// Or one gateway per seller account, created from stored credentials:
services.AddStripePaymentGatewayFactory();
```

## Settings and factory credentials

| Setting | Factory field | Meaning |
| --- | --- | --- |
| `_GATEWAY_API_KEY` | `api_key` | **Secret.** The secret key, `sk_test_` or `sk_live_`. |
| `_GATEWAY_PUBLISHABLE_KEY` | `publishable_key` | The publishable key, `pk_test_` or `pk_live_`, in the secret key's mode; the browser's Payment Element uses it. |
| `_GATEWAY_WEBHOOK_SECRET` | `webhook_secret` | **Secret.** The gateway endpoint's signing secret, `whsec_…`. |
| `_GATEWAY_CURRENCIES` | `currencies` | The currencies to charge, comma-separated, such as `BRL,USD`. |

The gateway package stores nothing: a billing engine that holds many sellers' credentials stores them itself, and
passes them to the factory.

## The webhook endpoint

The gateway's webhook endpoint is its own, separate from the provider's, with its own signing secret. Register it at
the API version the package pins, with these events:

- `payment_intent.succeeded`, `payment_intent.payment_failed` and `payment_intent.requires_action`;
- `setup_intent.succeeded` and `setup_intent.setup_failed`;
- `refund.created`, `refund.updated` and `refund.failed`;
- `charge.dispute.created`, `charge.dispute.updated` and `charge.dispute.closed`;
- `payment_method.updated`, `payment_method.automatically_updated` and `payment_method.detached`.

## Pix

Pix comes in a later release. It must then be activated on the Stripe account, in the Dashboard, before the gateway
can take it.

## A Brazilian account's limits

As Stripe documented on 2026-12-12, a Brazilian account:

- charges cards in about 135 currencies, but Brazilian cards in BRL only;
- takes Visa and Mastercard, but not American Express;
- has a minimum charge of 0.50 BRL, and settles in BRL only;
- pays out 30 days after a domestic card payment, 5 days after an international one, and 2 business days after Pix;
- cannot use Pix Automático.

## The test-mode run before a release

The suite always runs against a stubbed Stripe. Before each release, the gateway is also tried by hand against
Stripe's test mode, with test-mode keys only and the Stripe CLI forwarding the events above: a card paid, paid and
saved, and saved; a Brazilian test card in USD refused; a 3-D Secure card; an off-session charge; a refund; and each
event read. The [contributing guide](../contributing/) has the checklist.
