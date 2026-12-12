---
title: Documentation
linkTitle: Documentation
weight: 20
description: >-
  Stripe for ArturRios.Billing: a billing provider for .NET apps, and a payment gateway billing engines charge cards through.
---

This repository ships two packages, at one version:

| Package | What it is |
| --- | --- |
| `ArturRios.Billing.Stripe` | `ArturRios.Billing`'s `IBillingProvider` on Stripe Billing: Checkout Sessions, subscriptions and the customer portal, under the direct or the Managed Payments merchant model. |
| `ArturRios.Billing.Stripe.Gateway` | `ArturRios.Billing.Gateway`'s `IPaymentGateway` on Stripe: cards through the Payment Element, saved cards, payments, refunds and notifications. |

> Neither package is on nuget.org yet. `0.1.0`, the first release, publishes the gateway package and the provider
> package together; the
> [specifications](https://git.techcraftsmen.net/artur-rios/dotnet-billing-stripe/src/branch/develop/docs/requirements)
> are the reference for how they behave.

## Requirements

- .NET 10.0 or later
- A Stripe account: test mode for trying it, live mode for production

## Installation

```bash
dotnet add package ArturRios.Billing.Stripe
dotnet add package ArturRios.Billing.Stripe.Gateway
```

[Setting up the provider](provider/) and [Setting up the gateway](gateway/) say what each package reads and what to
configure at Stripe.

## Legal Details

This project is licensed under the [Artur Rios Attribution License](https://github.com/artur-rios/dotnet-billing-stripe/blob/main/LICENSE). It is free and open source: you may view, use, fork, modify, and extend it, provided you credit the author, Artur Rios, with a link to [artur-rios.tech](https://artur-rios.tech) or [github.com/artur-rios](https://github.com/artur-rios).
