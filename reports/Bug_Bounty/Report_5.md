# Edit Margin: After "Max", Pressing Enter Withdraws the Max Amount While the Screen Shows the Smaller Amount the User Typed, Leaving the Position About 1% From Liquidation

> **Anonymized write-up.** This report was submitted to a private bug bounty program for a perpetuals DEX. The project, the chain, commit hashes, contract and account addresses, transaction hashes, links, the reward and the PoC files are removed. Components, hooks and contracts have generic names. The root cause, code flow, measured numbers and test results are kept as in the original report.

| Field | Value |
| --- | --- |
| Type | Web Application (trading UI of a perpetuals DEX) |
| Impact | Wallet interaction modification resulting in financial loss |
| Severity | Medium |
| Status | Paid |
| Year | 2026 |

## Brief/Intro

In the **"Edit margin"** window of the app, the Enter key submits a request built from an **old render** of the form, so the wallet request that Enter sends is not the one on the screen.

The most harmful case is the **"Max"** button. A user clicks Max to see how much margin can be withdrawn, selects the field and types a smaller amount, for example 1,000 USDC. The screen then shows "Withdraw 1000", "Receive 1,000.00 USDC" and a safe liquidation price. When the user presses Enter, the app builds and sends a withdrawal of the **Max** amount.

The wallet cannot show the difference: in Express mode (the default) it shows only a digest, in One-Click mode it shows nothing, and in classic mode it shows a "Multicall" with an ETH fee.

I reproduced the whole path with the production code and the live contracts. On a mainnet fork with the keepers' real oracle reports, a $20,000 2x ETH long had its margin cut from 9,992 USDC to **298 USDC** instead of to 8,992 USDC. Its liquidation price moved to **$2,344.23, only 0.93% under the mark price**, while the screen had shown $1,315.81. ETH fell 0.97% in the next 10.2 minutes, and the live liquidation keeper liquidated the position with its real report. With the amount shown on screen, the same report leaves the position open.

## Vulnerability Details

### Production version

The app code references are to the commit that the production site served. I pinned it with the `…-build-id` meta tag, which the build fills with the Unix time of the HEAD commit followed by `000`. That time matched the head of `master` exactly.

I built the PoC on the previous release commit and ran the component test again on the live one: 10/10 passed, every decoded order and screen was the same, and the classic transactions replayed on the fork were byte-identical. The files involved did not change between the two commits. The Enter handler was added in early 2024 and reshaped twice since then; its dependency list has never contained the submit function. `react-use` is pinned to `17.3.1`.

### Where this is in the app

1. Open the trade page with an open position.
2. In the positions list, open "Edit margin" for the position and choose the "Withdraw" tab.
3. Click "Max". The field shows the maximum, for example `9694.04`, and the liquidation price row shows the result, for example `$1,197.51 → $2,344.23`.
4. Select the field (Ctrl+A) and type `1000`. The window now shows "Withdraw 1000", "Receive 1,000.00 USDC ($999.83)" and "Liquidation price $1,197.51 → $1,315.81".
5. Press Enter. The app sends a withdrawal of **9,694.04 USDC**.

A mouse click on the "Withdraw" button at step 5 sends 1,000 USDC, as shown.

### Root cause

The window registers Enter with `react-use`'s `useKey`, and the dependency list does not contain the function the handler calls:

```tsx
// components/MarginEditor/MarginEditor.tsx
useKey(
  "Enter",
  () => {
    if (isVisible && !submitButtonState.disabled) {
      submitButtonRef.current?.scrollIntoView({ behavior: "smooth", block: "end" });
      submitButtonState.onSubmit();
    }
  },
  {},
  [isVisible, submitButtonState.disabled]
);
```

In `react-use` 17.3.1, `useKey` wraps the handler in `useMemo(handler, deps)`. The handler, and the `submitButtonState` it closes over, is therefore rebuilt only when `isVisible` or `disabled` changes.

`useMarginEditorButtonState` builds `batchParams` (the order) from the field on every render. It returns a new `onSubmit` on every render, and that `onSubmit` sends the `batchParams` of its own render. `disabled` is true only while validation reports an error.

Step by step:

1. The empty form has the button off ("Enter an amount").
2. Clicking Max fills the field with the maximum. Validation passes and `disabled` turns `false`. `useMemo` builds a new Enter handler, which keeps the `onSubmit` of this render: **an order for the Max amount**.
3. Selecting the field and typing `1`, `10`, `100`, `1000` keeps the button on, because every one of these values is valid. `disabled` never changes, so the Enter handler is never rebuilt.
4. Enter calls the old `onSubmit`, which sends the Max order. The button itself uses the current `onSubmit`, so a mouse click is correct.

The same rule explains a second, milder case: typing `5`, `0`, `0` turns the button on at the first key, so Enter sends **5** while the screen shows **500**. By the same rule, a user who clears the field with Backspace after Max and then types a number gets this milder case and not the Max case: the button turns off when the field is empty and on again at the first digit. I did not add a separate test for that sequence.

Other windows in the same app do this correctly. The order editor puts the whole `submitButtonState` in the dependency list, the position-close window calls the submit function through `useLatest`, and the trade box lists its wrapped `onSubmit`.

### What the wallet shows

| Mode | What the app sends | What the wallet shows (MetaMask 13.4.3, measured) |
| --- | --- | --- |
| Express (default) | `eth_signTypedData_v4`, `primaryType: "Digest"`, message `{ digest }`, domain = the protocol's relay router | "Signature request", "Primary type: Digest" and a 32-byte digest. No token, no amount. |
| Classic | `eth_sendTransaction` to `Router.multicall([sendNative, createOrder])` with 0.000535 ETH | "Transaction request", "Estimated changes: You send −0.000535 ETH", "Network fee". No USDC and no 9,694.04. Under advanced details: "Method Multicall" and two raw hex items; the amount exists only as the hex `241cf4fc0` inside a 1,674-character item. |
| One-Click | the subaccount key in the app signs the relay batch | Nothing. The main wallet receives no request. |

In the classic prompt, "Estimated changes" comes from MetaMask's own simulation. The only balance change it shows is the 0.000535 ETH execution fee, because a margin withdrawal only creates an order and moves no USDC at signing time.

### This is not a user racing the form

- The screen is still. In every test the window sat unchanged for 2 seconds before Enter, and waiting longer does not help, because the handler is rebuilt only when the button turns off and on again.
- At that moment the field, the "Receive" row and the liquidation price all show the typed amount. Only the small "Max 9,694.04" label above the field shows the larger number, as it always does.
- The app registers Enter on purpose as a way to submit this window, and clicking Max and then typing a smaller number is a normal way to use a "Max" button.
- The app itself builds the transaction from the old render. The user never sees or approves the Max amount in any wallet mode.

## Impact Details

Selected impact: **"Wallet interaction modification resulting in financial loss"**. (The program paid it as **Medium**.)

The app builds and sends a wallet interaction that differs from the one it displays. The screen says "Withdraw 1000 / Receive 1,000.00 USDC / Liquidation price $1,315.81", and the request withdraws 9,694.04 USDC.

Measured on a mainnet fork with the live contracts and the keepers' real reports:

| | Enter (what the app sent) | Screen / mouse click (what the user meant) |
| --- | --- | --- |
| Withdrawn | 9,694.04 USDC | 1,000.00 USDC |
| Margin left | 297.95 USDC | 8,992.00 USDC |
| Liquidation price (live contracts) | $2,344.23, 0.93% under the mark of $2,366.28 | $1,315.81 |
| Real report 10.2 minutes later, ETH $2,343.41 (−0.97%) | liquidated by the live liquidation handler; 52.07 USDC returned | not liquidatable (`PositionNotLiquidatable`) |
| USDC the user holds at that price | 9,746.11 (position closed) | 9,786.11 if the user also closes at that price; otherwise the position stays open |

- At the same price, the Enter case ends **40.01 USDC poorer** than the control (9,786.1127 − 9,746.1057 before rounding): the 0.20% liquidation fee on the $20,000 position. On top of that the position is closed against the user's will, which realizes a price loss of about $193; in the control the user still holds the position and decides when to close. If the liquidation comes later than the first report under the liquidation price, more of the 297.95 USDC margin is lost.
- The loss grows with the position: the fee alone is 0.20% of the size (about $400 for a $200,000 position), plus the forced close.
- For the liquidation, the price has to move about 1% against the user before the user notices and adds margin back. That move is common: in the 15.7 days before my measurement, ETH fell by at least 0.932% within 15 minutes on 24 separate occasions (about 1.5 per day, on-chain Chainlink ETH/USD). In the fork window itself, another trader's long in the same market was liquidated 9.7 minutes after the withdrawal.
- The distance to liquidation after a Max withdrawal is about 1% at 2x leverage and smaller at higher leverage, because the app's Max is 99% of what the 100x leverage cap allows.
- Every user who opens Edit margin → Withdraw, clicks Max, then types a smaller amount and presses Enter is affected, in every wallet mode, market and collateral token. No third party is needed.

## Proof of Concept (summary)

The PoC had three parts. None of them sent a transaction to the real chain or called the production app or the project's APIs.

### A. What the production app sends (component test, 10/10 passed on both commits)

The test mounts the production `MarginEditor` with all its hooks (validation, Express order params, batch order sender, the EIP-712 signer and the relay sender) in the repository's own Playwright component-test harness. Only the chain and the relay are the repository's mocks. Each test clicks and types like a person (150 ms between keys), waits 2 seconds, and records the screen and the exact wallet request.

| Test | Steps | Screen before submit | Sent |
| --- | --- | --- | --- |
| M express / classic / oneClick | repository fixture ($2,000 long, 1,000 USDC margin): Max, select all, type 100, Enter | "Withdraw 100", "Receive 100.00 USDC", liq. $1,050.00 → $1,110.14 | 969.15 USDC (liq. $1,979.29, 1.04% under $2,000) in all three modes |
| K express / classic (controls) | same, mouse click | same | 100 USDC |
| T express | type 5, 0, 0, Enter | "500" | 5 USDC |
| T express (control) | type 5, 0, 0, mouse click | "500" | 500 USDC |
| F1 classic | fork position: Max (9,694.04), select all, type 1000, Enter | "Withdraw 1000", "Receive 1,000.00 USDC", liq. $1,197.51 → $1,315.81 | 9,694.04 USDC |
| F2 classic (control) | same, mouse click | same | 1,000 USDC |
| F3 express | same as F1, in Express | same | 9,694.04 USDC, `eth_signTypedData_v4` "Digest" |

In the M and K rows, the "before" price of $1,050.00 is the `liquidationPrice` field stored in the fixture position, while the two "after" prices are computed by the window from the amount. This is why the two "after" prices are consistent with each other ($1 of liquidation price per USDC withdrawn) but not with the "before" price.

For F1–F3 the window is given the values of the position that the fork test opens: the live market parameters, the position as the live reader returns it, and the prices of the keeper report that later executes the withdrawal. The app's numbers match the contracts: liquidation price $1,197.51 before (contracts: $1,197.513996) and $2,344.23 after Max (contracts: $2,344.230508).

### B. End effect on the live contracts (mainnet fork, 7/7 passed)

A Foundry project forks the chain and uses the live router, order handler, liquidation handler, order vault, data store and reader. Every keeper step uses a live keeper account and the real oracle report bytes copied from that keeper's own transaction, checked by the live verifier: the open (ETH $2,366.22), the withdrawal (ETH $2,366.28) and the liquidation 10.2 minutes later (ETH $2,343.41, sent by an account that holds the liquidation keeper role).

The user opens a $20,000 2x long with 10,000 USDC through the router. Then the test sends the app's own `eth_sendTransaction` from F1 (Enter) or F2 (click) unchanged.

- `test_0`: writes the state of the fork position (market parameters, the position, the report prices) to a file that the component tests F1–F3 load.
- `test_1`: the Enter transaction withdraws 9,694.04 USDC; liquidation price $2,344.230508 against a mark of $2,366.282240 (0.93%).
- `test_2`: the real report 10.2 minutes later liquidates the position; 52.07 USDC is returned.
- `test_3` (control): the click transaction withdraws 1,000 USDC; liquidation price $1,315.81; the same report reverts with `PositionNotLiquidatable`.
- `test_4`: at the same price the Enter case ends with 9,746.11 USDC and the control, closed by the user, with 9,786.11 USDC: 40.01 USDC (0.20% of the size) more lost.
- `test_5`: two earlier real reports (a real liquidation in this market at $2,347.06, and the lowest of the 76 reports in between, $2,345.10) do not liquidate the position; the first report below $2,344.23 does.
- `test_6`: the routers and handlers hold the controller role, and the keepers hold their roles.

Constructed parts: the user's own USDC and ETH (`deal`), `vm.prank` of the user and of the keeper that sent each report, the fork clock set to each real keeper transaction, and a small stand-in for the chain's system precompiles. No protocol storage is written.

### C. What a real wallet shows (MetaMask 13.4.3)

The exact F3 (`eth_signTypedData_v4`) and F1 (`eth_sendTransaction`) requests were replayed in the official MetaMask extension against a local Anvil fork. The Express prompt shows "Primary type: Digest" and a digest, and the signature MetaMask returns equals the component test's byte for byte. The classic prompt shows "Estimated changes: You send −0.000535 ETH" and, under advanced details, "Method Multicall" with raw hex. I rejected the classic transaction, so nothing was sent.

## Recommendation (as submitted)

Make the Enter handler always call the **current** submit function. Either add `submitButtonState.onSubmit` (or the whole `submitButtonState`, as the order editor does) to the `useKey` dependency list, or call it through `useLatest`, as the position-close window does:

```tsx
const latestOnSubmit = useLatest(submitButtonState.onSubmit);

useKey(
  "Enter",
  () => {
    if (isVisible && !submitButtonState.disabled) latestOnSubmit.current();
  },
  {},
  [isVisible, submitButtonState.disabled]
);
```

## Takeaways

- Keyboard shortcuts are a **second submit path**. Review them as carefully as the main button; they are often memoized and easy to get wrong.
- A stale closure becomes a security bug when the closure builds a transaction. Grep for `useKey`, `useHotkeys`, `useCallback` and `useMemo` around submit handlers, and check that every value that ends up in calldata is in the dependency list.
- The bug only shows when validation **stays on** across edits. "Max, then type a smaller valid number" is a natural input sequence that does exactly that.
- A bug that looks like a UI mismatch becomes a fund loss when the stale value sits next to a liquidation threshold. Measure the end effect on the real contracts, with a same-input control.
