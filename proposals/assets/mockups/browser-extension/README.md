# Canton Wallet browser-extension agentic mockup

Open `index.html` directly in a browser. It is a static proposal artifact with no build step, package dependency, network request, model call, browser-extension API, ledger connection, Wallet Gateway connection, or signing capability.

The mockup targets a 380 x 600 extension popup and supports widths down to the existing shell's 320 px minimum. It demonstrates this local-only flow:

1. load the assistant and stream a wallet-grounded summary;
2. choose **Prepare a transfer**;
3. enter an asset, recipient party, and amount;
4. inspect a non-binding summary and follow-up options;
5. continue to an approval-shaped Wallet Gateway review surface;
6. stop at the human approval and signing boundary.

Mock state is stored in `localStorage` so a submitted transfer draft and its selected summary or approval route survive reload/reopen. In-progress form and chat text are not retained. Use the header menu button to reset the demonstration.

## Upstream basis

Inspected canonical repository: [`canton-network/wallet`](https://github.com/canton-network/wallet) at commit [`93d194359275eb7fbecb3a06673950baaf2cebe4`](https://github.com/canton-network/wallet/tree/93d194359275eb7fbecb3a06673950baaf2cebe4).

The extension identifies itself as **Canton Wallet** and warns that it is under heavy development. This mockup reuses or closely follows these implemented upstream concepts:

- `wallet-gateway/extension/wxt.config.ts`: manifest product name **Canton Wallet**, extension description, and extension packaging context.
- `wallet-gateway/extension/entrypoints/popup/index.html` and `index.ts`: popup entrypoint and its redirect to queued transaction approval before loading the ordinary wallet UI.
- `wallet-gateway/extension/utils/legacy-frontend/index.ts`: origin-scoped network/session shell and standard-wallet fallback behavior.
- `core/wallet-ui-components/src/components/app-layout.ts`: 320 px minimum shell width and 20 px content padding.
- `core/wallet-ui-components/src/components/app-header.ts`: sticky compact header, 24 px Canton mark, centered network pill, 7 px online indicator, menu control, and connected/offline network concept.
- `core/wallet-ui-components/themes/default.css`: system font stack, white surfaces, gray borders and inputs, black primary actions, violet accent (`#7c3aed`), green success state, spacing, radii, and shadows.
- `wallet-gateway/extension/entrypoints/login/login.ts` and `entrypoints/background/store.ts`: current development network label **Local (OAuth IDP)** and explicit network connection state.
- `wallet-gateway/extension/entrypoints/parties/index.ts` and `parties-add/index.ts`: party/account language, primary wallet, signing-provider concept, `CanActAs` authorization, and wallet-kernel signing-provider boundary.
- `wallet-gateway/extension/utils/approval-requests.ts`: persisted queued approvals, badge behavior, transaction ID, and command ID concepts.
- `wallet-gateway/extension/entrypoints/approve/index.ts`: pending transaction lookup, acting-wallet validation, reject, sign, then execute sequence. The upstream popup already redirects queued requests to this dedicated approval route.
- `core/wallet-ui-components/src/components/transaction-detail.ts`: **Activity Details**, pending status, action type, amount, signatories, template, command ID, expandable **Transaction JSON Object**, and separate **Reject** / **Approve** actions.
- `wallet-gateway/extension/tests/e2e/connect-ping.spec.ts`: demonstrated boundary from dApp preparation, through the approval queue and activity details, to explicit user approval and execution.

The Alex wallet and transfer fixture (`alex::canton` to `alice::canton`, 25 CC) are shared with the existing proposal mockup at `../index.html` for reference consistency. They are mock data, not upstream wallet fixtures.

## Proposed agentic additions

These are proposal-only and are not represented as implemented upstream features:

- a wallet assistant hosted in the popup;
- streamed explanatory text;
- a wallet-grounded balance summary;
- conversational follow-up choices and transfer-detail collection;
- non-binding structured transfer preparation;
- loop-back from review to details or summary;
- persisted conversation/draft route state for the demonstration;
- the `380 x 600` primary popup presentation size;
- the handoff button from an agent-prepared draft to the existing approval-shaped route.

The upstream repository does not currently provide an agentic chat, model integration, transfer assistant, complete activity history, production network configuration, generic message signing, or a documented fixed popup size. The upstream extension is a WXT/TypeScript/Lit implementation; this proposal artifact intentionally uses only HTML, CSS, and JavaScript.

## Authority boundary

The assistant prepares only. The mock approval page is included to show where agentic behavior ends and existing wallet authority begins. Its **Reject** and **Approve** buttons display an explanatory message and never reject, approve, sign, submit, execute, mutate balances, or contact a service.

In the current upstream implementation, approval loads and decodes a pending transaction, resolves an acting wallet and its authorization, and only then exposes explicit Reject and Approve actions. Approval invokes signing, and a signed transaction can then be executed. The proposed assistant must not invoke any of those operations itself.
