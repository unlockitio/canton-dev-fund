## Development Fund Proposal

**Author:** Unlockit (luis.marado@unlockit.io)
**Status:** Draft
**Created:** 2026-08-19
**Label:** wallet-apps
**[Champion](https://github.com/canton-foundation/canton-dev-fund/blob/main/sig-directory.md):** David Richards, Digital Asset (david.richards@digitalasset.com)


## Abstract

This proposal requests Development Fund support for **Open Source Reference Wallet Agentic Extension**, an open-source Agentic UX implemented by Unlockit in a fork of the [Open Source Reference Wallet repository](https://github.com/canton-network/wallet) described in the [approved Open Source Reference Wallet proposal](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-03-DA-proposal-open-source-reference-wallet.md). The canonical Open Source Reference Wallet remains the baseline and compatibility target; delivery, acceptance, and release occur in Unlockit's fork rather than through a merge into the canonical repository or another existing upstream repository.

The agent will explain what the user can do, surface relevant portfolio and workflow context, guide the user through supported journeys, and prepare actions for review. A prepared action is non-binding. The user must explicitly approve it through the fork's existing wallet approval and signing boundary before any binding execution occurs. The fork will reuse the Open Source Reference Wallet's application structure, dApp SDK, Wallet Gateway, APIs, and test conventions, and will track relevant upstream releases and interfaces where practical without creating a separate signing path.

The proposal does not fund autonomous signing, bypassing the Wallet Gateway, custody or ledger primitives, settlement primitives, SV governance reimplementation, or deprecated Validator Wallet work. It delivers a forked reference implementation and reusable UX pattern for wallet providers, dApp developers, and Canton ecosystem teams. Grant support does not depend on upstream merge, maintainer acceptance, validator-stack uptake, or release from the canonical repository.

---

## Specification

### 1. Objective

Deliver an open-source, provider-agnostic Agentic UX in an Unlockit fork of the [Open Source Reference Wallet repository](https://github.com/canton-network/wallet) described in the [approved Open Source Reference Wallet proposal](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-03-DA-proposal-open-source-reference-wallet.md). The canonical repository is the baseline and compatibility target, while the fork is the implementation, release, and maintenance boundary, with clear, testable separation between explanation, preparation, approval, signing, and execution.

The first release should enable a user to:

- understand portfolio state and the supported actions available in the current context
- ask questions about wallet concepts, balances, assets, transaction history, and action requirements
- receive guided, step-by-step assistance through supported Open Source Reference Wallet journeys
- prepare a supported action, including the inputs and expected consequences, for user review
- inspect a reviewable action summary before it is submitted to the existing approval/signing flow
- approve or reject the prepared action explicitly through the wallet's existing human-controlled boundary
- recover safely from missing information, stale state, denied approval, unsupported requests, or Wallet Gateway errors

The first release must not:

- sign autonomously or hold, derive, export, or manage user keys
- submit or execute a binding action without explicit human approval
- call ledger or signing endpoints by bypassing the Wallet Gateway or established dApp SDK route
- introduce custody, ledger, settlement, token, or authorization primitives
- reimplement SV governance
- revive, extend, or depend on deprecated Validator Wallet work
- claim support for a workflow, endpoint, or package interface until it is demonstrated against the fork and the applicable canonical baseline tests

The intended outcome is a cloneable forked reference implementation that shows wallet providers and dApp developers how an agent can improve discoverability and task completion while preserving Canton authorization, Wallet Gateway, and signing boundaries. It will document its canonical baseline and practical upstream-tracking policy without making upstream inclusion a delivery condition.

### 2. Implementation Mechanics

Unlockit will fork the Open Source Reference Wallet repository and add the Agentic UX in that fork. The fork will reuse the canonical repository's application structure, dApp SDK integration, Wallet Gateway boundary, existing approval/signing components, and test harness as its baseline. Exact package names, interfaces, and the baseline revision will be confirmed at implementation start and recorded with the delivered code. Relevant upstream releases and interfaces will be tracked where practical, but no merge or acceptance into the canonical repository is required.

The implementation is organized around four responsibilities:

- **Context and explanation:** expose only the wallet and workflow context the user is permitted to see, and explain available actions and required inputs.
- **Journey guidance:** help the user navigate existing Open Source Reference Wallet screens and supported dApp journeys without inventing authority or changing contract semantics.
- **Action preparation:** construct a non-binding, reviewable representation of an existing supported wallet action.
- **Approval and execution handoff:** pass the prepared action to the existing Wallet Gateway and approval/signing route, requiring explicit human approval before binding execution.

The agent is an interaction and presentation layer. Existing wallet contracts, party authority, dApp SDK contracts, Wallet Gateway behavior, approval policy, signing mechanism, and ledger outcomes remain authoritative.

#### Open Source Reference Wallet

The forked reference implementation will use the canonical wallet and dApp SDK contracts as its compatibility baseline. A small client-side domain adapter may normalize permitted read context and prepared-action metadata for the agent, but it will not create a competing contract model or signing API. Fork-specific behavior will be identified as such and will not be represented as canonical support.

The adapter will:

- identify the current Open Source Reference Wallet context and supported action types
- preserve identifiers, amounts, parties, assets, recipients, and other fields supplied by the existing wallet route
- label data as current, unavailable, stale, or requiring user confirmation
- produce a deterministic review model for an action already supported by the wallet
- reject unsupported or ambiguous requests instead of fabricating an action

The adapter will not authorize, sign, submit, settle, or mutate Canton state.

The wallet retrieves state through its existing ledger and wallet interfaces and constructs purpose-specific context for each model request. Browser storage remains controlled by the wallet implementation. The external LLM and any optional aggregation service are not granted browser-storage, key-management, signing-provider, signing, approval, or transaction-submission interfaces. Requests sent outside the wallet contain only the minimized context needed for the selected purpose and never include secrets or raw browser-storage contents.

Model responses may contain streamed explanatory text, follow-up options, and non-binding structured intents. The wallet validates every structured intent against an allowlist and rejects unknown or malformed intents. Supported intents are routed through the wallet's existing review, approval, and signing flows; a model response cannot invoke those flows directly or make an action binding.

The agent may explain an existing approval requirement shown by the Open Source Reference Wallet or Wallet Gateway and may guide a user to the applicable approval step, but it will not implement governance, vote, change governance state, or replace governance-owned interfaces.

Any approval prompt must make the distinction between:

- an agent-generated explanation or draft
- a wallet action prepared for review
- the user's explicit approval
- the canonical Wallet Gateway and signing/execution result

Recurring transfers, schedules, subscriptions, and other future financial obligations are out of scope unless the current wallet already exposes a supported journey and the implementation merely explains or guides that journey without adding new semantics. The project will not introduce scheduling, accrual, payment-stream, or settlement primitives.

This proposal delivers the Agentic UX in Unlockit's fork of the **Open Source Reference Wallet described in the approved Open Source Reference Wallet proposal**. The canonical [wallet repository](https://github.com/canton-network/wallet) supplies the baseline and compatibility target; it is not the delivery repository for this proposal.

The fork implementation will be grounded in canonical and fork repository evidence, including as applicable:

- `examples/portfolio/` for the existing Open Source Reference Wallet and its user journeys
- the repository's dApp SDK packages and examples for supported wallet-to-dApp interaction
- Wallet Gateway clients, routes, and configuration used by the Open Source Reference Wallet
- existing approval and signing components, which remain the only route to binding execution
- unit, component, integration, and end-to-end tests already covering these surfaces

The exact file-level inventory will be included in the release documentation and milestone evidence. It will distinguish existing code from new code and will not describe unverified implementation status as complete.

The agent may use a configured model or deterministic, non-model local interaction logic, but model selection is an implementation decision subject to privacy, reproducibility, and operational review. The baseline behavior must remain understandable and testable without granting the model authority. Sensitive context must be minimized and must follow the wallet's existing visibility and user-consent boundaries.

For the browser extension, the language model and model weights run outside the extension. The forked extension hosts only a lightweight chat, presentation, and orchestration layer: streamed rendering, conversation state, context selection, structured-intent validation, and handoff to existing wallet flows. Inference is reached either through an LLM SDK that calls an external service or, optionally, through a single Agentic Wallet API responsible for prompt orchestration, redaction, provider selection, enforceable request and provider limits, free-versus-paid policy, and response validation. That API is not a wallet: it cannot store keys, sign, approve, or submit transactions. Unlockit will define modular packaging within the fork through a separate folder or package and a build-time option or runtime configuration toggle. Upstream feedback may inform that design, but canonical repository maintainers do not need to select or accept the fork's packaging structure. Every packaging option must preserve fallback to the standard wallet UX when agentic functionality is disabled or unavailable, including when a service limit, timeout, or validation failure occurs.

#### Illustrative Execution Flows

**Open Source Reference Wallet discovery and explanation**

1. The user opens the existing Open Source Reference Wallet and asks what is available.
2. The agent reads permitted current Open Source Reference Wallet context through existing application state and supported SDK/API reads.
3. The agent explains available assets, relevant status, and supported next actions, distinguishing observed facts from guidance.
4. The user selects a supported journey or continues through the existing UI.

**Prepare an action for review**

1. The user asks for help with a supported action exposed by the Open Source Reference Wallet.
2. The agent asks for missing inputs and validates them against the existing UI and SDK constraints.
3. The agent prepares a non-binding action representation using the existing action route.
4. The UI presents the recipient, asset, amount, party/account context, fees or other applicable fields, and a clear explanation of what will happen.
5. The user edits, rejects, or explicitly approves the prepared action.
6. Only after explicit approval does the existing Wallet Gateway and approval/signing route process the binding request.
7. The UI reports the resulting status from the canonical route, including rejection, cancellation, timeout, or failure.

**dApp-guided journey**

1. A supported dApp requests a wallet interaction through the existing dApp SDK boundary.
2. The agent explains the request in user terms and identifies the relevant Open Source Reference Wallet action.
3. The agent may prepare a reviewable response or transaction request using the SDK's existing shape.
4. The user reviews and explicitly approves or rejects it.
5. The Wallet Gateway and existing signing boundary remain responsible for authorization and execution.

The agent cannot turn a read-only request into a binding action, cannot approve its own preparation, and cannot retry a rejected binding action without a new explicit user decision.

### 3. Architectural Alignment

Open Source Reference Wallet Agentic Extension is application-layer public infrastructure delivered in Unlockit's fork of the Open Source Reference Wallet described in the approved Open Source Reference Wallet proposal. The canonical wallet remains the architecture and compatibility baseline. The fork preserves multi-party authorization, privacy-aware visibility, explicit party authority, dApp SDK boundaries, Wallet Gateway mediation, and the baseline approval/signing behavior.

The architecture separates:

- Open Source Reference Wallet reads and permitted context
- agent explanation and guidance
- non-binding action preparation
- explicit user approval
- Wallet Gateway authorization and signing
- ledger and settlement outcomes already provided by existing Canton infrastructure

The agent does not create authority. It can only present actions already available through the fork's baseline-compatible wallet integration and hand an approved action to the existing Wallet Gateway and signing route. Compatibility claims will be made only for interfaces demonstrated by fork and applicable canonical repository tests.

#### Architectural Views

The architectural views are maintained as PlantUML sources under [`proposals/assets/puml/`](assets/puml/) and describe the Open Source Reference Wallet architecture implemented in the fork without implying new protocol or signing infrastructure:

##### System Context

The system context depicts the Open Source Reference Wallet architecture as implemented in Unlockit's fork. It shows the baseline Wallet UI and new Agentic UX UI as parts of the fork, while dApp SDK and Wallet Gateway remain external dependencies compatible with the canonical interfaces. The context also shows the LLM SDK and External LLM Service, Supported dApps, Canton services and ledger, and the end user. The diagram shows the direct LLM SDK/service deployment; an optional Agentic Wallet API may replace that depicted external model path as a deployment variant without changing the wallet boundary or gaining wallet authority. The Agentic UX UI receives purpose-specific context selected by the wallet, uses the external inference path only for explanation, follow-up options, and non-binding structured intents, validates those intents, and hands supported intents to existing wallet review flows. Approval, signing, and transaction submission remain existing human-controlled wallet boundaries; neither the model path nor the Agentic UX UI can approve, sign, or execute.

![System Context Diagram](assets/img/open-source-reference-wallet-agentic-system-context.svg) ([PlantUML source](assets/puml/open-source-reference-wallet-agentic-system-context.puml))

###### System Context Box Catalog

| Box | Role | Relationship to the proposal | Status or authority boundary |
| --- | --- | --- | --- |
| End Users | Inspect wallet state and approve or reject actions | Use the Open Source Reference Wallet and agentic UX | Sole source of explicit human approval |
| Open Source Reference Wallet fork | Unlockit's fork of the canonical Open Source Reference Wallet, containing the baseline Wallet UI and Agentic UX UI | Delivers the existing journeys and Agentic UX while targeting canonical interface compatibility | Approval and signing remain a human-controlled boundary inside the Wallet UI |
| dApp SDK | External SDK boundary for supported dApp wallet interaction | Supplies and receives supported dApp requests for the Wallet UI and Agentic UX UI | Existing SDK contracts and tests remain authoritative |
| Wallet Gateway | External wallet mediation and authorization route | Receives supported requests through the established dApp SDK and wallet route | Must not be bypassed or replaced |
| LLM SDK | External library boundary for model interaction | Connects the Agentic UX UI to the External LLM Service; an optional Agentic Wallet API may aggregate this external path | Has no browser-storage, key-management, signing-provider, signing, approval, or transaction-submission interface |
| External LLM Service | Configured external model service | Returns streamed explanation, follow-up options, and non-binding structured intents through the external model path | Cannot access wallet storage, approve, sign, submit, or execute |
| Canton services and ledger | Execute existing authorized Canton operations | Receive effects through the Wallet Gateway | No new primitive is introduced |
| Supported dApps | Request supported wallet interactions | Integrate through the external dApp SDK | Adoption and compatibility require demonstrated interfaces |

##### Container Diagram

The container view is scoped inside the Open Source Reference Wallet architecture implemented in Unlockit's fork and contains exactly two containers: the baseline **Wallet UI**, shown in gray, and the new/touched **Agentic UX UI**, shown in blue. The Agentic UX UI is a lightweight chat, presentation, and orchestration layer for streamed rendering, conversation state, context selection, structured-intent validation, and handoff; it does not contain model inference or model weights. The dApp SDK, Wallet Gateway, LLM SDK, External LLM Service, Supported dApps, and Canton services are external systems or libraries shown outside the system boundary. The diagram shows the direct LLM SDK/service deployment; an optional Agentic Wallet API can replace that external model path as a deployment variant. Approval, signing, and transaction submission remain existing human-controlled boundaries within the Wallet UI; the external model path and Agentic UX UI cannot approve, sign, submit, or execute.

![Container Diagram](assets/img/open-source-reference-wallet-agentic-container.svg) ([PlantUML source](assets/puml/open-source-reference-wallet-agentic-container.puml))

##### Browser Extension Mockup

The [browser-extension agentic mockup](assets/mockups/browser-extension/index.html) is a static companion to these architectural views. It derives its shell, network and party concepts, and approval-shaped illustration from the current canonical Canton Wallet extension, while clearly separating proposed agentic chat and non-binding preparation from the existing human-controlled Wallet Gateway review, approval, signing, and execution boundary. Its [README](assets/mockups/browser-extension/README.md) maps reused and proposed elements to exact upstream paths and revision evidence.

###### Container Responsibility Catalog

The catalog uses the same box names as the [Container Diagram](assets/puml/open-source-reference-wallet-agentic-container.puml).

| Box | Responsibility | Dependencies or outputs | Explicit boundary |
| --- | --- | --- | --- |
| End User | Uses wallet journeys and explicitly approves or rejects prepared actions | Wallet UI and Agentic UX UI | Sole source of explicit approval |
| Wallet UI | Displays balances, assets, history, supported actions, and review screens | Existing wallet repository and APIs; dApp SDK; Wallet Gateway | Existing surface; approval and signing remain human-controlled |
| Agentic UX UI | Renders streamed chat, manages conversation state, selects purpose-specific context, validates structured intents, and hands supported intents to wallet review | Wallet UI; dApp SDK; LLM SDK or optional Agentic Wallet API | Contains no model inference or model weights; cannot access keys, approve, sign, submit, or execute |
| dApp SDK | Provides the external SDK boundary for supported dApp wallet interaction | Wallet UI, Agentic UX UI, Wallet Gateway, Supported dApps | Existing SDK contracts remain authoritative |
| Wallet Gateway | Mediates and authorizes supported wallet requests | dApp SDK, Wallet UI, Canton services and ledger | Must not be bypassed or replaced |
| LLM SDK | External library boundary used for model requests | Agentic UX UI and External LLM Service | Provides no wallet authority |
| External LLM Service | Provides configured model responses for explanation and guidance | LLM SDK | Cannot approve, sign, or execute |
| Canton Services and Ledger | Process authorized operations and report outcomes | Wallet Gateway | No new ledger or settlement primitive |
| Supported dApps | Request supported wallet interactions through the dApp SDK | dApp SDK | No direct agent or signing route |

### 4. Backward Compatibility

No protocol-level backward compatibility impact is expected. The proposal adds an application-layer capability in Unlockit's fork and does not change Canton protocol behavior, ledger models, custody, settlement, governance, or signing primitives. The canonical Open Source Reference Wallet remains the baseline and compatibility target rather than a repository modified by this grant.

Baseline Open Source Reference Wallet journeys must remain usable in the fork without the agent. Existing dApp SDK and Wallet Gateway integrations remain the compatibility boundary. The agent will be feature-gated where appropriate, will fail closed for unsupported requests, and will document any UI or configuration changes. Any unavoidable fork interface change will include migration and rollback guidance and will be validated against fork tests and applicable canonical tests. The fork will track relevant upstream releases and interfaces where practical, with versioned compatibility records for any divergence.

---

## Milestones and Deliverables

Delivery occurs in Unlockit's Open Source Reference Wallet fork. Upstream deliverables remain dependencies for timing and compatibility where the fork relies on their interfaces, and work may proceed in parallel where those interfaces are stable. Fork milestone acceptance does not require an upstream merge, canonical maintainer acceptance, validator-stack uptake, or release from another repository.

### Milestone 1: Agentic UX for the Splice Portfolio / Open Source Reference Wallet UI

- **Estimated Delivery:** Within six weeks of the later of grant acceptance and the required upstream Open Source Reference Wallet UI deliverables becoming integration-ready.
- **Focus:** Implement the bounded Agentic UX in Unlockit's fork, based on the Splice Portfolio / Open Source Reference Wallet UI and covering its supported Portfolio journeys.
- **Dependencies and compatibility path:** Requires documented and testable Portfolio UI, CIP-0056, CIP-0103, Wallet Gateway, review, and action-schema surfaces. The fork may demonstrate compatibility with the validator-stack delivery path used by the Open Source Reference Wallet, but it neither claims nor requires downstream validator-stack inclusion. Upstream merge, maintainer acceptance, validator-stack packaging, and canonical repository release are not acceptance criteria.
- **Deliverables / Value Metrics and Acceptance Criteria:**
  - repository evidence inventory mapping the fork to the integration-ready canonical wallet surfaces
  - purpose-specific context adapter and guided flows for permitted portfolio state and supported actions
  - reviewable, non-binding preparation for supported wallet actions, with allowlisted structured intents
  - explanation, approval, rejection, cancellation, stale-state, unsupported-request, and Wallet Gateway error paths
  - integration or sandbox evidence using the wallet project's available test setup
  - public documentation distinguishing the canonical baseline from the Agentic UX implemented and released in the fork

### Milestone 2: Agentic UX for the Open Source Reference Wallet Browser Extension

- **Estimated Delivery:** Within six weeks after both Milestone 1 is accepted and the available upstream browser-extension surface is documented and testable, measured from whichever event occurs later.
- **Focus:** Implement the browser-extension Agentic UX in Unlockit's fork using the available upstream extension surface and connect it to the Portfolio UI and existing wallet flows. This milestone includes chat and orchestration in the fork only, not model inference or model weights.
- **Dependencies and fallback:** Requires documented, testable extension hooks for presentation, context selection, party-management flows, the wallet-controlled browser-storage and key boundary, supported browsers, and Portfolio connectivity. The fork will use modular packaging, such as a separate folder or package with a build-time option or runtime configuration toggle; upstream feedback may inform this design without controlling fork acceptance. If inference is unavailable or disabled, the standard wallet UX remains functional; unavailable upstream interfaces are handled in the fork or explicitly replanned rather than bypassed.
- **Deliverables / Value Metrics and Acceptance Criteria:**
  - streamed rendering, conversation state, purpose-specific context selection, structured-intent validation, and handoff in the extension
  - external inference through an LLM SDK/service or optional Agentic Wallet API, with no model weights or inference runtime bundled into the extension
  - non-binding preparation handed to existing review, approval, and signing flows
  - browser-extension integration tests showing that the model path cannot access raw storage or keys and cannot approve, sign, submit, or execute
  - documentation of fork integration assumptions, modular packaging, configuration, and compatibility with the available upstream extension surface

### Milestone 3: Security Hardening, Documentation, and Release Readiness

- **Estimated Delivery:** Within four weeks of Milestone 2 acceptance.
- **Focus:** Harden and document the fork's UI and extension integrations for a reproducible open-source release from Unlockit's fork.
- **Dependencies and fallback:** Requires the accepted Milestone 2 fork baseline. Provider-specific functionality that is not ready remains optional and documented rather than becoming a release blocker for the standard wallet UX. Release does not depend on canonical repository publication or downstream inclusion.
- **Deliverables / Value Metrics and Acceptance Criteria:**
  - threat model covering prompt/context injection, data exposure, malformed intents, stale state, provider failure, and attempted authority-boundary bypass
  - documented redaction and context-minimization policy, inspectable request-context tooling, provider configuration, and response validation
  - failure handling for disabled, unavailable, rate-limited, malformed, or rejected model responses, with standard-wallet fallback and rollback guidance
  - unit, component, integration, and end-to-end tests for the context, intent, approval, signing, and submission boundaries
  - fork ownership and maintenance handoff, upstream compatibility record, setup and test instructions, fork release notes, limitations, and rollback procedure
  - documentation for free-tier, bring-your-own-key (BYOK), and managed-service configuration options without promising a final commercial model

External adoption is an outcome of the aligned reference implementation, not a separately funded milestone in this proposal. Any adoption-linked funding or evidence requirement requires a later committee-approved revision.
---

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- deliverables completed as specified for each milestone
- a working Agentic UX implemented and released in Unlockit's Open Source Reference Wallet fork
- accurate explanation of supported actions and current permitted context
- reviewable non-binding preparation for supported Open Source Reference Wallet and dApp SDK journeys
- explicit human approval before any binding Wallet Gateway/signing request
- no autonomous signing, custody, ledger, settlement, SV governance, or deprecated Validator Wallet work
- documentation sufficient for another team to build, run, inspect, and extend the forked reference implementation
- compatibility evidence against the documented canonical Open Source Reference Wallet baseline, without requiring upstream merge, maintainer acceptance, validator-stack uptake, or canonical release

Project validation:

- **Working implementation.** Unlockit's fork runs with the Agentic UX enabled and retains the standard Open Source Reference Wallet UX when it is disabled.
- **Data boundary.** LLM and optional Agentic Wallet API requests contain no secrets or raw browser-storage contents; sent context is minimized, purpose-specific, and inspectable.
- **Intent validation.** Unknown or malformed structured intents are rejected, while supported intents are validated against an allowlist before entering wallet review.
- **Boundary preservation.** Tests demonstrate that agent output alone cannot approve, sign, submit, or execute a binding operation and that every binding operation uses the existing review, approval, Wallet Gateway, and signing route.
- **Availability and fallback.** The standard wallet remains functional when model access is disabled, unavailable, rate-limited, or returns an invalid response.
- **Supported journeys.** Forked Open Source Reference Wallet and dApp SDK flows are demonstrated only for action types present in the documented canonical baseline or explicitly identified as fork-specific.
- **Passing test suite.** Relevant fork unit, component, integration, sandbox, and end-to-end tests pass, including new tests for approval, rejection, stale state, errors, and unsupported requests.
- **Open-source release.** Fork source, setup instructions, test commands, compatibility record, and limitations are public and reproducible; publication in the canonical repository is not required.
- **Security and privacy.** Context access, prompt handling, data minimization, and fail-closed behavior are documented and reviewed.
- **External reuse.** Any later adoption or reuse claim requires documented evidence; it is not an acceptance gate for these three implementation milestones.

---

## Funding

**Base Funding Request:** Open decision; amounts must be recalculated against the narrowed scope before approval.

**Adoption-Linked Additional Funding:** Not requested in this draft; any future request requires a committee-approved revision.

**Total Funding Limit:** TBD for the three implementation milestones.

The funding request is intentionally left open because this proposal narrows the scope to an Agentic UX delivered in an Open Source Reference Wallet fork and its baseline-compatible integration boundaries, while excluding governance, recurrence, custody, ledger, settlement, and deprecated Validator Wallet work. The committee should approve a recalculated budget against the milestones above before submission or acceptance. Any amount shown in a later revision must identify engineering, security/privacy review, documentation, and external adoption components separately.

### Payment Breakdown by Milestone

- Milestone 1 _(Agentic UX for the Splice Portfolio / Open Source Reference Wallet UI)_: TBD
- Milestone 2 _(Agentic UX for the Open Source Reference Wallet Browser Extension)_: TBD
- Milestone 3 _(Security Hardening, Documentation, and Release Readiness)_: TBD

### Timeline Accountability

Each delivery window begins from the later dependency or acceptance event stated for that milestone. Milestone 1 is due within six weeks of the later of grant acceptance and required upstream UI integration readiness; Milestone 2 is due within six weeks after both Milestone 1 acceptance and the available upstream extension surface becoming documented and testable, measured from whichever event occurs later; Milestone 3 is due within four weeks of Milestone 2 acceptance. Acceptance evidence and return of unearned funds should be agreed with the Foundation and Tech & Ops Committee when amounts are set. Committee-requested scope changes and material Wallet Gateway, dApp SDK, or relevant upstream interface changes may require explicit milestone replanning. Upstream maintainer acceptance and validator-stack release timing are not fork acceptance dependencies.

### Volatility Stipulation

The grant is denominated in fixed Canton Coin and Unlockit assumes the risk of ordinary price volatility. The fork implementation follows relevant baseline interface dependencies, and each milestone starts from its stated later-of acceptance or integration-readiness event. If Committee-requested scope changes or material Wallet Gateway, dApp SDK, or relevant upstream interface changes extend the planned implementation timeline, the remaining unearned milestones may be renegotiated to account for material USD/CC price volatility. Canonical maintainer acceptance is not required.

Any treatment of material CC volatility must be prospective, transparent, and approved through the applicable Foundation or Tech & Ops Committee process. It does not create an automatic top-up, alter an earned milestone, or convert external adoption into a funding entitlement. Adoption-linked funding, if later proposed, requires a committee-approved revision with its own terms and evidence requirements.

### Funding Locking

Unlockit will retain at least 25% of the funding received for Milestones 1-3 through the full grant period. Unlockit may retain more than this minimum amount. This is a funding-retention commitment, not escrow, third-party custody, or on-ledger locking.

For this commitment, the grant period runs from approval/start through Milestone 3 closure; grant closure follows Milestone 3 acceptance. If adoption-linked funding is later approved through a committee-approved revision, Unlockit will retain at least 50% of that adoption-linked funding for one additional year after grant closure, preserving the longer retention treatment without treating it as part of the current three-milestone request.

### Cross-Proposal Adoption Stacking

No cross-proposal adoption rule is proposed in this draft. The fork uses the approved wallet proposal as reference work and must not claim that proposal's deliverables, funding, adoption evidence, ownership, or maintainer approvals as its own.

---

## Co-Marketing

Subject to Foundation agreement, Unlockit will support:

- a coordinated announcement describing the forked agentic reference UX and its explicit human approval boundary
- an architecture article showing the fork, canonical compatibility baseline, dApp SDK, Wallet Gateway, preparation, approval, and signing responsibilities
- a recorded technical walkthrough of discovery, guided action preparation, review, approval, rejection, and recovery in the fork
- a clone-and-run developer tutorial using the fork's `examples/portfolio/` implementation
- publication of fork test evidence, upstream compatibility records, limitations, and integration guidance for wallet providers and dApp developers

Commercial product marketing and customer-specific integrations remain outside grant scope.

---

## Motivation

The canonical Canton wallet repository already provides an open-source Open Source Reference Wallet, dApp SDK integration, Wallet Gateway, and approval/signing boundaries. Those building blocks are valuable, but users and dApp developers still need to understand which action is available, what information it requires, and what will happen before they reach the approval step.

An agentic UX can reduce this friction without changing the security model. Unlockit's fork can make existing capabilities discoverable, guide users through supported journeys, and turn a natural-language request into a transparent draft for review while preserving the canonical wallet as its compatibility baseline. The forked reference implementation gives the ecosystem a concrete example of this experience while keeping authorization and signing explicit and inspectable.

The common-good value is the boundary discipline: the agent is useful before approval and powerless to bind an action without the user and the existing wallet route.

---

## Rationale

**Why implement in a fork.** The canonical Open Source Reference Wallet, dApp SDK, Wallet Gateway, approval routes, and tests provide the correct baseline, while a fork gives Unlockit a clear implementation and release boundary without depending on upstream merge or acceptance. Tracking relevant upstream releases and interfaces where practical keeps the result useful to teams studying or adapting the canonical reference implementation.

**Why preparation rather than autonomy.** Users need assistance with complexity, but Canton actions remain authorization-sensitive. A reviewable draft provides convenience while preserving explicit human responsibility for binding execution.

**Why this is shared infrastructure.** Wallet providers and dApp teams can reuse the fork's interaction patterns, action catalog, context boundaries, review components, and tests rather than independently designing an agent that may accidentally bypass the established Wallet Gateway and signing path.

**Why exclude new primitives.** Custody, ledger, settlement, token, governance, and signing primitives have independent ownership and security implications. They are not required to demonstrate the proposed UX and would make the proposal's public-good boundary less clear.

**Why adoption evidence.** Independent teams using or adapting the reference flows is stronger evidence of ecosystem value than model demos or stated interest. The exact adoption target and funding remain open until the implementation budget is recalculated.

---

## Maintenance

Unlockit will maintain the forked reference implementation during the agreed grant period and will document fork ownership, issue handling, security disclosure, releases, and practical tracking of relevant upstream changes. Post-grant duration, staffing, response expectations, and funding remain open decisions. Maintenance will not imply a commitment to operate hosted agent services, maintain customer-specific integrations, or secure acceptance into the canonical repository.

---

## Governance and Open Decisions

David Richards of Digital Asset is the proposal champion. Material scope, milestone, funding, licensing, model, privacy, or integration changes must follow the applicable Development Fund governance process. Technical decisions and interface evidence will be recorded publicly. Unlockit controls delivery in its fork. Any optional future contribution offered upstream remains separate from grant acceptance and subject to the destination repository's normal review.

Open decisions before submission:

- responsible fork maintainers
- final Unlockit fork repository location and release plan
- model/provider policy, if an LLM is used, and supported local/deterministic fallback
- security and privacy review scope
- total funding, CC amounts, percentages, dates, and adoption terms
- post-grant maintenance expectations
- exact fork and canonical-baseline paths, revisions, and test commands to be cited in the final release record

---

## Related Projects and Standards

- [Canonical Open Source Reference Wallet repository](https://github.com/canton-network/wallet), especially `examples/portfolio/`, the dApp SDK, Wallet Gateway integration, approval/signing boundaries, and repository tests. Unlockit will fork this repository and use it as the baseline and compatibility target; the grant delivers and releases the Agentic UX from the fork, not from the canonical repository.
- [CIP-0056 Token Standard](https://github.com/canton-foundation/cips/blob/main/cip-0056/cip-0056.md). The agent may explain supported asset actions exposed by the current wallet, but does not implement a token or settlement primitive.
- [CIP-0103 dApp Standard](https://github.com/canton-foundation/cips/blob/main/cip-0103/cip-0103.md). dApp interactions remain on the existing dApp SDK boundary and require explicit human approval before binding execution.
- [Splice](https://github.com/canton-network/splice) and its Wallet Gateway-related work. The proposal composes with current interfaces only and does not reimplement SV governance or deprecated Validator Wallet work.
- [Wallet Gateway Reference Implementation PR #109](https://github.com/canton-foundation/canton-dev-fund/pull/109/changes). It is an integration substrate and dependency only. This proposal neither claims nor changes that project's milestones, funding, ownership, acceptance criteria, custody, authorization, or signing responsibilities.
- The [approved Open Source Reference Wallet proposal](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-03-DA-proposal-open-source-reference-wallet.md) and existing Wallet Gateway Development Fund proposals are dependency and reference work. This proposal does not claim their milestones, funding, ownership, delivery, acceptance, or adoption evidence; it funds only the Agentic UX and tests delivered in Unlockit's fork.

Where adjacent work changes an interface, the fork will validate the version actually used and update its upstream compatibility record rather than assuming support. Optional upstream feedback or contribution activity does not alter the fork's acceptance boundary.

---

## Risks

- **Autonomy confusion:** Users may mistake generated guidance for authorization. The UI must label drafts, require explicit approval, and test that the agent cannot cross the signing boundary.
- **Prompt or context injection:** Untrusted wallet or dApp content may influence explanations. Context must be minimized, treated as data, and tested against injection and malformed inputs.
- **Stale state:** A prepared action may no longer reflect current Open Source Reference Wallet state. The review route must revalidate or reject stale drafts before approval.
- **Unsupported actions:** Natural-language requests may exceed the wallet's supported action catalog. The agent must explain the limitation and fail closed.
- **Privacy:** Open Source Reference Wallet and party context may be sensitive. The implementation must follow existing visibility and consent boundaries and document any external model processing.
- **Gateway dependency:** Wallet Gateway or dApp SDK changes may affect the integration. Compatibility claims require versioned tests and explicit dependency tracking.
- **Fork divergence:** Relevant upstream interfaces or security fixes may change after the recorded baseline. The fork will document its baseline, track relevant upstream releases where practical, maintain a compatibility record, and identify any divergence without implying canonical support.
- **Scope expansion:** Autonomous execution, custody, governance, settlement, and new wallet primitives could turn this into a different project. They remain explicitly out of scope.
- **Adoption evidence:** Independent adoption is outside the proposer’s control. The Foundation should agree acceptable equivalent evidence before adoption-linked funding is included.
- **Maintenance:** Model providers, security expectations, and wallet interfaces may change. The release must document supported versions, fallback behavior, and ownership.
- **Funding and volatility:** Funding amounts, dates, and adoption terms remain open and require recalculation before approval.
