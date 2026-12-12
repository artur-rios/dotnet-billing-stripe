# Testing Specification Document — ArturRios.Billing.Stripe

## 1. Purpose

This document defines **how a use case is tested once it has been implemented**. It is a standard to
be followed by any human or agent that builds tests for this package, so that every use case in the
[Use Case Specification Document](Use%20Case%20Specification%20Document.md) receives the same shape of
testing, with the same tools, naming, and structure.

The rule is simple:

> **After a use case is developed, tests are built for it in the same change — before it is considered
> done.** A use case without its tests is incomplete. The failing test is written first, then the code.

The tools and versions used are defined in the
[Technology Stack Document](Technology%20Stack%20Document.md); when the tests run in the delivery flow
is defined in the [Development Workflow Document](Development%20Workflow%20Document.md).

## 2. Testing philosophy

1. **Behavior-driven.** Tests describe *behavior* — what the app gets back from `IBillingProvider` and
   what request Stripe receives — not implementation.
2. **Test at the right layer.** Every operation is tested through the public provider, registered the
   way an app registers it, with only the HTTP handler beneath Stripe.net replaced. Settings parsing is
   tested through registration.
3. **Isolation from Stripe.** No test calls Stripe's API or uses a live key. Stripe is a stubbed HTTP
   handler that answers with recorded payloads and records every request it receives.
4. **Realism where it is cheap.** The real Stripe.net client serializes the requests and parses the
   answers, so a test proves the package works with the library as shipped. Webhooks are signed with
   Stripe.net's own `EventUtility.GenerateSignatureHeader` at a timestamp the test chooses.
5. **Conformance, twice.** The `ArturRios.Billing.Testing` suite runs against this package once per
   merchant model, `direct` and `managed`; its gateway suites run against the gateway package.
7. **The gateway the same way.** The gateway package is tested through `StripePaymentGateway` and its
   factory, registered as an engine registers them, against its own stub of Stripe's API, with recorded
   confirmation tokens, PaymentIntents, SetupIntents, PaymentMethods, refunds and events. A Brazilian
   test card is a recorded token whose card country is `BR`.
6. **Same pattern every time.** The workflow in §8 is applied identically to every use case.

## 3. What to test for each use case

| Artifact produced | Test kind | Test location |
| --- | --- | --- |
| Registration and `StripeOptions` validation (UC-01) | Unit | `tests/Registration/` |
| Checkout operations (UC-02 to UC-04) | Unit | `tests/Checkouts/` |
| Subscription operations (UC-05 to UC-08) | Unit | `tests/Subscriptions/` |
| Portal and prices (UC-09, UC-10) | Unit | `tests/Portal/`, `tests/Prices/` |
| Webhook reading (UC-11) | Unit | `tests/Webhooks/` |
| Result mapping and logging (FR-CA) | Unit | `tests/Calls/`, plus the conformance runs |
| Conformance to the contract | Unit (conformance kit) | `tests/Conformance/` |
| Gateway registration, factory and results (UC-12, FR-GR) | Unit | `tests/ArturRios.Billing.Stripe.Gateway.Tests/Registration/`, `Calls/` |
| Card entry and confirmation (UC-13) | Unit | `…Gateway.Tests/Cards/` |
| Saved cards and payments (UC-14, UC-17) | Unit | `…Gateway.Tests/SavedMethods/`, `Payments/` |
| Pix (UC-15, later release) and refunds (UC-16) | Unit | `…Gateway.Tests/Pix/`, `Refunds/` |
| Gateway notifications (UC-18) | Unit | `…Gateway.Tests/Notifications/` |
| Conformance to the gateway contract | Unit (the kit's gateway suites) | `…Gateway.Tests/Conformance/` |

Deliberately **not** tested on their own: the neutral records of `ArturRios.Billing` (tested in that
package), Stripe.net's own behavior, and plain data holders with no logic, such as `StripeOptions`'
properties.

## 4. Test project layout

The test tree mirrors the package's feature folders; a production type `X` is tested by `XTests`.

```
src/ArturRios.Billing.Stripe.sln
src/ArturRios.Billing.Stripe/            ArturRios.Billing.Stripe.csproj
├── Registration/        StripeBillingRegistration, StripeOptions
├── Checkouts/
├── Subscriptions/
├── Portal/
├── Prices/
├── Webhooks/            StripeWebhookReader
└── Calls/               the Stripe gateway and result mapping
tests/ArturRios.Billing.Stripe.Tests/    ArturRios.Billing.Stripe.Tests.csproj
├── Registration/        StripeBillingRegistrationTests, StripeOptionsTests
├── Checkouts/           CreateCheckoutTests, CheckoutStateTests, CancelCheckoutTests
├── Subscriptions/       ChangePlanTests, ChangeQuantityTests, CancelSubscriptionTests, SubscriptionStateTests
├── Portal/              PortalSessionTests
├── Prices/              PricesTests
├── Webhooks/            StripeWebhookReaderTests
├── Calls/               StripeCallResultTests, StripeHttpLoggingTests
├── Conformance/         DirectModelConformanceTests, ManagedModelConformanceTests
└── Support/             StripeStub, StripeEvents (recorded payloads), StripeSettings
```

The gateway package has its own project and test project, one folder per project (the Operations
Document §2.3):

```
src/ArturRios.Billing.Stripe.Gateway/
├── Registration/        StripeGatewayRegistration, StripeGatewaySettings, StripePaymentGatewayFactory
├── Calls/               result mapping and logging
├── Cards/  SavedMethods/  Payments/  Pix/  Refunds/
├── Notifications/       StripeNotificationReader
└── StripePaymentGateway.cs
tests/ArturRios.Billing.Stripe.Gateway.Tests/
├── Registration/        StripeGatewayRegistrationTests, StripePaymentGatewayFactoryTests
├── Calls/               StripeGatewayResultTests, StripeGatewayLoggingTests
├── Cards/               PrepareCardEntryTests, ConfirmCardTests
├── SavedMethods/        ChargeSavedMethodTests, RemoveSavedMethodTests
├── Payments/            GetPaymentTests
├── Pix/                 StartPixPaymentTests
├── Refunds/             RefundTests
├── Notifications/       StripeNotificationReaderTests
├── Conformance/         StripeGatewayConformanceTests, StripeGatewayNotificationConformanceTests
└── Support/             StripeGatewayStub, recorded payloads, the fixture
```

## 5. Naming & structure

Every test is named with the **Given-When-Then** pattern:

```
GivenAnOpenSession_WhenTheCheckoutIsCanceled_ThenItIsExpiredAndCanceledIsReturned
```

Every test carries a category trait and follows the Given/When/Then shape:

```csharp
[Trait("Category", "Unit")]
public class CancelCheckoutTests
{
    [Fact]
    public async Task GivenAnExpiredSession_WhenTheCheckoutIsCanceled_ThenAlreadyExpiredIsReturned()
    {
        // Given: the stub answers the session read with status "expired"
        var stub = StripeStub.Answering(StripeEvents.ExpiredSession);
        var provider = StripeSettings.Direct().Build(stub);

        // When
        var result = await provider.CancelCheckoutAsync("cs_test_1", CancellationToken.None);

        // Then: no expire call was made
        Assert.Equal(CheckoutCancellationStates.AlreadyExpired, result.Value!.State);
        Assert.DoesNotContain(stub.Requests, r => r.Path.EndsWith("/expire"));
    }
}
```

## 6. Unit testing standard

### 6.1 Scope of a unit test

One test exercises one operation of the registered provider for one condition, and asserts both the
billing result the app receives and, where it matters, the request the stub recorded (mode, UI mode,
line item, metadata, discount, Managed Payments flag, proration behavior). A test never reaches
Stripe's real API, the system clock, or the environment's variables: settings come from a dictionary
the test builds, and `now` from a fixed value.

### 6.2 Test doubles

| Collaborator | Double |
| --- | --- |
| Stripe's API | `StripeStub`, built on the conformance kit's programmable `HttpMessageHandler`, implementing the kit's stub interface. |
| Settings | A dictionary-backed `read` function. |
| Clock | A fixed `DateTimeOffset` passed as `now`; the kit's fixed clock where a test needs one. |
| Logs | The kit's log capture. |

No mocking library is used: the stub and the kit's helpers cover every collaborator, and a second way
of faking would let tests drift apart.

### 6.3 Coverage per unit

For each operation, walk this checklist:

- [ ] The main flow, asserting the result and the recorded request.
- [ ] Each library refusal before any call (`billing.` codes), asserting the stub recorded nothing.
- [ ] A 4xx answer: Rejected with Stripe's error code.
- [ ] A 5xx answer, a timeout and a network failure: Unavailable.
- [ ] An answer that is not what was asked: Unavailable.
- [ ] Each mapped status, and an undocumented one.
- [ ] Both styles and both merchant models where the operation depends on them.
- [ ] No log line contains an id, key, secret, reference or body.

## 7. Conformance testing standard

### 7.1 Scope

`DirectModelConformanceTests` and `ManagedModelConformanceTests` derive from the
`ArturRios.Billing.Testing` suite. Each supplies the provider fixture (registration with the kit's
prefix and settings, and the merchant model), the `StripeStub`, a webhook signer built on
`EventUtility.GenerateSignatureHeader`, and the capability declaration:

| Capability | Declared value |
| --- | --- |
| Checkout styles | Hosted and embedded |
| Checkout can be canceled | Yes |
| Subscription statuses | `incomplete`, `incomplete_expired`, `trialing`, `active`, `past_due`, `unpaid`, `paused`, `canceled`, each with its neutral state (FR-SU-10) |
| Checkout statuses | `open`, `complete` with `paid`, `no_payment_required` or `unpaid`, `expired`, each with its neutral state (FR-CK-20) |
| Webhook tolerance | 300 seconds |
| Takes idempotency keys | Yes (FR-CA-11) |

The gateway package's `StripeGatewayConformanceTests` and `StripeGatewayNotificationConformanceTests`
derive `PaymentGatewayConformance<TFixture>` and `GatewayNotificationConformance<TFixture>` with this
declaration:

| Capability | Declared value |
| --- | --- |
| Company | `stripe` |
| Currencies | `BRL`, `USD` |
| Method interfaces | `ICardGateway` (`IPixGateway` joins in the later release that takes Pix) |
| Idempotency keys passed to the company | Yes |
| Issuing country reported | Yes, from the card preview and the saved card |
| Notifications verified by | Signature (`Stripe-Signature`), 300-second tolerance |
| Notification kinds | The events of BR-34, each with its neutral type; `customer.created` as the unmapped kind |
| Factory credentials | `api_key`, `publishable_key`, `webhook_secret`, `currencies` |

### 7.2 External dependencies

None: the kit drives the same stub the unit tests use. Stripe's test mode is used only for manual
checks before a release, never by the suite. For the gateway, those checks are the release checklist's
run of FR-GR-21, with the Stripe CLI forwarding events to a local endpoint.

### 7.3 Coverage per entry point

The kit's suite covers every `IBillingProvider` member against the contract's rules. Both runs must
pass in full; a kit failure names the contract rule the package broke.

## 8. Per-use-case workflow

Apply this every time:

1. List the use case's main flow and every `AF-xx`, and the FR each one traces to.
2. Add or reuse recorded Stripe payloads in `tests/Support/StripeEvents` for each condition.
3. Write the failing test for the main flow, then make it pass.
4. Write a failing test for each alternative flow, then make it pass.
5. Run the conformance suites under both merchant models.
6. Run the full suite and keep it green.

## 9. Running the suites

```bash
dotnet test src/ArturRios.Billing.Stripe.sln
```

| Suite | Command |
| --- | --- |
| Unit (every test of both packages, the conformance runs included) | `dotnet test src/ArturRios.Billing.Stripe.sln --filter "Category=Unit"` |
| CI, with coverage | `ci/coverage.sh` |

Every test carries `[Trait("Category", "Unit")]`; `ci/test.sh` fails on a test with no category, and
`ci/coverage.sh` fails if any test is skipped. No coverage threshold is set; every test must run and
pass.
