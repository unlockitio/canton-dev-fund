## Development Fund Proposal

| Field | Details |
|---|---|
| **Author** | Unlockit (luis.marado@unlockit.io) |
| **Organization** | Unlockit |
| **RFP** | RFP-14, Wallet and dApp Integration tooling (Developer Experience, Tooling & Education) |
| **Champion** | [David Richards, Digital Asset](https://github.com/canton-foundation/canton-dev-fund/blob/main/sig-directory.md) (david.richards@digitalasset.com) |
| **Total Funding Request** | 2,900,000 CC |
| **Project Duration** | 20 weeks of delivery (Milestones 1-3). From Milestone 3 delivery: assistant package and internationalization PRs submitted within 2 weeks, then reviewed under the Milestone 4 time limits, and a 12-month adoption window (Milestone 5) |
| **Status** | Draft |
| **PR** | _not yet opened_ |
| **Created** | 2026-12-11 |
| **Approved** | _pending_ |
| **Label** | `wallet-apps` |

---

## Abstract

This proposal responds to [RFP #14, Wallet and dApp Integration tooling](../../2026-2028-strategic-roadmap.md). It adds an optional Apache-2.0 assistant to the Open Source Reference Wallet’s web app and browser extension. The assistant explains what users can do and prepares drafts for review. Signing or execution still requires explicit user approval.

Unlockit delivers the package in [`unlockitio/wallet`](https://github.com/unlockitio/wallet), its fork of upstream [`canton-network/wallet`](https://github.com/canton-network/wallet). The starting point for this proposal is the upstream repository. The standard wallet still works with the assistant off.

The web wallet, Wallet Gateway and browser extension keep English as the default and add at least one language. For supported transactions, all three show readable descriptions based on the [draft Clear Signing specification (PR #299)](https://github.com/canton-foundation/cips/pull/299), with or without the assistant.

Unlockit requests 2,900,000 CC: approximately 40% for delivery, 17% for upstream merges and 43% for verified independent adoption.

![Web wallet mockup with the assistant showing a transfer draft](../../proposals/assets/img/rfp-14-illustrations/01-web-wallet-draft.png)

*Figure 1. The assistant in the web wallet with a transfer draft ready for review. Illustrative mockup with mock data.*

---

## RFP Alignment

[RFP #14, Wallet and dApp Integration tooling](../../2026-2028-strategic-roadmap.md) invites proposals that improve "wallet integration tooling, reusable wallet components, signing flows, account/party management, and application-to-wallet interactions". This proposal addresses all five themes. For signing flows and account/party management, it explains and prepares drafts, while the existing wallet and Wallet Gateway keep control of signing, keys, parties and accounts.

| RFP #14 theme | What this proposal delivers |
|---|---|
| Wallet integration tooling | An opt-in package that any team building on the reference wallet can enable, with documented integration assumptions, configuration and tests |
| Reusable wallet components | A component that reads the wallet information the user may see, a component that prepares drafts for review and a list of allowed actions, each reusable without the chat |
| Signing flows | An explain-before-sign step in front of the existing review and signing route, built on the dependencies below |
| Account and party management | Explanation and guidance for the party, account and permission context the wallet already exposes |
| Application-to-wallet interaction | dApp SDK requests explained in user terms and prepared for review on the existing SDK boundary |

[RFP #26, Key Management and Signing Controls](../../2026-2028-strategic-roadmap.md), is a secondary reference: its interest in letting signers "verify transaction intent, counterparties, amounts, permissions, and other material parameters before authorization" is the same user need this proposal serves at the UX layer. This proposal is filed under RFP #14 because it delivers wallet and dApp integration tooling.

---

## Specification

### 1. Objective

Deliver and test the assistant in the Reference Wallet fork, with a separate open-source AI service that other teams can host and reuse. Make the Gateway approval page easier to read by showing the transaction description and key details first. Test that explanation and drafting stay separate from approval, signing and execution.

In the first release a user can:

- see their portfolio and available actions, with wallet data clearly separated from suggestions
- ask questions about balances, assets, history and what an action requires
- get step-by-step help with a supported wallet or dApp action
- review a draft that shows its inputs and what is expected to happen
- explicitly approve or reject the transaction in the Gateway on the web, or on the extension’s own approval screen
- recover from missing information, stale state, a denied approval, an unsupported request or a Wallet Gateway error

### 2. Implementation Mechanics

The assistant is an opt-in module inside the reference wallet. It takes a user's question or a dApp request, explains it in the context of that wallet, and prepares a draft when an action is needed. The package provides the components for this.

#### What the user can do

The assistant supports three flows:

- **Discovery.** The agent explains the user's assets, their status and the supported next actions. The user continues in the existing UI or picks a guided journey.
- **Prepare an action.** The agent can prepare any supported action on its approved list (the allowlist). It asks for missing details, checks them, and prepares a draft showing the expected outcome. In Portfolio, for example, a transfer draft shows recipient, asset, amount, account and any fees; accepting an offer or enabling a preapproval shows its own details. After the user explicitly approves, the existing signing route processes the request and the UI reports its status.
- **dApp journey.** A supported dApp sends an interaction through the existing dApp SDK and [CIP-0103](https://github.com/canton-foundation/cips/blob/main/cip-0103/cip-0103.md) dApp API, including transaction requests the baseline wallet already supports. The agent explains it in user terms and may prepare a response for review.

![A woman asks a question, reviews a draft and approves it herself](../../proposals/assets/img/rfp-14-illustrations/02-ask-review-approve.png)

*Figure 2. The user asks, reviews the draft, then decides whether to approve. Illustrative scene.*

#### How it works

Five components take a request from question to reviewable draft:

- **Context adapter.** Reads the wallet information the user is permitted to see and labels it as current, stale or unavailable.
- **Assistant UI.** Streams answers in a chat, explains assets and available actions, and guides the user through existing screens.
- **Draft builder.** Turns a request into a non-binding, reviewable draft of a supported action, preserving wallet-supplied values such as parties, assets and amounts.
- **Intent validation.** The AI model describes proposed actions in a fixed format, such as a transfer with an amount and a recipient. The wallet checks every proposed action against the allowlist and rejects unknown, malformed or ambiguous proposals.
- **Handoff.** Passes the draft to the existing review, approval and signing route.

![Flow from request through five components to the existing wallet](../../proposals/assets/img/rfp-14-illustrations/07-request-to-draft.svg)

*Figure 3. From request to reviewable draft. Proposals that fail validation go no further.*

#### How it runs

**Opt-in.** Teams choose whether to include the assistant when they build the wallet, or turn it on and off in a running wallet. The standard wallet works fully without it, or if the AI model is unavailable.

**AI service and inference.** The wallet assistant is the first client of a separate, hostable, reusable open-source AI service. The web wallet and the browser extension both use it through an embedded LLM SDK. The service exposes a chat API compatible with OpenAI’s API, so other applications can connect to it with existing tools. To reach AI models, it supports providers that use either the OpenAI or Anthropic API format, whether directly or through a gateway. The service may also support a lightweight local model through an API that uses the OpenAI format. If no AI provider is configured, the service can use a free default model on test networks only, with test data. The assistant then shows a notice: "No AI provider is set up. Using a free default model. Use test data only." Setup instructions explain how to change it. No provider keys are included in the repository. For any other use, whoever deploys the AI service configures their own provider credentials in it. Wallet users do not need to supply any. The service stores and uses those credentials without passing them to the wallet. Requests leaving the wallet include only the context needed for the request, never wallet secrets or raw browser storage. Other applications can reuse the service; this proposal does not commit to integrating them.

#### Authority boundary

Each step has a clear owner: the agent explains and prepares, the user explicitly approves every binding action, and the Wallet Gateway or the browser extension authorizes and signs through the existing route. Keys, signing and custody stay with the wallet, outside the package.

![Draft on the left, user approving in the centre, wallet vault with key on the right](../../proposals/assets/img/rfp-14-illustrations/03-authority-boundary.png)

*Figure 4. The assistant prepares (left), the user approves (centre), and the wallet signs and keeps the keys (right). Illustrative scene.*

### 3. Architectural Alignment

The package adds an assistant to the Open Source Reference Wallet and shows users what they're approving. It builds on the wallet's existing transaction tools and keeps approval and signing in the Wallet Gateway and the browser extension.

It works at the application layer, on top of the existing dApp SDK, Wallet Gateway and signing route. Canton's authorization and privacy model stays unchanged. The package draws on these tools and standards:

- **Preparing an action.** The assistant explains dApp requests made through [CIP-0103](https://github.com/canton-foundation/cips/blob/main/cip-0103/cip-0103.md) and helps users prepare token actions that follow [CIP-0056](https://github.com/canton-foundation/cips/blob/main/cip-0056/cip-0056.md).
- **Reading the transaction.** Transactions reach the wallet in an encoded form that people cannot read. The wallet's existing [transaction visualizer](https://github.com/canton-network/wallet/tree/main/core/tx-visualizer) decodes them, so the review screen can show what will happen.
- **Describing it clearly.** [Clear Signing](https://github.com/canton-foundation/cips/pull/299) adds descriptions written for users. Unlockit adds support for showing them in the user's language. This standard is still a draft, so Unlockit demonstrates it on a defined set of transactions and records the revision used. During the grant, Unlockit tracks revisions to the Clear Signing draft, contributes feedback and proposed changes, and updates the integration to reflect changes relevant to supported transactions.

![A man puzzled by an encoded transaction, then at ease reading a clear one](../../proposals/assets/img/rfp-14-illustrations/04-clear-signing.png)

*Figure 5. The same transaction in encoded form and as a readable description. Illustrative scene.*

This proposal builds on the [Open Source Reference Wallet (#90)](../../proposals/2026-03-DA-proposal-open-source-reference-wallet.md), the [Wallet Gateway Reference Implementation (#109)](https://github.com/canton-foundation/canton-dev-fund/pull/109/changes) and [Splice](https://github.com/canton-network/splice). This proposal does not change their scope, funding or ownership. Other dApps can be used to test the wallet flows delivered by this grant through the [CIP-0103 dApp API](https://github.com/canton-foundation/cips/blob/main/cip-0103/cip-0103.md).

#### Architectural views

The assistant calls a separate AI service, which normally calls a provider-operated model. Neither the service nor the model participates in the Wallet Gateway approval, authorization or signing route.

![System Context Diagram](../../proposals/assets/img/open-source-reference-wallet-agentic-system-context.svg) ([PlantUML source](../../proposals/assets/puml/open-source-reference-wallet-agentic-system-context.puml))

The wallet has two interfaces: the **Wallet UI** on the web and the **Browser Extension**. Each can include an optional assistant. The two assistants make up the **Agentic UX UI**, which holds the components described above.

- **Web:** the Wallet UI shows balances, assets, history and supported actions, and describes a transaction before the user sends it for approval. The user approves it on the **Wallet Gateway** approval page, and the Gateway signs and submits it.
- **Extension:** the user approves on the extension's own approval screen, and the extension signs the transaction and submits it directly to the Canton ledger.

The shared **Clear Signing** library builds on the work in `canton-network/wallet` where available: the [interfaces](https://github.com/canton-network/wallet/tree/main/core/clear-signing-lib) and the [implementation in progress](https://github.com/canton-network/wallet/pull/3175). It reads descriptors for supported transactions and provides the same description in the Wallet UI, on the Gateway approval page and in the extension. It also gives the assistant context for its explanations. Both assistants call one separate **AI service**, which normally calls a provider-operated model. The service and the model are outside the wallet. The LLM SDK is client code embedded in the assistants.

![Container Diagram](../../proposals/assets/img/open-source-reference-wallet-agentic-container.svg) ([PlantUML source](../../proposals/assets/puml/open-source-reference-wallet-agentic-container.puml))

The [web wallet mockup](../../proposals/assets/mockups/index.html) and the [browser-extension mockup](../../proposals/assets/mockups/browser-extension/index.html) are static; the extension [README](../../proposals/assets/mockups/browser-extension/README.md) maps reused and proposed elements to upstream paths and revision evidence.

### 4. Backward Compatibility

*No backward compatibility impact* on Canton protocol behaviour, ledger models, custody, settlement, governance or signing primitives. The changes are additive. With the opt-in assistant off, standard wallet flows and existing dApp SDK and Wallet Gateway integrations still work. The assistant rejects unsupported requests without acting.

Translation and Clear Signing work with or without the assistant. Existing text across the web wallet, browser extension and full Gateway UI moves into translation catalogs. The default English interface keeps its existing text and behaviour, with three exceptions: Clear Signing descriptions for supported transactions in all three interfaces, clearer transaction details on the Gateway and extension approval screens, and the new Gateway approval-page layout. Gateway approval and signing still work as before.

Any unavoidable fork interface change includes migration and rollback guidance and must pass fork tests and applicable upstream tests.

---

## Milestones and Deliverables

Milestones 1–3 cover delivery and testing in Unlockit’s fork (approximately 40% of the grant). Their acceptance does not depend on upstream approval or adoption. Unlockit controls delivery in its fork. Milestone 4 covers two separately assessed upstream pull requests (approximately 17%), and Milestone 5 covers verified adoption by independent teams (approximately 43%).

| Milestone | When, if on schedule |
|---|---|
| M1: reference wallet UI | Weeks 1-10 |
| M2: browser extension | Weeks 11-16 |
| M3: hardening and release | Weeks 17-20 |
| M4: upstream contribution | Assistant and internationalization PRs forecast for weeks 21-22, then maintainer review |
| M5: adoption | 12 months from Milestone 3 delivery |

![Timeline of Milestones 1 to 5](../../proposals/assets/img/rfp-14-illustrations/05-milestone-timeline.svg)

*Figure 6. Milestone timeline if delivery is on schedule.*

Weeks count from the date the grant is approved. Milestones 1-3 run in sequence: Milestone 1 starts on that date, and Milestones 2 and 3 each start when the previous milestone is delivered, without waiting for Committee acceptance. Milestones 4 and 5 both start when Milestones 1-3 have been delivered.

The deadlines for Milestones 2 and 3 stay at the end of weeks 16 and 20, counted from grant approval, even if an earlier milestone is delivered late. Duration and the agreed funding amounts stay the same. Incomplete upstream features do not change the Milestone 1 or 2 deadlines. Unlockit builds on what is available and documents any resulting limitations. The browser extension delay exception in Milestone 2 still applies.

If Unlockit delivers Milestone 1 or 2 late, payment is paused until delivery and acceptance. For each of Milestones 1-3, every full two weeks of delay past its deadline that is attributable to Unlockit reduces that milestone's payment by 10% of its amount, up to a maximum reduction of 20%. Each of Milestones 1-3 counts as delivered on the date Unlockit submits its complete evidence for acceptance.

### Milestone 1: reference wallet UI

- **Committed Date:** end of week 10. Starting point: the reference wallet UI as it stands when the grant begins.
- **Focus:** the opt-in assistant, the separate AI service and multi-language support in the reference wallet UI and the full Wallet Gateway UI.
- **Deliverables / Value Metrics:**
  - **Upstream design discussion:** Design discussion opened with the `canton-network/wallet` maintainers before implementation
  - **Wallet assistant:** Explains assets and actions, prepares drafts for supported actions, and hands them off to the existing transaction review flow. Demonstrated with at least one supported dApp request made through CIP-0103.
  - **AI service:** Separate hostable, reusable open-source AI service, with public source and hosting and client setup instructions. Demonstrate the wallet assistant as its first client, working end to end through the service with at least one AI provider. Expose a chat API compatible with OpenAI’s API, support providers that use either the OpenAI or Anthropic API format, and include a default configuration for a free model, for test networks only, with setup instructions and a notice when it is in use. Demonstrate the free model on a test network with test data. Tests show it is used only when no provider is configured and only on test networks. Provider credentials are configured in the AI service, not in the wallet.
  - **Gateway approval page and translation:** Existing Wallet Gateway approval page improved, reusing the visualization components available when the work starts, to show a plain-language description and the key details first for supported transactions, with technical details, such as the transaction data and hash, presented clearly, and the full Gateway UI available in the same languages as the Wallet UI
  - **Clear Signing:** Draft [Clear Signing (CIP-TBD, PR #299)](https://github.com/canton-foundation/cips/pull/299) demonstrated in English and at least one additional language on token transfers, preapprovals and allocations in the Wallet UI and on the Gateway approval page, and on two general dApp transactions on the Gateway approval page, with publication of the revision used and the cases covered and not covered
  - **Wallet and assistant languages:** Wallet UI with English kept as the default and at least one additional language added, the new assistant available in the same languages, and a guide for adding more
  - **Tests and documentation:** Tests and public documentation

### Milestone 2: Agentic UX for the browser extension

- **Committed Date:** end of week 16. This assumes the browser extension is ready to build on when Milestone 2 starts. If it is delayed, Unlockit and the Committee will discuss how to adjust the dates, and this does not count as a late delivery by Unlockit.
- **Focus:** the same assistant and languages in the browser extension.
- **Deliverables / Value Metrics:**
  - **Extension assistant:** Assistant running in the extension, with the AI service and provider-operated model running outside it
  - **Draft handoff:** Drafts handed to the extension's existing review, approval and signing flows
  - **Clear Signing:** Demonstrate Clear Signing on the Milestone 1 transactions supported by the browser extension, in the same languages, and list the transaction types covered.
  - **Extension approval screen:** Transaction details, including the data and hash, presented clearly
  - **Extension languages:** Extension UI with English kept as the default and the same additional languages added
  - **Authority boundary tests:** Tests showing the model cannot reach keys or raw storage, or approve, sign, submit or execute
  - **Documentation:** Setup, configuration and supported-browser documentation

![Extension mockup with the assistant draft beside the approval screen](../../proposals/assets/img/rfp-14-illustrations/10-extension-approval.png)

*Figure 7. The assistant draft (left) and the separate approval screen (right) in the extension. Illustrative mockup with mock data.*

### Milestone 3: Security hardening, documentation and release

- **Committed Date:** end of week 20.
- **Closure condition:** Milestones 1-3 are accepted and paid before closure.
- **Focus:** a reviewed, reproducible Apache-2.0 release.
- **Deliverables / Value Metrics:**
  - **Threat model and data-minimization policy:** Document what could go wrong, what safeguards address those risks, and what information the assistant may send to the AI model.
  - **Internal security and privacy review before release:** In-depth review. Verify that the assistant sends the model only the information needed for each request and treats wallet and dApp content as data, not instructions.
  - **Independent security review, if requested:** If the Committee requests an independent security review, Unlockit will arrange it once the scope and cost are separately agreed based on the reviewer’s quote.
  - **Language review:** Fluent-speaker check of the review, approval and Clear Signing text, including the Wallet Gateway approval page, in each additional language before release
  - **End-to-end tests:** End-to-end tests, including model failure and fallback to the standard wallet. Cover hidden instructions in wallet and dApp content and malformed input. Verify that the assistant explains why it rejects unsupported requests and takes no action. Verify that if wallet state changes after a draft is created, the review flow revalidates or rejects the draft before approval.
  - **Tagged release:** Tagged release with setup, configuration, compatibility and maintenance documentation

### Milestone 4: Upstream contribution

- **Focus:** bring the work from the fork to the standard required by the canonical repository, [`canton-network/wallet`](https://github.com/canton-network/wallet), so that every team using the Reference Wallet can benefit. It is offered as two separate PRs. The internationalization PR comes first and stands alone. The assistant package PR builds on it: both can be reviewed in parallel, and the assistant package PR merges after the internationalization PR. Unlockit offers to help maintain merged contributions and is open to a broader role in maintaining the canonical Reference Wallet, as described under Maintenance.
- **Committed Date:** submit both PRs ready for review within two weeks of Milestone 3 delivery. Review and merge then follow the time limits below, independently of the adoption window.
- **Deliverables / Value Metrics:**
  - **Internationalization PR (100,000 CC):** a separate upstream PR to `canton-network/wallet` that meets this checklist:
    - moves existing Wallet UI, Wallet Gateway UI and browser-extension strings into message catalogs with locale selection and adds at least one additional language alongside the default English
    - uses the [upstream Clear Signing library](https://github.com/canton-network/wallet/tree/main/core/clear-signing-lib) where available, adds only what is missing, and applies it for supported transactions in the standard Wallet UI, on the Wallet Gateway approval page and in the browser extension, whether the assistant is on, off or absent
    - makes the selected language available to Clear Signing so labels and transaction descriptions can follow the user's language, a topic [under discussion](https://github.com/canton-foundation/cips/pull/299#discussion_r4797916330) in the draft [Clear Signing standard (CIP-TBD, PR #299)](https://github.com/canton-foundation/cips/pull/299). Unlockit proposes the format change needed upstream. This does not depend on the draft being approved
    - keeps the default English text and behaviour of all three interfaces unchanged apart from the Clear Signing descriptions, clearer transaction details and the new layout of the Wallet Gateway approval page, with existing tests passing
    - lets teams add another language without code changes and includes a short guide
    - builds and passes the repository's CI on its own, without the assistant package PR
    - follows the repository's published contribution guidelines
  - **Assistant package PR (400,000 CC):** a complete upstream PR to `canton-network/wallet` that meets this checklist:
    - contains the modular, opt-in package with its own message catalogs, documentation and tests
    - builds on the internationalization PR, uses its shared Clear Signing component, and passes the repository's CI against that base
    - keeps existing wallet journey tests passing with the assistant turned off
    - includes tests showing that the assistant cannot approve, sign, submit or execute
    - follows the repository's published contribution guidelines
  - **Public package:** The Apache-2.0 package stays public whatever the maintainers decide

![Decision flow for an upstream pull request](../../proposals/assets/img/rfp-14-illustrations/08-pr-decision.svg)

*Figure 8. Review path for each upstream PR. The terms below prevail.*

**How each PR is decided.** Each PR has its own review, decision and payment under the rules below, and the merge order above applies.
- **Review:** Before submitting the PRs, Unlockit agrees the review process with the maintainers. Maintainers respond within two months of the review-ready submission and one month of each resubmission. They either merge the PR or explain in writing what needs to change or why it will not be merged, identifying the unmet checklist item or other specific concern.
- **Corrections:** after a written explanation from the maintainers, Unlockit resubmits within 30 days with reproducible evidence of the fix, at most twice per PR and once for a serious issue.
- **Committee:** If the maintainers do not respond within the agreed review period, Unlockit may ask the Committee to request a written response from the core team or ask the core team to appoint another reviewer. The maintainers retain the merge decision.
- **Missed deadlines:** For each PR, every full two weeks of cumulative delay attributable to Unlockit beyond its submission or resubmission deadlines reduces that PR’s payment by 10%, up to a total reduction of 20%. Time spent waiting for maintainer review or merge does not count.
- **Serious issues**, shown with reproducible evidence: the assistant can approve, sign, submit or execute without the user's explicit approval; keys, secrets or raw browser storage leave the wallet or reach the model; or a vulnerability rated CVSS 7.0 or above.

Each PR is paid separately when it is merged into `canton-network/wallet`. If a PR is not merged, its payment is not due. Milestones 1–3 and 5 are unaffected.

### Milestone 5: Adoption

- **Committed Date:** 12 months from Milestone 3 delivery, the hard deadline.
- **Focus:** independent teams using the package.
- **Deliverables / Value Metrics:**
  - **Independent adoption:** Five independent wallets or dApps using the package on a real, non-demo path, each confirmed by the adopting team.
  - **Evidence per adopter:** a public dependency on the default branch, or written confirmation of production or staging use with a Committee contact
  - **Documentation and reporting:** Tutorial, integration guide and final report, delivered regardless of adoption

- **Who counts:** teams with no common ownership or control with Unlockit and no payment from us for the integration, verified by the Foundation. Demos and proofs of concept do not count, and an integration we write counts only once the adopting team merges it.
- **Timing:** teams may start early, but integrations are verified and paid only after Milestone 3 acceptance, against the accepted release. The window is always the full 12 months from Milestone 3 delivery. Integrations completed within the adoption window may be verified and paid after it closes, provided they meet the criteria and Milestone 3 has been accepted.

---

## Acceptance Criteria

Technical decisions and interface evidence will be recorded publicly.

Milestone-specific criteria are listed above. Across milestones, the Tech & Ops Committee evaluates the following:

**Delivery (Milestones 1-3).**

- **Data minimization.** Requests leaving the wallet contain no secrets or raw browser-storage contents. Each request sends only the wallet information it needs, and that information can be inspected. Follow the wallet’s existing visibility and consent rules, and document what information is sent to the external AI provider and why.
- **Intent allowlist.** The wallet rejects unknown or malformed proposals and checks each proposed action in the model's fixed format against the list of actions the assistant may prepare before it reaches wallet review.
- **No autonomous signing.** Tests show agent output alone cannot approve, sign, submit or execute, and that every binding operation prepared by the assistant goes through the existing review, approval and signing route of the interface in use. The wallet clearly labels proposed transactions as drafts before the user approves them.
- **Fallback.** The standard wallet UX stays functional when the package is disabled or the AI model is unavailable, hits a usage limit, takes too long to respond or returns an invalid response.
- **Supported journeys only.** Flows are demonstrated only for action types present in the documented baseline or explicitly identified as package-specific.
- **M1 AI service.** Another team can host the open-source service using the public instructions. Demonstrate a wallet assistant request and response end to end through the service with at least one provider, without asking the wallet user for provider credentials or bypassing the existing approval and signing route.
- **Reproducibility.** Apache-2.0 source, setup instructions, test commands, compatibility record and limitations are public; tests pass, including approval, rejection, stale-state, error and unsupported-request cases. Record the versions tested and publish the compatibility test results. Compatibility claims apply only to those versions.
- **Internationalization.** The delivered surfaces, including the full Wallet Gateway UI, use English by default and support at least one additional language, all from message catalogs; missing translations fall back to English, and a further language can be added without code changes.
- **Documentation.** Sufficient for another team to build, run, inspect and extend the package.

**Value (Milestones 4-5).** The headline value metrics are two upstream PRs merged and paid separately under the Milestone 4 terms, and five independent wallets or dApps integrating the package on a real path, on the evidence terms in Milestone 5.

---

## Funding

Material scope, milestone, funding, licensing, model, privacy or integration changes follow the applicable Development Fund governance process.

**Total Funding Request:** 2,900,000 CC

Unlockit requests 2,900,000 CC, subject to Tech & Ops Committee review before approval.

### Payment Breakdown by Milestone

| Milestone | Tranche | Payment |
|---|---|---|
| Milestone 1: reference wallet UI | Delivery | 500,000 CC upon committee acceptance |
| Milestone 2: browser extension | Delivery | 375,000 CC upon committee acceptance |
| Milestone 3: hardening and release | Delivery | 275,000 CC upon committee acceptance |
| Milestone 4: upstream contribution | Upstream | up to 500,000 CC: 400,000 CC for the assistant package PR and 100,000 CC for the internationalization PR, each paid separately on merge under the Milestone 4 terms |
| Milestone 5: adoption | Adoption | Up to 1,250,000 CC: 250,000 CC per verified independent adopter, up to five adopters. |
| **Total** | | **2,900,000 CC** |

![Funding split: delivery 40%, upstream 17%, adoption 43%](../../proposals/assets/img/rfp-14-illustrations/09-funding-split.svg)

*Figure 9. Funding by tranche.*

Milestones 1-3 together total 1,150,000 CC, approximately 40% of the request. Each milestone has a fixed agreed amount, paid only once it is delivered and accepted. Work starts from the Reference Wallet as it stands when the grant begins. Milestones 1 and 2 do not depend on every upstream feature being finished. Where one is incomplete, Unlockit builds on what is available and documents any resulting limitation. A limitation caused by the incomplete upstream feature does not by itself block acceptance; all other milestone deliverables still apply. Milestone 4 is up to 500,000 CC, approximately 17%, paid only for PRs merged under the Milestone 4 terms. Milestone 5 is up to 1,250,000 CC, approximately 43%, contingent on adoption evidence. If neither materializes, that 1,750,000 CC is not paid at all. Adoption payments are capped at the Milestone 5 share.

### Funding Locking

Unlockit will set aside at least 25% of each payment it receives for Milestones 1-3 and maintain that reserve until the end of the grant, including the Milestone 5 adoption window. No specific custody or locking arrangement is required. Unlockit may lock the funds or use a yield-bearing arrangement, provided the required reserve is maintained throughout that period.

### Volatility Stipulation

The grant amounts are fixed in Canton Coin throughout the grant, including the 12-month adoption window. Unlockit bears the risk of price changes and will not seek a price adjustment. The agreed amounts may change only through a written amendment agreed in response to a material change in scope requested by the Committee.

---

## Co-Marketing

Subject to Foundation agreement, Unlockit will support: a coordinated announcement; an architecture article on the preparation, approval and signing responsibilities; a recorded walkthrough of discovery, preparation, review, approval, rejection and recovery; a clone-and-run tutorial; a joint post with each verified adopter who agrees to participate; and publication of test evidence, compatibility records and limitations.

---

## Motivation

Using a wallet should be as simple as asking a question or choosing what to do next. A user can ask how to send a payment, get an explanation in plain language and review a draft before deciding whether to approve it. The wallet can also suggest a next step based on what’s happening at the time, such as “Explain this pending request.” Tapping it asks the assistant for help without typing a prompt or approving a transaction.

![An older woman at a kitchen table about to tap a suggestion on her laptop](../../proposals/assets/img/rfp-14-illustrations/06-motivation.png)

*Figure 10. Tapping a suggestion asks for an explanation. It does not approve anything. Illustrative scene.*

Showing what matters for the task at hand helps people get to the next step without sorting through unfamiliar menus or technical details. For someone new to digital wallets, it also makes it easier to understand what they’re approving.

Consumer adoption is easier when people can start in a familiar app or choose the interaction that suits them at the time. In the wallet, that could mean tapping a suggested action or typing a question. In the future, voice could help people who find speaking easier than typing, and a messaging app such as WhatsApp or Telegram could offer another way to start. Users would still review and approve transactions in the wallet.

Language matters most when money is about to move. A translated interface helps people get started; Clear Signing helps them understand what they’re about to sign. Together, they let people use the wallet and review supported transactions in a language they understand, where translations are available.

Putting these capabilities in the Reference Wallet gives wallet providers a working example they can adapt to different markets and user needs. A shared way to describe transactions makes it easier for dApp teams to integrate with more wallets without redesigning the approval experience each time. That makes it easier for providers and dApps to reach new users, and for those users to adopt Canton applications with confidence.

---

## Rationale

**Why build this into the Reference Wallet?** Wallet teams adding an assistant face the same decisions: what information it can use, what it can prepare, and where the user takes over. The Reference Wallet gives those teams a working example they can adapt. The assistant prepares a draft; the user reviews and approves it through the existing wallet flow. That improves the experience without changing who holds the keys or how transactions are signed.

**Why share Clear Signing across interfaces?** The web wallet, the Gateway approval page and the extension can use the same transaction descriptions instead of each defining its own. Wallet providers can adapt the interface to their users, and dApp teams get a common way to describe supported transactions for review. The descriptions work even when the assistant is off, so clearer approval does not depend on adopting the assistant. The general dApp transactions may come from [Concordia (#184)](https://github.com/canton-foundation/canton-dev-fund/pull/184), Unlockit's approved grant, which benefits from wallets being able to describe its transactions. This proposal funds only their descriptions and demonstration, not Concordia itself.

**How this fits with adjacent work.**

- **[Open Source Reference Wallet (#90)](https://github.com/canton-foundation/canton-dev-fund/pull/90).** The web wallet and browser extension provide the foundation for the assistant. Unlockit adds guided actions and reviewable drafts to those interfaces while keeping the existing approval and signing flows.
- **[Wallet Gateway Reference Implementation (#109)](https://github.com/canton-foundation/canton-dev-fund/pull/109).** The Gateway already has a transaction visualizer on its approval screen, and Milestone 6 of #109 covers a common display schema, reusable visualization components and a confirmation screen. This proposal reuses what is available from that work and from the [upstream Clear Signing library](https://github.com/canton-network/wallet/tree/main/core/clear-signing-lib), and improves the user experience. It adds the assistant, translations and the same transaction descriptions across the web wallet, the Gateway and the extension. On the Gateway approval screen, it puts a plain-language description of the transaction and the details that matter to the user first, while keeping technical details available for inspection. It improves on the upstream library and the [draft Clear Signing specification (PR #299)](https://github.com/canton-foundation/cips/pull/299) by showing descriptions in the user's language for supported transactions, which neither covers today, and translates the full Gateway UI. The underlying approval and signing flow stays in place.
- [BlockBot](https://github.com/canton-foundation/canton-dev-fund/pull/1056) proposes conversational access through WhatsApp. This proposal starts inside the Reference Wallet’s web interface and browser extension, where users already manage their assets. A future messaging gateway for WhatsApp or Telegram could reuse the AI service and the same approach to preparing drafts.
- [Canton ClearSign](https://github.com/canton-foundation/canton-dev-fund/pull/82) proposed clearer transaction review in a separate wallet. This proposal brings readable descriptions into the Reference Wallet’s existing flows through a shared Clear Signing library. Other wallets could reuse that approach to explain supported transactions in more languages, without having to adopt the assistant.
- [FTP’s approved proposal](https://github.com/canton-foundation/canton-dev-fund/pull/617) delivered a [published hashing library](https://www.npmjs.com/package/@canton-network/core-tx-hashing), which the browser extension already uses. This proposal does not repeat that work. It focuses on presenting transaction details, including the hash, clearly.

**How to tell whether it creates value.** The demo produced during the grant will show that this experience works in the Reference Wallet. Upstream integration gives other teams a place to start, and verified use by independent wallets or dApps shows whether the work is useful beyond the original implementation. That is why approximately 17% of the funding is tied to upstream merges under Milestone 4 and approximately 43% to verified independent adoption under Milestone 5.

---

## Maintenance

Unlockit maintains the package through the grant period, documenting ownership, issue handling, security disclosure, releases and tracking of relevant upstream changes.

For each Milestone 4 pull request that merges upstream, Unlockit offers to help maintain the merged contributions for the rest of the grant and for one year after it ends. Unlockit is also open to discussing a broader or longer-term role in maintaining the Reference Wallet with its maintainers. This offer does not extend the grant or adoption window, change funding, or add an acceptance or payment condition to Milestone 5. Maintenance does not imply operating hosted agent services.

If Unlockit plans to stop maintaining the fork, it will notify adopters in advance and offer to hand over the repository to the Foundation or an agreed successor. The code will remain public under Apache 2.0.

---

## Final Checks Before Submission

Remove this section before submission.

- Identify adoption partners.
- Decide whether to offer a rule-based assistant fallback.
