# Development Workflow Document — ArturRios.Billing.Stripe

## 1. Purpose

This document defines **how a use case moves from backlog to merged** — the branch, the issue status
transitions, the review gates, the testing gate, and the pull request. It is the standard every
contributor (human or agent) follows so that each use case in the
[Use Case Specification Document](Use%20Case%20Specification%20Document.md) is delivered the same
way. It is the normative form of the operational [Workflow](../initial/Workflow.md); where the two
could differ, the Workflow wins and this document is corrected.

It complements the [Testing Specification Document](Testing%20Specification%20Document.md), which
defines *how* the tests themselves are written; this document defines *when* they happen in the
delivery flow.

> **One use case = one branch = one issue = one pull request.**

The repository lives on Forgejo at `git.techcraftsmen.net/artur-rios/dotnet-billing-stripe`, with a
read-only mirror on GitHub. Issues, milestones and pull requests are on Forgejo. `develop` and `main`
are protected: work reaches them only through pull requests.

### 1.1 Order within the family

Since 2026-12-12 the gateway package comes first: the foundation (M-01) and the gateway milestones
(M-06, M-07) start once `ArturRios.Billing`, `ArturRios.Billing.Gateway` and `ArturRios.Billing.Testing`
have versions it can reference, because Moneta waits on them. The provider milestones (M-02 to M-05)
follow, once `ArturRios.Billing.Paddle` has a version too; the Paddle package is the pattern for the
provider's options, results, logging and tests. Only the billing libraries are worked on here; moving an app onto
them happens in that app's own repository.

## 2. Workflow at a glance

```mermaid
flowchart TD
    A["Use case named by its id<br/>(issue in Todo)"] --> B["Load the specifications"]
    B --> C["Refine design and plan"]
    C --> G1{"Approval"}
    G1 -->|Yes| D["Create branch from develop<br/>feature/uc-##-use-case-name"]
    D --> E["Move issue → In Progress"]
    E --> F["Implement, test first"]
    F --> G2{"Approval"}
    G2 -->|Yes| H["Move issue → Testing"]
    H --> I["Run tests"]
    I --> J{All pass?}
    J -->|No| K["Fix code / tests"]
    K --> I
    J -->|Yes| G3{"Approval"}
    G3 -->|Yes| L["Open pull request into develop"]
    L --> M["Human review"]
    M --> N{Approved?}
    N -->|Changes requested| K
    N -->|Yes| O["Human merge into develop<br/>delete branch"]
    O --> G4{"Approval"}
    G4 -->|Yes| P["Move issue → Done and close it"]
```

Every `Approval` gate is a stop: the implementer shows what the stage completed and waits for a clear
go-ahead. **The only status change made without asking is `Todo → In Progress`.**

## 3. Issue status lifecycle

| Order | Status | Set when |
| --- | --- | --- |
| 1 | **Todo** | The use case has not been started (default). |
| 2 | **In Progress** | The plan was approved, the branch exists and implementation has begun. Set without asking. |
| 3 | **Testing** | Implementation is finished and approved; tests are being completed, run and fixed until green. |
| 4 | **Done** | The pull request has been reviewed and merged, and the close-out approved; the issue is then **closed**. |

An issue only ever moves **forward** during normal flow. If review requests changes, work continues on
the same branch (still linked to the same issue) until tests pass again and the pull request is
re-reviewed.

## 4. Step-by-step

### Step 1 — Load the specifications

Work starts when a use case is named by its identifier, e.g. `UC-03`; a missing or ambiguous identifier
is asked about first. One pass handles exactly one use case. Read, for it: the use case and every
`AF-xx` in the [Use Case Specification Document](Use%20Case%20Specification%20Document.md), its traced
`FR-xx` in the [System Requirements Document](System%20Requirements%20Document.md), this document, the
[Testing Specification Document](Testing%20Specification%20Document.md) and the
[Technology Stack Document](Technology%20Stack%20Document.md). Then locate its issue.

### Step 2 — Refine the design and plan

Turn the specification into a concrete design for this codebase — the types, members and helpers
needed, and how each alternative flow maps to a billing result or a reading — grounded in the patterns
of this repository and of `dotnet-billing-paddle`. Capture it as a step-by-step plan, sequenced test
first. **Present the design and plan, and wait for approval before writing code.**

### Step 3 — Branch from `develop` and move the issue to **In Progress**

```bash
git switch develop
git pull
git switch -c feature/uc-02-start-a-checkout
```

**Branch naming pattern:**

```
feature/uc-##-use-case-name
```

`##` is the zero-padded use case number; `use-case-name` is its name in lower-case kebab-case.

| Use case | Branch |
| --- | --- |
| UC-01: Register the provider | `feature/uc-01-register-the-provider` |
| UC-02: Start a checkout | `feature/uc-02-start-a-checkout` |
| UC-03: Read a checkout's state | `feature/uc-03-read-a-checkouts-state` |
| UC-04: Cancel a checkout | `feature/uc-04-cancel-a-checkout` |
| UC-05: Change a subscription's plan | `feature/uc-05-change-a-subscriptions-plan` |
| UC-06: Change a subscription's quantity | `feature/uc-06-change-a-subscriptions-quantity` |
| UC-07: Cancel a subscription | `feature/uc-07-cancel-a-subscription` |
| UC-08: Read whether a subscription is canceled | `feature/uc-08-read-whether-a-subscription-is-canceled` |
| UC-09: Open the customer portal | `feature/uc-09-open-the-customer-portal` |
| UC-10: Read prices | `feature/uc-10-read-prices` |
| UC-11: Read a webhook | `feature/uc-11-read-a-webhook` |

Then — the one status change made without asking — set the issue to **In Progress**.

### Step 4 — Implement

Implement the approved plan: the main flow and **every** alternative flow. Write the failing test first,
then the code. All commits go on the branch, in lowercase Conventional Commits.

### Step 5 — Pause, then move the issue to **Testing**

When the implementation is code-complete, **stop and ask**, summarizing what was built. After approval,
set the issue to **Testing**.

### Step 6 — Test until green

Following the [Testing Specification Document](Testing%20Specification%20Document.md):

1. Complete the tests for the main flow and each applicable `AF-xx` alternative flow.
2. **Run the tests** (`dotnet test src/ArturRios.Billing.Stripe.sln`).
3. **Fix** any failures — in the implementation or the tests.
4. **Re-run**, and repeat until every test passes.

A use case does not leave the Testing stage until the full suite is green. Report the passing results
and **stop and ask** before opening the pull request.

### Step 7 — Open a pull request

After approval, push the branch and open a pull request into `develop`. The description references the
use case and its issue (e.g. `Closes #<issue-number>`). The user-visible change is added to
`CHANGELOG.md` under `[Unreleased]`. Jenkins runs the `test` and `coverage` checks and the branch
policy and reports them on the pull request.

### Step 8 — Human review and merge

- The pull request is **reviewed by a human**. Requested changes are addressed on the same branch (back
  to Step 6 whenever code changes, so the suite stays green).
- Once approved, a human **merges the pull request** into `develop`.
- The **branch is deleted** after the merge.

> Review and merge are **human actions**. An agent may prepare and push the pull request, but must not
> self-approve, merge it, or delete the branch.

### Step 9 — Close the issue

After the merge, **ask** before finishing; then set the issue to **Done** and **close** it.

### Step 10 — Releases

Releases are the owner's call and follow `CONTRIBUTING.md`: a CHANGELOG pull request into `develop`,
then `release/x.y.z` into `main`, and the owner's annotated version tag on the merge commit, which
publishes both packages to nuget.org. Before the release pull request into `main`, the owner runs the
gateway's by-hand checks against Stripe's test mode (FR-GR-21). A release is confirmed when both
packages' versions are listed on nuget.org.

## 5. Definition of Done

A use case is done only when **all** of the following hold:

- [ ] Implemented on a `feature/uc-##-use-case-name` branch created from `develop`.
- [ ] Main flow and every alternative flow from the specification are implemented.
- [ ] Tests cover it per the Testing Specification.
- [ ] The full test suite passes.
- [ ] `CHANGELOG.md` has the change under `[Unreleased]`.
- [ ] A pull request was reviewed by a human and merged.
- [ ] The branch was deleted.
- [ ] The issue is in **Done** and closed.

## 6. References

- [Workflow](../initial/Workflow.md) — the operational form of this process.
- [Use Case Specification Document](Use%20Case%20Specification%20Document.md) — the use case definitions and their flows.
- [Testing Specification Document](Testing%20Specification%20Document.md) — how the tests are written.
- [System Requirements Document](System%20Requirements%20Document.md) — functional/non-functional requirements.
- [Technology Stack Document](Technology%20Stack%20Document.md) — technologies and versions used.
