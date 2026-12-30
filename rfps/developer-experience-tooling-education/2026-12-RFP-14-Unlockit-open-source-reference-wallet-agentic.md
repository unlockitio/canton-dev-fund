## Development Fund Proposal

| Field | Details |
|---|---|
| **Author** | Unlockit (luis.marado@unlockit.io) |
| **Organization** | Unlockit |
| **RFP** | RFP-14, Wallet and dApp Integration tooling (Developer Experience, Tooling & Education) |
| **Champion** | [David Richards, Digital Asset](https://github.com/canton-foundation/canton-dev-fund/blob/main/sig-directory.md) (david.richards@digitalasset.com) |
| **Total Funding Request** | 3,000,000 CC |
| **Project Duration** | 20 weeks of delivery (Milestones 1-3). From Milestone 3 acceptance: assistant package and internationalization PRs submitted within 2 weeks, then reviewed under the Milestone 4 time limits, and a 12-month adoption window (Milestone 5) |
| **Status** | Draft |
| **PR** | _not yet opened_ |
| **Created** | 2026-12-11 |
| **Approved** | _pending_ |
| **Label** | `wallet-apps` |

---

## Abstract

This proposal responds to [RFP #14, Wallet and dApp Integration tooling](../../2026-2028-strategic-roadmap.md). It funds an Apache-2.0 **Agentic UX package** for the Open Source Reference Wallet: an explain-first assistant that tells a user what they can do in the wallet right now, what an action requires, and what it will do, then prepares that action as a non-binding draft for the wallet's existing review, approval and signing route: review and user approval come before signing or execution.

Unlockit delivers the package in its fork of [`canton-network/wallet`](https://github.com/canton-network/wallet), the repository behind the approved [Open Source Reference Wallet proposal #90](../../proposals/2026-03-DA-proposal-open-source-reference-wallet.md). The assistant is modular and opt-in: with it toggled off, the standard wallet journeys keep working.

Building on the draft [Clear Signing standard (CIP-TBD, PR #299)](https://github.com/canton-foundation/cips/pull/299) and [its discussion](https://github.com/canton-foundation/cips/pull/299#discussion_r4797916330), we propose to internationalize the Reference Wallet UI and browser extension, keeping English as the default and adding support for at least one other language. The wallet will show users readable descriptions of what they sign on applicable transactions, in their own language where available. These descriptions appear whether the assistant is on or off.

The grant also funds an explicit upstream path, two upstream PRs (internationalization with the shared Clear Signing component, then the assistant package on top of it) eligible for payment separately under the Milestone 4 terms, and evidence of independent teams adopting the package.

Unlockit requests 3,000,000 CC, split 40% for delivery and 60% for adoption plus upstream.

---

## RFP Alignment

[RFP #14, Wallet and dApp Integration tooling](../../2026-2028-strategic-roadmap.md) invites proposals that improve "wallet integration tooling, reusable wallet components, signing flows, account/party management, and application-to-wallet interactions". This proposal addresses all five themes. For signing flows and account/party management, it explains and prepares drafts, while the existing wallet keeps control of signing, keys, parties and accounts.

| RFP #14 theme | What this proposal delivers |
|---|---|
| Wallet integration tooling | An opt-in package that any team building on the reference wallet can enable, with documented integration assumptions, configuration and tests |
| Reusable wallet components | A component that reads the wallet information the user may see, a component that prepares drafts for review and a list of allowed actions, each reusable without the chat |
| Signing flows | An explain-before-sign step in front of the wallet's existing review and signing route, built on the dependencies below |
| Account and party management | Explanation and guidance for the party, account and permission context the wallet already exposes |
| Application-to-wallet interaction | dApp SDK requests explained in user terms and prepared for review on the existing SDK boundary |

[RFP #26, Key Management and Signing Controls](../../2026-2028-strategic-roadmap.md), is a secondary reference: its interest in letting signers "verify transaction intent, counterparties, amounts, permissions, and other material parameters before authorization" is the same user need this proposal serves at the UX layer. This proposal is filed under RFP #14 because it delivers wallet and dApp integration tooling.

---

## Specification

### 1. Objective

Deliver an open-source, Agentic UX package that adds an assistant to the Open Source Reference Wallet and delivers a separate, hostable, reusable open-source AI service, with a testable separation between explanation, preparation, approval, signing and execution, and get it into the hands of other teams. The grant also adds internationalization support to the Reference Wallet UI and the browser extension, keeping English as the default and adding support for at least one other language. In the first release a user can:

- see portfolio state and the actions supported in the current context, with observed facts distinguished from guidance
- ask questions about balances, assets, history and what an action requires
- be guided step by step through a supported wallet or dApp journey
- get a prepared action, with its inputs and expected consequences, as a reviewable draft
- approve or reject that draft explicitly through the wallet's existing boundary
- recover from missing information, stale state, a denied approval, an unsupported request or a Wallet Gateway error

### 2. Implementation Mechanics

The assistant is an opt-in module inside the reference wallet. It takes a user's question or a dApp request, explains it in the context of that wallet, and prepares a draft when an action is needed. The package provides the components for this, and the authority boundary keeps every decision with the user and every signature with the wallet.

#### What the user can do

The assistant supports three flows:

- **Discovery.** The agent explains the user's assets, their status and the supported next actions. The user continues in the existing UI or picks a guided journey.
- **Prepare an action.** The agent can prepare any supported action on its approved list (the allowlist). It asks for missing details, checks them, and prepares a draft showing the expected outcome. In Portfolio, for example, a transfer draft shows recipient, asset, amount, account and any fees; accepting an offer or enabling a preapproval shows its own details. After the user explicitly approves, the existing signing route processes the request and the UI reports its status.
- **dApp journey.** A supported dApp sends an interaction through the existing dApp SDK and [CIP-0103](https://github.com/canton-foundation/cips/blob/main/cip-0103/cip-0103.md) dApp API, including transaction requests the baseline wallet already supports. The agent explains it in user terms and may prepare a response for review.

#### How it works

Five components take a request from question to reviewable draft:

- **Context adapter.** Reads the wallet information the user is permitted to see and labels it as current, stale or unavailable.
- **Assistant UI.** Streams answers in a chat, explains assets and available actions, and guides the user through existing screens.
- **Draft builder.** Turns a request into a non-binding, reviewable draft of a supported action, preserving wallet-supplied values such as parties, assets and amounts.
- **Intent validation.** The AI model describes proposed actions in a fixed format, such as a transfer with an amount and a recipient. The wallet checks every proposed action against the allowlist and rejects unknown, malformed or ambiguous proposals.
- **Handoff.** Passes the draft to the wallet's existing review, approval and signing route.

#### How it runs

**Opt-in.** Teams choose whether to include the assistant when they build the wallet, or turn it on and off in a running wallet. The standard wallet works fully without it, or if the AI model is unavailable.

**AI service and inference.** The wallet assistant is the first client of a separate, hostable, reusable open-source AI service. Its embedded LLM SDK calls the service, which connects to at least one working AI provider in Milestone 1. The service holds the provider credentials; wallet users do not supply them. Requests leaving the wallet include only the context needed for the request, never wallet secrets or raw browser storage. Other applications can reuse the service; this proposal does not commit to integrating them.

#### Authority boundary

Each step has a clear owner: the agent explains and prepares, the user explicitly approves every binding action, and the wallet and Wallet Gateway authorize and sign through the existing route. Keys, signing and custody stay with the wallet, outside the package.

### 3. Architectural Alignment

The package adds an assistant to the Open Source Reference Wallet and shows users what they're approving. It builds on the wallet's existing transaction tools and keeps approval and signing in the wallet.

It works at the application layer, on top of the existing dApp SDK, Wallet Gateway and signing route. Canton's authorization and privacy model stays unchanged. The package draws on these tools and standards:

- Users will be able to read what a transaction does before they approve it. The wallet's existing [transaction visualizer](https://github.com/canton-network/wallet/tree/main/core/tx-visualizer) decodes the content that the review screen will show.
- Users will also be able to see what their signature covers, provided the [hashing library](./2026-08-RFP-14-FTP-prepared-transaction-hashing-library.md) approved under this same RFP is available.
- The assistant will explain dApp requests made through [CIP-0103](https://github.com/canton-foundation/cips/blob/main/cip-0103/cip-0103.md) and help users prepare token actions that follow [CIP-0056](https://github.com/canton-foundation/cips/blob/main/cip-0056/cip-0056.md).
- Users will see clearer descriptions of what they are signing through [Clear Signing](https://github.com/canton-foundation/cips/pull/299). This standard is still a draft, so we will demonstrate it on a defined set of transactions and record the revision we use. Language-keyed labels are [under discussion in the CIP](https://github.com/canton-foundation/cips/pull/299#discussion_r4797916330).

We build on the [Open Source Reference Wallet (#90)](../../proposals/2026-03-DA-proposal-open-source-reference-wallet.md), the [Wallet Gateway Reference Implementation (#109)](https://github.com/canton-foundation/canton-dev-fund/pull/109/changes) and [Splice](https://github.com/canton-network/splice). This proposal does not change their scope, funding or ownership.

#### Architectural views

The assistant uses an embedded LLM SDK to call the separately hosted AI service delivered under this grant. The AI service calls the provider-operated model. Neither the service nor the model participates in the Wallet Gateway approval, authorization or signing route.

![System Context Diagram](../../proposals/assets/img/open-source-reference-wallet-agentic-system-context.svg) ([PlantUML source](../../proposals/assets/puml/open-source-reference-wallet-agentic-system-context.puml))

The baseline **Wallet UI** keeps balances, assets, history, supported actions and the review, approval and signing screens. The new **Agentic UX UI** holds the components described above, including the LLM SDK. Both the AI service and the provider-operated model are outside the wallet. The new shared **Clear Signing** container reads descriptors for supported transactions, giving the Wallet UI review data and the Agentic UX UI explanation context.

![Container Diagram](../../proposals/assets/img/open-source-reference-wallet-agentic-container.svg) ([PlantUML source](../../proposals/assets/puml/open-source-reference-wallet-agentic-container.puml))

The [web wallet mockup](../../proposals/assets/mockups/index.html) and the [browser-extension mockup](../../proposals/assets/mockups/browser-extension/index.html) are static; the extension [README](../../proposals/assets/mockups/browser-extension/README.md) maps reused and proposed elements to upstream paths and revision evidence.

### 4. Backward Compatibility

*No backward compatibility impact* on Canton protocol behaviour, ledger models, custody, settlement, governance or signing primitives. The changes are additive, and the assistant is opt-in. The toggle controls the assistant only: with it off, baseline wallet journeys keep working and existing dApp SDK and Wallet Gateway integrations behave exactly as before. Internationalization and Clear Signing are independent of the toggle: the standard Wallet UI review shows Clear Signing descriptions for supported transactions even when the assistant is off. Existing UI strings move into message catalogs, and apart from those descriptions the default English locale keeps the existing UI text and behaviour unchanged. The assistant rejects unsupported requests without taking action. Any unavoidable fork interface change ships with migration and rollback guidance and is validated against fork tests and applicable upstream tests.

---

## Milestones and Deliverables

Milestones 1-3 deliver the wallet package in the fork and the separate AI service and carry 40% of the funding. Milestones 4-5 cover upstream contribution and adoption and carry 60%. Milestone 4 offers the work to `canton-network/wallet` as two separate PRs: one for internationalization and the shared Clear Signing component, and one for the assistant package, which builds on the first. The Committee assesses Milestones 1–3 on what Unlockit delivers in the fork, without requiring upstream approval or adoption. Milestone 4 covers two upstream pull requests, with payment governed by the rules set out in that milestone.

The wallet keeps English as its default and adds support for at least one other language. Adopters can contribute more languages.

| Milestone | When, if on schedule |
|---|---|
| M1: reference wallet UI | Weeks 1-8 |
| M2: browser extension | Weeks 9-16 |
| M3: hardening and release | Weeks 17-20 |
| M4: upstream contribution | Assistant and internationalization PRs submitted in weeks 21-22, then maintainer review |
| M5: adoption | 12 months from Milestone 3 acceptance |

Weeks count from grant acceptance. Milestones 1-3 run in sequence: Milestone 1 starts once the grant is accepted, and Milestones 2 and 3 start once the previous milestone is accepted. Milestones 4 and 5 both start at Milestone 3 acceptance. If the grant is approved later than planned, the dates move by the same amount. The time the Committee takes to accept a milestone also moves the dates that follow. Duration and funding stay the same. If Unlockit delivers Milestone 1 or 2 late, payment is paused until delivery and acceptance.

### Milestone 1: reference wallet UI

- **Committed Date:** end of week 8. Starting point: the reference wallet UI as it stands when the grant begins.
- **Focus:** the opt-in assistant, the separate AI service and multi-language support in the reference wallet UI.
- **Deliverables / Value Metrics:**
  - Design discussion opened with the `canton-network/wallet` maintainers before implementation
  - Assistant that explains assets and actions and prepares supported actions as drafts for review
  - Separate hostable, reusable open-source AI service, with public source and hosting and client setup instructions. Demonstrate the wallet assistant as its first client, working end to end through the service with at least one AI provider. The service holds provider credentials; wallet users do not supply them.
  - Review screen showing decoded transaction content and, where the RFP #14 hashing library is available, what the signature covers
  - Draft [Clear Signing (CIP-TBD, PR #299)](https://github.com/canton-foundation/cips/pull/299) demonstrated on applicable transactions, with labels in the user's language where available and publication of the revision used and the cases covered and not covered
  - Wallet UI with English kept as the default and at least one additional language added, the new assistant available in the same languages, and a guide for adding more
  - Tests and public documentation

### Milestone 2: Agentic UX for the browser extension

- **Committed Date:** end of week 16. This assumes the browser extension is ready to build on when Milestone 2 starts. If it is delayed, Unlockit and the Committee will discuss how to adjust the dates.
- **Focus:** the same assistant and languages in the browser extension.
- **Deliverables / Value Metrics:**
  - Assistant running in the extension, with the AI service and provider-operated model running outside it
  - Drafts handed to the extension's existing review, approval and signing flows
  - Demonstrate Clear Signing on applicable transactions supported by the browser extension and list the transaction types covered.
  - Extension UI with English kept as the default and the same additional languages added
  - Tests showing the model cannot reach keys or raw storage, or approve, sign, submit or execute
  - Setup, configuration and supported-browser documentation

### Milestone 3: Security hardening, documentation and release

- **Committed Date:** end of week 20.
- **Closure condition:** Milestones 1-3 are accepted and paid before closure.
- **Focus:** a reviewed, reproducible Apache-2.0 release.
- **Deliverables / Value Metrics:**
  - Threat model and data-minimization policy
  - In-depth internal security and privacy review before release. If the Committee requests an independent security review, Unlockit will arrange it once the scope and cost are separately agreed based on the reviewer’s quote.
  - Fluent-speaker check of the review, approval and Clear Signing text in each additional language before release
  - End-to-end tests, including model failure and fallback to the standard wallet
  - Tagged release with setup, configuration, compatibility and maintenance documentation

### Milestone 4: Upstream contribution

- **Focus:** offer the work to `canton-network/wallet` as two separate PRs. The internationalization PR comes first and stands alone. The assistant package PR builds on it: both can be reviewed in parallel, and the assistant package PR merges after the internationalization PR. The goal is for merged contributions to be maintained as part of ongoing Reference Wallet maintenance, without assuming any commitment from upstream maintainers.
- **Committed Date:** submit both PRs ready for review in weeks 21-22, within two weeks of Milestone 3 acceptance. Review and merge then follow the time limits below, independently of the adoption window.
- **Deliverables / Value Metrics:**
  - **Internationalization PR (100,000 CC):** a separate upstream PR to `canton-network/wallet` that meets this checklist:
    - moves existing wallet UI and browser-extension strings into message catalogs with locale selection and adds at least one additional language alongside the default English
    - adds the shared Clear Signing component and uses it in the standard Wallet UI review of supported transactions, whether the assistant is on, off or absent
    - makes the selected language available to Clear Signing so labels can follow the user's language, a topic [under discussion](https://github.com/canton-foundation/cips/pull/299#discussion_r4797916330) in the draft [Clear Signing standard (CIP-TBD, PR #299)](https://github.com/canton-foundation/cips/pull/299). This does not depend on the draft being approved
    - keeps the default English text and behaviour unchanged apart from the Clear Signing descriptions, with existing tests passing
    - lets teams add another language without code changes and includes a short guide
    - builds and passes the repository's CI on its own, without the assistant package PR
    - follows the repository's published contribution guidelines
  - **Assistant package PR (500,000 CC):** a complete upstream PR to `canton-network/wallet` that meets this checklist:
    - contains the modular, opt-in package with its own message catalogs, documentation and tests
    - builds on the internationalization PR, uses its shared Clear Signing component, and passes the repository's CI against that base
    - keeps existing wallet journey tests passing with the assistant turned off
    - includes tests showing that the assistant cannot approve, sign, submit or execute
    - follows the repository's published contribution guidelines
  - the Apache-2.0 package stays public whatever the maintainers decide

**How each PR is decided.** Each PR has its own review, decision and payment under the rules below, and the merge order above applies.
- **Review:** maintainers have two months from the review-ready submission, and one month from each resubmission, to merge the PR or refuse it in writing, naming the unmet checklist item or serious issue.
- **Corrections:** after a written refusal, Unlockit either resubmits within 30 days with reproducible evidence of the fix, at most twice per PR and once for a serious issue, or disputes the refusal before the Committee within two weeks.
- **Committee:** Unlockit may ask the Tech & Ops Committee once per PR, within two weeks of an unanswered review deadline or a disputed written refusal. The Committee decides within two months; its decision is final and no corrections follow it. If it finds the checklist met and no serious issue, the PR is paid without a merge. If it does not decide, the PR is paid, unless a checklist item was not resubmitted with evidence of the fix after the latest refusal naming it, or a serious issue has not been confirmed as fixed by the maintainers or the Committee; in that case the refusal stands.
- **Missed deadlines:** if Unlockit misses a deadline to submit, resubmit or ask the Committee, that PR is not paid.
- **Serious issues**, shown with reproducible evidence: the assistant can approve, sign, submit or execute without the user's explicit approval; keys, secrets or raw browser storage leave the wallet or reach the model; or a vulnerability rated CVSS 7.0 or above.

A PR is paid on merge or under the Committee rule above. A refusal that stands means that PR is not paid; the other PR is still decided on its own checklist under these rules, and the other milestones are unaffected.

### Milestone 5: Adoption

- **Committed Date:** 12 months from Milestone 3 acceptance, the hard deadline.
- **Focus:** independent teams using the package.
- **Deliverables / Value Metrics:**
  - Five independent wallets or dApps using the package on a real, non-demo path, each confirmed by the adopting team.
  - Evidence per adopter: a public dependency on the default branch, or written confirmation of production or staging use with a Committee contact
  - Tutorial, integration guide and final report, delivered regardless of adoption

- **Who counts:** teams with no common ownership or control with Unlockit and no payment from us for the integration, verified by the Foundation. Demos and proofs of concept do not count, and an integration we write counts only once the adopting team merges it.
- **Timing:** teams may start early, but integrations are verified and paid only after Milestone 3 acceptance, against the accepted release. The window is always the full 12 months from Milestone 3 acceptance.

---

## Acceptance Criteria

Milestone-specific criteria are listed above. Across milestones, the Tech & Ops Committee evaluates the following:

**Delivery (Milestones 1-3).**

- **Data minimization.** Requests leaving the wallet contain no secrets or raw browser-storage contents. Each request sends only the wallet information it needs, and that information can be inspected.
- **Intent allowlist.** The wallet rejects unknown or malformed proposals and checks each proposed action in the model's fixed format against the list of actions the assistant may prepare before it reaches wallet review.
- **No autonomous signing.** Tests show agent output alone cannot approve, sign, submit or execute, and that every binding operation goes through the existing review, approval, Wallet Gateway and signing route.
- **Fallback.** The standard wallet UX stays functional when the package is disabled or the AI model is unavailable, hits a usage limit, takes too long to respond or returns an invalid response.
- **Supported journeys only.** Flows are demonstrated only for action types present in the documented baseline or explicitly identified as package-specific.
- **M1 AI service.** Another team can host the open-source service using the public instructions. Demonstrate a wallet assistant request and response end to end through the service with at least one provider, without asking the wallet user for provider credentials or bypassing existing wallet approval and signing.
- **Reproducibility.** Apache-2.0 source, setup instructions, test commands, compatibility record and limitations are public; tests pass, including approval, rejection, stale-state, error and unsupported-request cases.
- **Internationalization.** The delivered surfaces use English by default and support at least one additional language, all from message catalogs; missing translations fall back to English, and a further language can be added without code changes.
- **Documentation.** Sufficient for another team to build, run, inspect and extend the package.

**Value (Milestones 4-5).** The headline value metrics are two upstream PRs eligible for payment separately under the Milestone 4 terms, and five independent wallets or dApps integrating the package on a real path, on the evidence terms in Milestone 5.

---

## Funding

**Total Funding Request:** 3,000,000 CC

Unlockit requests 3,000,000 CC, subject to Tech & Ops Committee review before approval. Delivery is 40% of the total and adoption plus upstream is 60%.

### Payment Breakdown by Milestone

| Milestone | Tranche | Payment |
|---|---|---|
| Milestone 1: reference wallet UI | Delivery | 550,000 CC upon committee acceptance |
| Milestone 2: browser extension | Delivery | 400,000 CC upon committee acceptance |
| Milestone 3: hardening and release | Delivery | 250,000 CC upon committee acceptance |
| Milestone 4: upstream contribution | Upstream | up to 600,000 CC: 500,000 CC for the assistant package PR and 100,000 CC for the internationalization PR, paid separately under the Milestone 4 terms |
| Milestone 5: adoption | Adoption | 240,000 CC per verified independent adopter, up to five adopters (maximum 1,200,000 CC) |
| **Total** | | **3,000,000 CC** |

Milestones 1-3 together are capped at 40% of the total. Each milestone has a fixed amount, paid only once it is delivered and accepted. Work starts from the Reference Wallet as it stands when the grant begins. Milestones 1 and 2 do not depend on every upstream feature being finished. Where one is incomplete, Unlockit builds on what is available and documents any resulting limitation. A limitation caused by the incomplete upstream feature does not by itself block acceptance; all other milestone deliverables still apply. Milestones 4 and 5 together are 60%, contingent on payment eligibility under the Milestone 4 terms and on adoption evidence: if neither materializes, that 60% is not paid at all. Adoption payments are capped at the Milestone 5 share.

### Funding Locking

Unlockit will set aside at least 25% of each payment it receives for Milestones 1-3 and maintain that reserve until the end of the grant, including the Milestone 5 adoption window. No specific custody or locking arrangement is required. Unlockit may lock the funds or use a yield-bearing arrangement, provided the required reserve is maintained throughout that period. The 40% delivery cap remains unchanged.

### Volatility Stipulation

The grant amounts are fixed in Canton Coin throughout the grant, including the 12-month adoption window. Unlockit bears the risk of price changes and will not seek a price adjustment. The amounts may change only through a written amendment agreed in response to a material change in scope requested by the Committee.

---

## Co-Marketing

Subject to Foundation agreement, Unlockit will support: a coordinated announcement; an architecture article on the preparation, approval and signing responsibilities; a recorded walkthrough of discovery, preparation, review, approval, rejection and recovery; a clone-and-run tutorial; a joint post for each verified adopter; and publication of test evidence, compatibility records and limitations. Commercial product marketing and customer-specific integrations stay outside grant scope.

---

## Motivation

The reference wallet already gives the ecosystem an open-source wallet UI, dApp SDK integration, a Wallet Gateway and an approval and signing boundary. This package targets the step before approval: a shared, integrated explain-before-approval experience inside the reference wallet itself, where a user learns which action is available, what it needs and what it will do before they are asked to sign. Blind approval is the failure mode, and it is exactly what the roadmap's interest in human-readable verification points at.

Without a shared reference pattern, each team that adds an assistant to a wallet has to re-derive the same authority and data boundaries: what context an assistant may read, what it may draft, and where human approval must stay. Getting that wrong means routing around the Wallet Gateway and signing path. A reusable, opt-in package in the reference wallet gives the ecosystem one worked example of those boundaries, useful before approval and powerless without it. The direct beneficiaries are teams building on the reference wallet and the dApps that connect to it.

---

## Rationale

**Why a package in a fork with an upstream path.** The canonical repository, its dApp SDK, Wallet Gateway, approval routes and tests are the right baseline, and a fork gives a clear delivery and release boundary that does not block on maintainer scheduling. Keeping the work modular, with the assistant opt-in, is what makes the two Milestone 4 PRs reviewable at all, and the 60% tranche is contingent on payment eligibility under the Milestone 4 terms and on adoption evidence, so the incentive points upstream rather than away from it.

**Why preparation rather than autonomy.** Canton actions are authorization-sensitive. A reviewable draft gives the user help with complexity while keeping explicit human responsibility for binding execution.

**Why no new primitives.** Custody, ledger, settlement, token, governance and signing primitives have their own owners and security implications, are not needed to demonstrate this UX, and would blur the public-good boundary.

**How this differs from adjacent proposals.** This is a human-in-the-loop, explain-first, non-binding assistant inside the Open Source Reference Wallet. It adds no standalone agent runtime, MCP server or new protocol surface for the ecosystem to depend on: the orchestration it ships runs inside the wallet's own UI and is bounded by the existing signing route. Compared with two adjacent proposals:

- **BlockBot ([#1056](https://github.com/canton-foundation/canton-dev-fund/pull/1056), open)** proposes a WhatsApp conversational interface and integration layer that routes user-authorized transactions through compatible wallets, and also proposes reusable developer SDK and API components. The overlap is real: both aim at conversational access to wallet actions, and both offer reusable components. The difference is where the work lands. Ours is an opt-in package inside the reference wallet's own UI and extension, with no messaging channel and no new transport.
- **Canton ClearSign ([#82](https://github.com/canton-foundation/canton-dev-fund/pull/82), closed)** proposed explainable signing with local hash verification in a separate wallet; ours uses the RFP #14 hashing library, where available, inside the reference wallet.

**Why adoption evidence rather than demos.** Independent teams using the package is stronger evidence of ecosystem value than a model demo, which is why the majority of the funding sits behind payment eligibility under the Milestone 4 terms and verified integrations.

---

## Maintenance

Unlockit maintains the package through the grant period, documenting ownership, issue handling, security disclosure, releases and tracking of relevant upstream changes.

For each Milestone 4 pull request that merges upstream, Unlockit offers to help maintain the merged contributions for the rest of the grant and for one year after it ends. Unlockit is also open to discussing a broader or longer-term role in maintaining the Reference Wallet with its maintainers. This offer does not extend the grant or adoption window, change funding, or add an acceptance or payment condition to Milestone 5. Maintenance does not imply operating hosted agent services or customer-specific integrations.

If Unlockit plans to stop maintaining the fork, it will notify adopters in advance and offer to hand over the repository to the Foundation or an agreed successor. The code will remain public under Apache 2.0.

---

## Risks

- **Autonomy confusion.** Users may mistake guidance for authorization. The UI labels drafts, requires explicit approval, and is tested against the authority boundary.
- **Prompt or context injection.** Hidden instructions in wallet or dApp content can mislead the AI model. The assistant sends only necessary information, treats it as data, and tests cover hidden instructions and malformed input. The assistant explains why unsupported requests are rejected and takes no action.
- **Privacy.** Wallet and party context is sensitive. The package follows the wallet's existing visibility and consent boundaries, minimizes and makes inspectable the context sent to an external model, and documents that external processing.
- **Stale state.** A draft may no longer match current wallet state. The review route revalidates or rejects stale drafts before approval.
- **Hashing library availability.** If the RFP #14 prepared-transaction hashing library is not published or merged in time, the hash-coverage part of the explanation is not shipped and no claim about it is made; the transaction explanation falls back to `core-tx-visualizer` alone, and the dependency status is recorded in the milestone evidence.
- **Interface drift.** Wallet Gateway, dApp SDK or upstream interface changes may break the integration. Compatibility claims require versioned tests and a recorded baseline.
- **Upstream timing.** Maintainer review, upstream merge and the extension surface are outside our control. Incomplete upstream features do not move the Milestone 1 or 2 dates; Unlockit builds on what is available and documents any resulting limitation. The plan assumes the browser extension is ready to build on when Milestone 2 starts; if it is delayed, Unlockit and the Committee will discuss how to adjust the dates. The adoption window opens only at Milestone 3 acceptance. Milestone 4 uses a concrete review checklist and allows Committee assessment under its terms when maintainers are silent or give reasons unrelated to the checklist.
- **Adoption.** Independent adoption is outside our control. Adoption terms and acceptable evidence must be agreed with the Foundation before approval.

---

## Open Decisions

Open before submission: named adoption partners, responsible fork maintainers, the fork repository location, model and provider policy including any fallback that follows fixed rules, and post-grant maintenance expectations. Material scope, milestone, funding, licensing, model, privacy or integration changes follow the applicable Development Fund governance process. Technical decisions and interface evidence will be recorded publicly. Unlockit controls delivery in its fork.
