# Operations & Infrastructure Document — ArturRios.Billing.Stripe

## 1. Introduction

### 1.1 Purpose

This document captures **cross-cutting platform concerns** for **ArturRios.Billing.Stripe** and
**ArturRios.Billing.Stripe.Gateway** that fall
outside the billing domain modeled in the [Vision Document](Vision%20Document.md),
[System Requirements Document](System%20Requirements%20Document.md), and
[Use Case Specification Document](Use%20Case%20Specification%20Document.md).

These are capabilities of the *repository and package* rather than the domain, so they are documented
here to keep the domain documents focused while still tracking the work formally. The specific
technologies and versions are defined once in the
[Technology Stack Document](Technology%20Stack%20Document.md) and referenced from here rather than
duplicated.

### 1.2 Scope

- The technical foundation: repository layout, projects, references and house files.
- Configuration: the settings the package reads and which are secrets.
- Logging: what the package writes and what it never writes.
- Environments: local, CI, Stripe test mode and live mode.
- Build and delivery: CI checks, packaging, the documentation site and releases.

The package is a library with no runtime surface of its own, so it has no health or monitoring
endpoints.

---

## 2. Technical Foundation

### 2.1 Overview

The repository holds two packable class libraries, `ArturRios.Billing.Stripe` and
`ArturRios.Billing.Stripe.Gateway`, each with its test project, one folder per project, laid out like
`dotnet-jwt`, the house reference library, and released together from one tag as `dotnet-billing`'s two
packages are. The foundation establishes the solution, the references to `ArturRios.Billing`,
`ArturRios.Billing.Gateway` and (for tests) `ArturRios.Billing.Testing`, the CI scripts and the
pipeline file, the house files, and the Hugo documentation site under `docs/`, beside the
specifications in `docs/initial/` and `docs/requirements/`. Every use case is built on top of it.

### 2.2 Solution Architecture

```mermaid
graph TD
    subgraph Package
        PKG[ArturRios.Billing.Stripe<br/>provider, registration, webhook reader]
        GWP[ArturRios.Billing.Stripe.Gateway<br/>gateway, factory, notification reader]
    end

    subgraph Tests
        TST[ArturRios.Billing.Stripe.Tests<br/>unit and conformance tests]
        GWT[ArturRios.Billing.Stripe.Gateway.Tests<br/>unit and gateway conformance tests]
    end

    subgraph Dependencies
        CORE[ArturRios.Billing<br/>contract and helpers]
        GWC[ArturRios.Billing.Gateway<br/>gateway contract]
        KIT[ArturRios.Billing.Testing<br/>conformance kit]
        SNET[Stripe.net]
    end

    PKG --> CORE
    PKG --> SNET
    TST --> PKG
    TST --> KIT
    KIT --> CORE
    GWP --> GWC
    GWP --> SNET
    GWT --> GWP
    GWT --> KIT
    GWC --> CORE
```

### 2.3 Repository Layout

```
dotnet-billing-stripe/
├── src/
│   ├── ArturRios.Billing.Stripe.sln
│   ├── ArturRios.Billing.Stripe/           ArturRios.Billing.Stripe.csproj: the provider
│   └── ArturRios.Billing.Stripe.Gateway/   ArturRios.Billing.Stripe.Gateway.csproj: the gateway
├── tests/
│   ├── ArturRios.Billing.Stripe.Tests/
│   └── ArturRios.Billing.Stripe.Gateway.Tests/
├── ci/
│   ├── test.sh
│   ├── coverage.sh
│   ├── pack.sh
│   └── branch-policy.sh
├── docs/
│   ├── initial/          the brainstorm and the initial documents
│   ├── requirements/     these specifications
│   ├── hugo.toml         the documentation site
│   └── content/
├── yggdrasil.yml
├── Dockerfile            the documentation site's image
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── LICENSE
├── .editorconfig
└── renovate.json
```

### 2.4 Platform Requirements

| ID | Requirement |
| --- | --- |
| IR-01 | The repository shall follow the layout of §2.3: the solution `src/ArturRios.Billing.Stripe.sln`, holding the packable projects `src/ArturRios.Billing.Stripe/` and `src/ArturRios.Billing.Stripe.Gateway/` and the test projects `tests/ArturRios.Billing.Stripe.Tests/` and `tests/ArturRios.Billing.Stripe.Gateway.Tests/`, one folder per project, so no project's sources fall under another's. |
| IR-02 | The packable project shall have the PackageId `ArturRios.Billing.Stripe`, target the framework of the Technology Stack Document, generate its XML documentation file, and start at version `0.1.0`. |
| IR-03 | The packable project shall reference `ArturRios.Billing` and Stripe.net; the test project shall reference the packable project and `ArturRios.Billing.Testing`. |
| IR-04 | The test project shall use the test tools of the Technology Stack Document, and the empty suite shall pass with `dotnet test src/ArturRios.Billing.Stripe.sln`. |
| IR-05 | `ci/test.sh` shall restore, check formatting with `dotnet format --verify-no-changes`, build in Release, and fail on any test without a `Category` trait. The `coverage` check runs it first; it runs no test itself. |
| IR-06 | `ci/coverage.sh` shall run every test once with coverage, fail if any test is skipped, and build the HTML coverage report. |
| IR-07 | `ci/pack.sh` shall pack the package with the version of the owner's release tag, and fail when the project's `<Version>` differs. |
| IR-08 | `ci/branch-policy.sh` shall check that a `release/x.y.z` pull request into `main` carries `x.y.z` in `<Version>`. |
| IR-09 | `yggdrasil.yml` shall declare the `coverage` check alone, which runs `ci/test.sh` before the tests (there is no separate `test` check, as in `dotnet-jwt`), the branch policy, the docs site's `deploy.inputs: [coverage]`, and `publish.nuget`, as `dotnet-jwt`'s does. |
| IR-10 | The repository shall carry `CONTRIBUTING.md` (branching and release flow), `CHANGELOG.md` (Keep a Changelog), `LICENSE` (Artur Rios Attribution License), `.editorconfig` and `renovate.json`, from `dotnet-jwt`. |
| IR-11 | The repository shall carry a Hugo documentation site under `docs/` and its `Dockerfile`, serving the coverage report at `/coverage-report/`, as `dotnet-jwt` does. |
| IR-12 | The README shall cover: setting up Stripe in test mode and live; the API key and its mode; registering the webhook endpoint at the pinned API version with the events the package reads; the signing secret; the price and coupon maps; both checkout styles and the `_SUCCESS_URL` and `_RETURN_URL` they need; Stripe Tax; and both merchant models, with Managed Payments' limits as Stripe documented them on 2026-12-10 (eligible seller locations, Brazil not among them; digital products only, each with an eligible tax code; Checkout only). |
| IR-13 | The README and the docs site shall state that eligibility for Managed Payments is Stripe's decision, and that the apps' terms and refund policy differ between the two models. |
| IR-14 | The gateway project shall have the PackageId `ArturRios.Billing.Stripe.Gateway`, reference `ArturRios.Billing.Gateway` and Stripe.net, and carry the same `<Version>` and package metadata as `ArturRios.Billing.Stripe`; its test project shall reference it and `ArturRios.Billing.Testing`. |
| IR-15 | `ci/pack.sh` shall pack both packages with the version of the owner's tag, and fail when either project's `<Version>` differs from it or from the other's; `ci/branch-policy.sh` shall check both; `yggdrasil.yml`'s `publish.nuget` shall push both from the one tag. |
| IR-16 | The README and the docs site shall cover the gateway: its settings and factory credentials, registering its own webhook endpoint with the events of FR-GN-07, activating Pix, the Brazilian account's limits (FR-GR-22), and the by-hand test-mode run of the release checklist (FR-GR-21). |

---

## 3. Configuration

The app supplies settings through a `read` function and a prefix it chooses; each is read as
`{PREFIX}_STRIPE_<NAME>`. An app may instead pass a ready `StripeOptions`. No value is ever written
into this document, a log or an error message.

| Setting | Mechanism | Notes |
| --- | --- | --- |
| `_API_KEY` | App-supplied setting | **Secret.** `sk_test_` or `sk_live_`; sets the mode. |
| `_WEBHOOK_SECRET` | App-supplied setting | **Secret.** `whsec_`; authenticates webhooks and keys the reference proof. |
| `_PRICE_IDS` | App-supplied setting | `plan:monthlyPriceId:yearlyPriceId` and `product:priceId` entries, comma-separated. |
| `_COUPON_IDS` | App-supplied setting | Optional. `code:stripeId` entries; a `promo_…` id is a promotion code, any other a coupon. |
| `_MERCHANT_MODEL` | App-supplied setting | `direct` or `managed`. |
| `_TAX` | App-supplied setting | Optional, `true` or `false`; `true` only with `direct`. |
| `_SUCCESS_URL` | App-supplied setting | Optional; needed by the hosted style. |
| `_RETURN_URL` | App-supplied setting | Optional; needed by the embedded style. |
| Plan codes, reference proof options | Registration options | Passed in code by the app, not read from settings. |
| `_GATEWAY_API_KEY` | App-supplied setting, or the factory's `api_key` | **Secret.** The gateway's `sk_test_` or `sk_live_` key. |
| `_GATEWAY_PUBLISHABLE_KEY` | App-supplied setting, or `publishable_key` | `pk_test_` or `pk_live_`, in the secret key's mode; sent to the browser. |
| `_GATEWAY_WEBHOOK_SECRET` | App-supplied setting, or `webhook_secret` | **Secret.** The gateway endpoint's `whsec_` secret. |
| `_GATEWAY_CURRENCIES` | App-supplied setting, or `currencies` | Comma-separated currency codes, such as `BRL,USD`. |

Moneta stores each seller's credentials itself, encrypted, and passes them to the factory; the
gateway package stores nothing.

A missing or wrong setting fails registration, naming the setting and never its value.

---

## 4. Logging & Monitoring

The package logs through `ILogger<T>` from the app's logging setup; it chooses no format or destination
of its own. It logs only failures, at Warning, naming the operation, the HTTP status and Stripe's error
code.

| Concern | Approach |
| --- | --- |
| Log format | Structured message templates; the app's logging setup decides the output format. |
| Destination | Whatever the app configures. |
| HTTP client logging | `IHttpClientFactory`'s default loggers are removed, because they write full request addresses, ids included. |
| Never logged | The API key, the signing secret, references, proofs, Stripe ids, request and response bodies, real request paths; and in the gateway, the publishable key, client secrets, confirmation tokens and card details. |

---

## 5. Environments

| Environment | Purpose | Differences |
| --- | --- | --- |
| Local | Development and the test suite | Stripe is a stub; no key or network is needed. |
| CI (Jenkins) | The `coverage` check on every pull request, packing on the owner's tag | Runs in the .NET SDK image of the Technology Stack Document, through `yggdrasil.yml`. |
| Stripe test mode | Manual checks before a release | An `sk_test_` key and a test-mode webhook endpoint; never used by the suite. The gateway's run follows FR-GR-21, with the Stripe CLI forwarding events. |
| Stripe live mode | Apps in production | An `sk_live_` key, set by each app; never used by this repository. |

---

## 6. Build & Delivery

- **Pull requests** into `develop` and `main` must pass the `coverage` check (format, build, test
  categories, then every test with coverage) and the branch policy, which Jenkins runs and reports to Forgejo as commit statuses.
- **Docs site:** its deploy takes the `coverage` check's report as input and serves it at
  `/coverage-report/`.
- **Releases** are the owner's: a CHANGELOG pull request into `develop`, then `release/x.y.z` into
  `main`, then the owner's annotated version tag on the merge commit. The tag runs `publish.nuget`,
  which packs with `ci/pack.sh` and pushes to nuget.org. A release is confirmed when its version is
  listed at `https://api.nuget.org/v3-flatcontainer/arturrios.billing.stripe/index.json` and
  `https://api.nuget.org/v3-flatcontainer/arturrios.billing.stripe.gateway/index.json`. The release
  checklist includes the gateway's by-hand run against Stripe's test mode (FR-GR-21).
- **Catalog:** adding the repository to the yggdrasil catalog, so Jenkins builds it, is the owner's
  step.

---

## 7. Traceability

| Platform capability | Requirements |
| --- | --- |
| Repository, projects and references | IR-01 through IR-04 |
| CI scripts and pipeline | IR-05 through IR-09 |
| House files and documentation site | IR-10 through IR-11 |
| README content | IR-12 through IR-13 |
| The gateway package, its packing and its README | IR-14 through IR-16 |
