## Development Fund Proposal

| Field | Details |
|---|---|
| **Author** | Unlockit (luis.marado@unlockit.io) |
| **Organization** | Unlockit |
| **RFP** | RFP-14, Wallet and dApp Integration tooling (Developer Experience, Tooling & Education) |
| **Champion** | [David Richards, Digital Asset](https://github.com/canton-foundation/canton-dev-fund/blob/main/sig-directory.md) (david.richards@digitalasset.com) |
| **Total Funding Request** | `<TOTAL TBD CC>` |
| **Project Duration** | 16 weeks of delivery (Milestones 1-3) plus a `<ADOPTION WINDOW TBD>` adoption window from Milestone 3 acceptance (Milestones 4-5) |
| **Status** | Draft |
| **PR** | _not yet opened_ |
| **Created** | 2026-12-11 |
| **Approved** | _pending_ |
| **Label** | `wallet-apps` |

---

## Abstract

This proposal responds to [RFP #14, Wallet and dApp Integration tooling](../../2026-2028-strategic-roadmap.md). It funds an Apache-2.0 **Agentic UX package** for the Open Source Reference Wallet: an explain-first assistant that tells a user what they can do in the wallet right now, what an action requires, and what it will do, then prepares that action as a non-binding draft for the wallet's existing review, approval and signing route.

Unlockit delivers the package in its fork of [`canton-network/wallet`](https://github.com/canton-network/wallet), the repository behind the approved [Open Source Reference Wallet proposal #90](../../proposals/2026-03-DA-proposal-open-source-reference-wallet.md). The package is modular and opt-in: with the assistant toggled off, the standard wallet journeys work as before. Independently of that toggle, the grant also adds internationalization support to the Reference Wallet UI and the browser extension, shipping English plus one additional language. It also funds an explicit upstream path, a complete PR reviewed and endorsed by a core maintainer, and evidence of independent teams adopting the package.

Funding is split 40% delivery and 60% adoption plus upstream. Amounts, adoption partners and the adoption window are open and marked as placeholders; they must be set with the Tech & Ops Committee before approval.

---

## RFP Alignment

[RFP #14, Wallet and dApp Integration tooling](../../2026-2028-strategic-roadmap.md) invites proposals that improve "wallet integration tooling, reusable wallet components, signing flows, account/party management, and application-to-wallet interactions". This proposal addresses all five themes, with signing flows and account/party management covered only at the explanation layer: it explains them and prepares drafts, and adds no signing, key, party or account primitive.

| RFP #14 theme | What this proposal delivers |
|---|---|
| Wallet integration tooling | An opt-in package that any team building on the reference wallet can enable, with documented integration assumptions, configuration and tests |
| Reusable wallet components | A context adapter, a reviewable draft-action component and an intent allowlist, reusable independently of the chat surface |
| Signing flows | An explain-before-sign step in front of the wallet's existing review and signing route, built on the dependencies below. No new signing path and no new key handling |
| Account and party management | Explanation and guidance for the party, account and permission context the wallet already exposes. No new party, account or key primitive |
| Application-to-wallet interaction | dApp SDK requests explained in user terms and prepared for review on the existing SDK boundary |

[RFP #26, Key Management and Signing Controls](../../2026-2028-strategic-roadmap.md), is a secondary reference: its interest in letting signers "verify transaction intent, counterparties, amounts, permissions, and other material parameters before authorization" is the same user need this proposal serves at the UX layer. This proposal is filed under RFP #14 because it delivers wallet and dApp integration tooling, not key custody or signing controls.

---

## Specification

### 1. Objective

Deliver an open-source, provider-agnostic Agentic UX package for the Open Source Reference Wallet, with a testable separation between explanation, preparation, approval, signing and execution, and get it into the hands of other teams. The grant also adds internationalization support to the Reference Wallet UI and the browser extension, shipping English plus one additional language. In the first release a user can:

- see portfolio state and the actions supported in the current context, with observed facts distinguished from guidance
- ask questions about balances, assets, history and what an action requires
- be guided step by step through a supported wallet or dApp journey
- get a prepared action, with its inputs and expected consequences, as a reviewable draft
- approve or reject that draft explicitly through the wallet's existing boundary
- recover from missing information, stale state, a denied approval, an unsupported request or a Wallet Gateway error

### 2. Implementation Mechanics

The assistant is an opt-in module inside the reference wallet. It takes a user's question or a dApp request, explains it in the context of that wallet, and prepares a draft when an action is needed. The package provides the components for this, and the authority boundary keeps every decision with the user and every signature with the wallet.

#### The package

Five components take a request from question to reviewable draft:

- **Context adapter.** Reads the wallet context the user is permitted to see and labels it as current, stale or unavailable.
- **Assistant UI.** Streams answers in a chat, explains assets and available actions, and guides the user through existing screens.
- **Draft builder.** Turns a request into a non-binding, reviewable draft of a supported action, preserving the identifiers, amounts, parties, assets and recipients supplied by the wallet.
- **Intent validation.** The wallet checks every structured intent from the model against an allowlist and rejects unknown, malformed or ambiguous ones.
- **Handoff.** Passes the draft to the wallet's existing review, approval and signing route.

**Packaging.** An opt-in module in the fork, enabled by a build-time option or runtime toggle; the standard wallet UX stays fully functional when the module is off or inference is unavailable.

**Inference.** Runs outside the wallet through a provider-agnostic integration that receives only minimized, purpose-specific context, with secrets and raw browser storage excluded.

The package supports three flows:

- **Discovery.** The agent explains the user's assets, their status and the supported next actions. The user continues in the existing UI or picks a guided journey.
- **Prepare an action.** The agent collects and validates missing inputs, then prepares a draft showing recipient, asset, amount, party, account, applicable fees and expected outcome. After the user explicitly approves, the existing signing route processes the request and the UI reports its status.
- **dApp journey.** A supported dApp sends an interaction through the existing dApp SDK and [CIP-0103](https://github.com/canton-foundation/cips/blob/main/cip-0103/cip-0103.md) dApp API, including transaction requests the baseline wallet already supports. The agent explains it in user terms and may prepare a response for review.

#### Authority boundary

Each step has a clear owner: the agent explains and prepares, the user explicitly approves every binding action, and the wallet and Wallet Gateway authorize and sign through the existing route. Keys, signing, custody and recurring or scheduled payments stay outside the package.

### 3. Architectural Alignment

The package is application-layer tooling built on the reference wallet's existing dApp SDK, Wallet Gateway and signing route. Canton's authorization and privacy model stays unchanged.

It builds on:

- **`@canton-network/core-tx-visualizer`** (`core/tx-visualizer`): shows the decoded transaction content.
- **[RFP #14 prepared-transaction hashing library](./2026-08-RFP-14-FTP-prepared-transaction-hashing-library.md)**: where the library is available, lets the explanation state what the signed hash covers.
- **[CIP-0103](https://github.com/canton-foundation/cips/blob/main/cip-0103/cip-0103.md)** for dApp requests and **[CIP-0056](https://github.com/canton-foundation/cips/blob/main/cip-0056/cip-0056.md)** for token actions.
- **Draft [Clear Signing (CIP-TBD, PR #299)](https://github.com/canton-foundation/cips/pull/299)**: human-readable descriptions, which we will demonstrate on a defined subset of transactions, recording the draft revision used. Language-keyed labels are [our suggestion in that discussion](https://github.com/canton-foundation/cips/pull/299#discussion_r4797916330), not yet part of the draft.

The foundations are the [Open Source Reference Wallet (#90)](../../proposals/2026-03-DA-proposal-open-source-reference-wallet.md), the [Wallet Gateway Reference Implementation (#109)](https://github.com/canton-foundation/canton-dev-fund/pull/109/changes) and [Splice](https://github.com/canton-network/splice). This proposal does not change their scope, funding or ownership.

#### Architectural views

PlantUML sources are under [`proposals/assets/puml/`](../../proposals/assets/puml/). The system context shows the baseline Wallet UI and the new Agentic UX UI inside the fork, with the dApp SDK, Wallet Gateway, LLM SDK and external model service, supported dApps, Canton services and the end user outside it. The depicted direct LLM SDK path may be replaced by a single aggregating API as a deployment variant. That API is optional and not a grant deliverable: it is not built or funded under this proposal, and it is not a wallet.

![System Context Diagram](../../proposals/assets/img/open-source-reference-wallet-agentic-system-context.svg) ([PlantUML source](../../proposals/assets/puml/open-source-reference-wallet-agentic-system-context.puml))

The container view has exactly two containers inside the fork: the baseline **Wallet UI**, keeping balances, assets, history, supported actions and the review, approval and signing screens; and the new **Agentic UX UI**, holding the orchestration layer described above, with no model inference or weights. Everything else sits outside that boundary.

![Container Diagram](../../proposals/assets/img/open-source-reference-wallet-agentic-container.svg) ([PlantUML source](../../proposals/assets/puml/open-source-reference-wallet-agentic-container.puml))

The [browser-extension mockup](../../proposals/assets/mockups/browser-extension/index.html) is a static companion to these views; its [README](../../proposals/assets/mockups/browser-extension/README.md) maps reused and proposed elements to upstream paths and revision evidence.

### 4. Backward Compatibility

*No backward compatibility impact* on Canton protocol behaviour, ledger models, custody, settlement, governance or signing primitives. The package is additive and opt-in. The toggle controls the assistant only: with it off, baseline wallet journeys and existing dApp SDK and Wallet Gateway integrations behave exactly as before. Localization is independent of the toggle: existing UI strings move into message catalogs, and the default English locale keeps the existing UI text and behaviour unchanged. The agent fails closed on unsupported requests. Any unavoidable fork interface change ships with migration and rollback guidance and is validated against fork tests and applicable upstream tests.

---

## Milestones and Deliverables

Milestones 1-3 deliver the package in the fork and carry 40% of the funding. Milestones 4-5 cover upstream contribution and adoption and carry 60%. Fork acceptance never depends on an upstream merge, maintainer acceptance or validator-stack uptake. English and one additional language ship with the grant; adopters contribute further languages.

### Milestone 1: reference wallet UI

- **Committed Date:** six weeks after the later of grant acceptance and the required reference wallet UI surfaces becoming integration-ready.
- **Focus:** the opt-in package on the Splice Portfolio / reference wallet UI, covering its supported portfolio journeys, and internationalization support for that UI.
- **Delay:** the six weeks start only once the upstream surface is ready, so an upstream delay moves the start, and the milestone and its funding are kept. Unlockit reports the readiness date to the Committee, with evidence. If Unlockit misses the Committed Date, payment is paused until the milestone is delivered and accepted.
- **Deliverables / Value Metrics:**
  - an issue or discussion opened with the `canton-network/wallet` maintainers describing the proposed package, its boundary and its intended upstream shape, before implementation starts
  - Apache-2.0 package with the context adapter, guided flows and allowlisted intents, behind a build-time option or runtime toggle
  - reviewable non-binding preparation for supported wallet actions
  - the explain step integrated with `@canton-network/core-tx-visualizer` (`core/tx-visualizer`) so the review screen shows the decoded content of what the user is approving, and, where the RFP #14 prepared-transaction hashing library is available, with that library so the explanation also states what the signed hash covers
  - support for the draft [Clear Signing (CIP-TBD, PR #299)](https://github.com/canton-foundation/cips/pull/299) in the applicable cases available in the Reference Wallet, with a demonstration of those cases, evidence recording the draft revision used, and a published list of cases covered, cases not covered and known limitations
  - internationalization support for the Portfolio UI and the assistant: user-visible strings in separate message catalogs for each, locale selection, and locale-aware date and number formatting that preserves exact values. English is the default and fallback catalog; one additional language covers the same catalogs and demonstrates that a language can be added without code changes. A short guide explains how to add a language
  - Clear Signing labels shown in the user's locale where the descriptor provides them, falling back to the descriptor's default
  - explanation, approval, rejection, cancellation, stale-state, unsupported-request and Wallet Gateway error paths
  - repository evidence inventory mapping the package to the integration-ready wallet surfaces, with the baseline revision and the dependency versions recorded
  - integration or sandbox evidence using the wallet project's available test setup, and public documentation

### Milestone 2: Agentic UX for the browser extension

- **Committed Date:** six weeks after the later of Milestone 1 acceptance and a documented, testable upstream browser-extension surface being available.
- **Focus:** the same package and internationalization support on the browser-extension surface, connected to the wallet UI and existing flows. The assistant adds chat and orchestration only, no inference or weights in the extension.
- **Delay:** the six weeks start only once the upstream surface is ready, so an upstream delay moves the start, and the milestone and its funding are kept. Unlockit reports the readiness date to the Committee, with evidence. If Unlockit misses the Committed Date, payment is paused until the milestone is delivered and accepted.
- **Deliverables / Value Metrics:**
  - the same orchestration layer running in the extension surface
  - external inference through an LLM SDK or, as an optional deployment variant that is not a grant deliverable, an aggregating API, with no weights or inference runtime bundled
  - non-binding drafts handed to existing review, approval and signing flows
  - support for the draft [Clear Signing (CIP-TBD, PR #299)](https://github.com/canton-foundation/cips/pull/299) in the applicable transaction flows the extension supports, with a demonstration of those flows and documented gaps relative to Milestone 1
  - the Milestone 1 internationalization support on the extension, reusing the same approach and shipping the same two languages
  - extension tests showing the model path cannot reach raw storage or keys and cannot approve, sign, submit or execute
  - documentation of integration assumptions, packaging, configuration and supported browsers

### Milestone 3: Security hardening, documentation and release

- **Committed Date:** within four weeks of Milestone 2 acceptance.
- **Closure condition:** Milestones 1-3 are accepted and paid before closure.
- **Focus:** a reproducible Apache-2.0 release of the package from the fork.
- **Deliverables / Value Metrics:**
  - threat model covering prompt and context injection, data exposure, malformed intents, stale state, provider failure and attempted boundary bypass
  - documented redaction and context-minimization policy, inspectable request-context tooling, provider configuration and response validation
  - a security and privacy review gate: the threat model and the redaction and context-minimization policy are reviewed by `<SECURITY REVIEWER TBD>`, and the findings and their resolution are published before release
  - a translation check covering the surfaces delivered under Milestones 1 and 2: a fluent speaker checks the review, approval and Clear Signing text in the additional language before release, and the language guide sets the same check for languages contributed by adopters, which may start from machine-assisted translation
  - failure handling for disabled, unavailable, rate-limited, malformed or rejected responses, with standard-wallet fallback and rollback guidance
  - unit, component, integration and end-to-end tests for the context, intent, approval, signing and submission boundaries
  - release notes, setup and test instructions, limitations, upstream compatibility record, and maintenance and ownership documentation
  - configuration documentation for free-tier, bring-your-own-key and managed-service options, without promising a commercial model

### Milestone 4: Upstream contribution

- **Committed Date:** within eight weeks of Milestone 3 acceptance, and within the adoption window. An endorsement received after eight weeks but within the adoption window is still paid.
- **Focus:** offer the package to the canonical repository.
- **Deliverables / Value Metrics:**
  - a complete upstream PR to `canton-network/wallet` containing the modular package, its documentation and its tests, passing the relevant repository CI
  - a `canton-network/wallet` core maintainer has reviewed the PR and endorsed it in a review or comment on the PR. Merge is not required for payment, following the precedent in [2026-08-RFP-14-FTP-prepared-transaction-hashing-library.md](./2026-08-RFP-14-FTP-prepared-transaction-hashing-library.md), whose Milestone 1 "requires a review-ready PR that passes repository CI and is reviewed and endorsed by a `canton-network/wallet` core maintainer. Merge is not required."
  - the Apache-2.0 package stays public whatever the maintainers decide. If no core maintainer endorses the PR, this milestone is not paid
  - the assistant package PR carries its own message catalogs and everything it needs to build and pass CI on its own; a separate upstream PR offers the internationalization of the existing wallet UI and extension strings. The endorsement required for payment remains that of the assistant package PR

### Milestone 5: Adoption

- **Committed Date:** the adoption window opens at Milestone 3 acceptance and lasts `<ADOPTION WINDOW TBD>`; its end is the hard deadline.
- **Deduction:** days by which Unlockit delivers Milestones 1-3 after their Committed Dates are deducted from the window, each day counted once. A milestone counts as delivered on the date of the submission that the Committee accepts. Days the Committee spends reviewing submissions are not deducted.
- **Floor:** deductions never shorten the window to less than eight weeks from Milestone 3 acceptance, the length of Milestone 4's own window; `<ADOPTION WINDOW TBD>` is set at eight weeks or more.
- **Focus:** independent teams using the package.
- **Deliverables / Value Metrics:**
  - `<N ADOPTERS TBD>` independent wallets or dApps integrating the package on a real, non-demo path, each confirmed by the adopting team. Candidate partners are `<ADOPTION PARTNER TBD>` and `<ADOPTION PARTNER TBD>`; none is named or committed at submission time.
  - independent means no common ownership or control with Unlockit and no payment from us for the integration; the Foundation verifies this. Demos and proofs of concept do not qualify. An integration we write ourselves counts only after the adopting team merges it.
  - evidence per adopter: a public dependency on the default branch, or written confirmation of production or staging use with a Committee contact
  - delivered regardless of adoption: a clone-and-run tutorial, integration guidance for wallet and dApp teams, and a final report

---

## Acceptance Criteria

Milestone-specific criteria are listed above. Across milestones, the Tech & Ops Committee evaluates the following:

**Delivery (Milestones 1-3).**

- **Data minimization.** Requests leaving the wallet contain no secrets or raw browser-storage contents; context sent is minimized, purpose-specific and inspectable.
- **Intent allowlist.** Unknown or malformed structured intents are rejected; supported intents are validated against the allowlist before entering wallet review.
- **No autonomous signing.** Tests show agent output alone cannot approve, sign, submit or execute, and that every binding operation goes through the existing review, approval, Wallet Gateway and signing route.
- **Fallback.** The standard wallet UX stays functional when the package is disabled or inference is unavailable, rate-limited, timed out or invalid.
- **Supported journeys only.** Flows are demonstrated only for action types present in the documented baseline or explicitly identified as package-specific.
- **Reproducibility.** Apache-2.0 source, setup instructions, test commands, compatibility record and limitations are public; tests pass, including approval, rejection, stale-state, error and unsupported-request cases.
- **Internationalization.** The delivered surfaces run in English and one additional language from message catalogs, missing translations fall back to English, and a further language can be added without code changes.
- **Documentation.** Sufficient for another team to build, run, inspect and extend the package.

**Value (Milestones 4-5).** The headline value metrics are an upstream assistant package PR reviewed and endorsed by a `canton-network/wallet` core maintainer, and `<N ADOPTERS TBD>` independent wallets or dApps integrating the package on a real path, on the evidence terms in Milestone 5.

---

## Funding

**Total Funding Request:** `<TOTAL TBD CC>`

The split is fixed; the amounts are not. Delivery is 40% of the total and adoption plus upstream is 60%. Amounts must be calculated against these milestones with the Tech & Ops Committee before approval, and must identify engineering, security and privacy review, documentation and adoption support separately.

### Payment Breakdown by Milestone

| Milestone | Tranche | Payment |
|---|---|---|
| Milestone 1: reference wallet UI | Delivery | `<M1 TBD CC>` upon committee acceptance; paused until delivery and acceptance if Unlockit misses the Committed Date |
| Milestone 2: browser extension | Delivery | `<M2 TBD CC>` upon committee acceptance; paused until delivery and acceptance if Unlockit misses the Committed Date |
| Milestone 3: hardening and release | Delivery | `<M3 TBD CC>` upon committee acceptance |
| Milestone 4: upstream contribution | Upstream | `<M4 TBD CC>` when a core maintainer has reviewed and endorsed the assistant package PR |
| Milestone 5: adoption | Adoption | `<PER-ADOPTER TBD CC>` per verified independent adopter, up to `<N ADOPTERS TBD>` |
| **Total** | | **`<TOTAL TBD CC>`** |

Milestones 1-3 together are capped at 40% of the total. Each milestone has a fixed amount, paid only once it is delivered and accepted. An upstream delay moves the start of Milestone 1 or 2 and keeps the funding; if Unlockit misses the Committed Date of either, its payment is paused until delivery and acceptance. Milestones 4 and 5 together are 60%, contingent on an endorsed upstream PR and on adoption evidence: if neither materializes, that 60% is not paid at all. Adoption payments are capped at the Milestone 5 share.

### Funding Locking

Unlockit will retain at least 25% of the funding received for Milestones 1-3 through the full grant period. Unlockit may retain more than this minimum amount. This is a funding-retention commitment, not escrow, third-party custody, or on-ledger locking. For this commitment, the grant period runs from approval/start through Milestone 3 closure; grant closure follows Milestone 3 acceptance. Retention applies only to funding actually received, so a paused milestone carries retention only once paid; retained funds are released on Milestone 3 closure and on no other condition. Because closure requires Milestones 1-3 to be accepted and paid, that release always falls after the last delivery payment. Retention leaves the 40% cap unchanged.

### Volatility Stipulation

The grant is denominated in fixed Canton Coin and Unlockit assumes ordinary price volatility risk, including for the Milestone 4 and Milestone 5 amounts, which are fixed in CC and are not indexed, topped up or recalculated at payment time. The template sets two branches. If the project duration is greater than 6 months: "The grant is denominated in fixed Canton Coin and will require a re-evaluation at the 9-month mark." If it is under 9 months: "Should the project timeline extend beyond 9 months due to Committee-requested scope changes, any remaining milestones must be renegotiated to account for significant USD/CC price volatility." Delivery alone is planned under nine months, but the adoption window will most likely carry the project past six months, so the re-evaluation branch applies, at the 9-month mark, to the milestones still unearned at that point. Material Wallet Gateway, dApp SDK or upstream interface changes that extend the timeline are treated the same way. Any volatility treatment is prospective and committee-approved, and does not create an automatic top-up, alter an earned milestone or convert adoption into an entitlement.

---

## Co-Marketing

Subject to Foundation agreement, Unlockit will support: a coordinated announcement; an architecture article on the preparation, approval and signing responsibilities; a recorded walkthrough of discovery, preparation, review, approval, rejection and recovery; a clone-and-run tutorial; a joint post for each verified adopter; and publication of test evidence, compatibility records and limitations. Commercial product marketing and customer-specific integrations stay outside grant scope.

---

## Motivation

The reference wallet already gives the ecosystem an open-source wallet UI, dApp SDK integration, a Wallet Gateway and an approval and signing boundary. This package targets the step before approval: a shared, integrated explain-before-approval experience inside the reference wallet itself, where a user learns which action is available, what it needs and what it will do before they are asked to sign. Blind approval is the failure mode, and it is exactly what the roadmap's interest in human-readable verification points at.

Without a shared reference pattern, each team that adds an assistant to a wallet has to re-derive the same authority and data boundaries: what context an assistant may read, what it may draft, and where human approval must stay. Getting that wrong means routing around the Wallet Gateway and signing path. A reusable, opt-in package in the reference wallet gives the ecosystem one worked example of those boundaries, useful before approval and powerless without it. The direct beneficiaries are teams building on the reference wallet and the dApps that connect to it. No source in this repository gives the number of wallets or dApps building on the reference wallet, so Milestone 5 measures adoption directly.

---

## Rationale

**Why a package in a fork with an upstream path.** The canonical repository, its dApp SDK, Wallet Gateway, approval routes and tests are the right baseline, and a fork gives a clear delivery and release boundary that does not block on maintainer scheduling. Keeping the work modular and opt-in is what makes the assistant package PR in Milestone 4 reviewable at all, and the 60% tranche is contingent on that endorsed PR and on adoption evidence, so the incentive points upstream rather than away from it.

**Why preparation rather than autonomy.** Canton actions are authorization-sensitive. A reviewable draft gives the user help with complexity while keeping explicit human responsibility for binding execution.

**Why no new primitives.** Custody, ledger, settlement, token, governance and signing primitives have their own owners and security implications, are not needed to demonstrate this UX, and would blur the public-good boundary.

**How this differs from adjacent proposals.** This is a human-in-the-loop, explain-first, non-binding assistant inside the Open Source Reference Wallet. It adds no standalone agent runtime, MCP server or new protocol surface for the ecosystem to depend on: the orchestration it ships runs inside the wallet's own UI and is bounded by the existing signing route. Compared with three adjacent proposals:

- **BlockBot ([#1056](https://github.com/canton-foundation/canton-dev-fund/pull/1056), open)** proposes a WhatsApp conversational interface and integration layer that routes user-authorized transactions through compatible wallets, and also proposes reusable developer SDK and API components. The overlap is real: both aim at conversational access to wallet actions, and both offer reusable components. The difference is where the work lands. Ours is an opt-in package inside the reference wallet's own UI and extension, with no messaging channel and no new transport.
- **Canton ClearSign ([#82](https://github.com/canton-foundation/canton-dev-fund/pull/82))** proposed explainable signing in a separate reference wallet, including local transaction-hash verification. That part overlaps with our FTP-based explain step. It stays complementary rather than duplicative: #82 is closed, it targeted its own wallet, and this proposal consumes an existing library inside the canonical reference wallet instead of building a verifier.
- **Pillar Wallet's agentic wallet with ZK counterparty risk verification ([#92](https://github.com/canton-foundation/canton-dev-fund/pull/92))** proposed rule-bound automated workflows that act within policy. Ours produces non-binding drafts only: every binding action still needs an explicit human decision at the existing boundary.
- Both #82 and #92 were opened before the RFP process and closed on 2026-12-10 for want of a committee champion, which the maintainers stated was not a judgment on their merits.

Generic agent and MCP tooling proposals have also been closed: [#59](https://github.com/canton-foundation/canton-dev-fund/pull/59), [#79](https://github.com/canton-foundation/canton-dev-fund/pull/79) and [#128](https://github.com/canton-foundation/canton-dev-fund/pull/128) in the Dev Fund 2.0 transition when the update window ended, and [#324](https://github.com/canton-foundation/canton-dev-fund/pull/324), where the maintainer preferred to see "additional adoption, differentiation, and real-world usage emerge". This proposal delivers an assistant inside the reference wallet's own UI, bounded by its existing signing route, and its 60% tranche is contingent on an endorsed assistant package PR and on adoption evidence rather than on a delivered artifact.

**Why adoption evidence rather than demos.** Independent teams using the package is stronger evidence of ecosystem value than a model demo, which is why the majority of the funding sits behind the assistant package PR and verified integrations.

---

## Maintenance

Unlockit maintains the package through the grant period, documenting ownership, issue handling, security disclosure, releases and tracking of relevant upstream changes. Post-grant duration, staffing and funding are open decisions. Maintenance does not imply operating hosted agent services or customer-specific integrations. If the assistant package PR is not merged and maintenance stops, the Apache-2.0 code stays public with 90 days notice, and repository rights are offered to the Foundation or an agreed successor.

---

## Risks

- **Autonomy confusion.** Users may mistake guidance for authorization. The UI labels drafts, requires explicit approval, and is tested against the authority boundary.
- **Prompt or context injection.** Untrusted wallet or dApp content may influence explanations. Context is minimized, treated as data, and tested against injection and malformed input. A natural-language request that exceeds the wallet's supported action catalog is explained as a limitation and fails closed rather than being improvised.
- **Privacy.** Wallet and party context is sensitive. The package follows the wallet's existing visibility and consent boundaries, minimizes and makes inspectable the context sent to an external model, and documents that external processing.
- **Stale state.** A draft may no longer match current wallet state. The review route revalidates or rejects stale drafts before approval.
- **Hashing library availability.** If the RFP #14 prepared-transaction hashing library is not published or merged in time, the hash-coverage part of the explanation is not shipped and no claim about it is made; the transaction explanation falls back to `core-tx-visualizer` alone, and the dependency status is recorded in the milestone evidence.
- **Interface drift.** Wallet Gateway, dApp SDK or upstream interface changes may break the integration. Compatibility claims require versioned tests and a recorded baseline.
- **Upstream timing.** Maintainer review and the extension surface are outside our control. An upstream delay moves the start of Milestone 1 or 2 and does not consume the adoption window, which opens only at Milestone 3 acceptance. Milestone 4 pays on review and endorsement rather than merge.
- **Adoption.** Independent adoption is outside our control. Adoption terms and acceptable evidence must be agreed with the Foundation before approval.

---

## Open Decisions

Open before submission: total funding and per-milestone amounts, the adoption window length, the adopter count and per-adopter amount, named adoption partners, responsible fork maintainers, the security and privacy reviewer, the fork repository location, model and provider policy including any deterministic fallback, and post-grant maintenance expectations. Material scope, milestone, funding, licensing, model, privacy or integration changes follow the applicable Development Fund governance process. Technical decisions and interface evidence will be recorded publicly. Unlockit controls delivery in its fork.
