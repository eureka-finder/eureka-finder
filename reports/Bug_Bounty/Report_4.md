# Stablecoin Pools: After the "Convert and Create Order" Swap, the Trade Box Sends a Larger Order Than the User Confirmed, Without Asking Again

> **Anonymized write-up.** This report was submitted to a private bug bounty program for a perpetuals DEX. The project, the pool stablecoin, the markets, the chain, commit hashes, build ids, addresses, links, the reward and the PoC files are removed. The pool stablecoin is called `pUSD` and the market `ALT/USD`; source files, hooks and contracts have generic names. The root cause, code flow, measured numbers and test results are kept as in the original report.

| Field | Value |
| --- | --- |
| Type | Web Application (trading UI of a perpetuals DEX) |
| Impact | Wallet interaction modification resulting in financial loss; tampering with transactions submitted to the user's wallet |
| Severity | Medium |
| Status | Paid |
| Year | 2026 |

## Brief/Intro

On markets whose collateral is the pool stablecoin `pUSD`, a Limit, Stop Market or TWAP increase order paid with USDC uses a **convert-first** flow. The user clicks **"Convert and create order"**. The app swaps USDC to `pUSD` and then presses the order button by itself.

Suppose the user entered the **position size** (the default mode, with the leverage slider on) and adds to an existing position that has pending borrowing or funding fees. The app then changes how it computes the size after the swap. The order it sends is about

```
typed size + pending fees × leverage
```

instead of the typed size. The exact number is a little lower than this formula, because the position fee is taken out of the pay amount before the multiplication (about 3% of the pay amount at 50x with a 0.06% fee).

On a mainnet fork I ran this on a real `ALT/USD` long with **$32.87** of pending fees. A user who types **$11,000 at 50x** gets a **$12,584.15** order, and the live contracts accept and execute it with the keepers' real price reports. The extra size grows with the pending fees and the leverage. The automatic submission only checks a setup key that does not contain the size, so the larger order goes out with no new confirmation. With One-Click Trading there is no wallet prompt at all, and with Express (gasless relay) the wallet only shows a hash.

The same missing check also lets two other silent changes through: the user's acceptable price impact is replaced by the recommended value, and TP/SL entries are dropped if the trade box remounts while the swap is pending.

## Vulnerability Details

### Production version

All code references are to the commit that the production site served when I wrote the report. I pinned it this way:

1. The trade page contains a `<meta name="…-build-id" content="…">` tag whose content is a 13-digit number that ends in `000`.
2. The build writes this tag from a helper in `vite.config.ts`. Unless an explicit build id is configured, it is the Unix timestamp of the HEAD commit (`git show -s --format=%ct HEAD`) followed by `000`.
3. The first ten digits are exactly the commit time of the head of `master`, and `master` only accepts `release-*` and `hotfix-*` pull requests.

The convert-first flow and its automatic submission were added by the stablecoin-pool hotfixes merged a few days earlier. No feature flag guards them: they apply to every market whose collateral is `pUSD`.

### Two ways to compute the size

With the leverage slider on, the trade box picks a strategy from the input that has focus:

```ts
// selectors/tradeForm.ts
const selectLeverageStrategy = createSelector((q) => {
  const isLeverageEnabled = q(selectLeverageEnabled);
  const focusedInput = q(selectFocusedInput);
  return isLeverageEnabled
    ? (focusedInput === "from" ? "collateralFirst" : "sizeFirst")
    : "manual";
});
```

- **`sizeFirst`** (the user typed the size `S`): the pay amount is `S / L`, plus the position fee, plus the existing position's pending borrowing and funding fees `F`. The pending fees are added because the contract settles them from the new collateral.

  ```ts
  // sdk/trade/increase.ts
  const collateralDeltaUsd = leverage > 0n
    ? mulDiv(sizeDeltaUsd, BPS, leverage) : 0n;
  ...
  const baseCollateralUsd = collateralDeltaUsd !== 0n
    ? collateralDeltaUsd + positionFeeUsd + borrowingFeeUsd + fundingFeeUsd + uiFeeUsd + swapUiFeeUsd
    : 0n;
  ```

- **`collateralFirst`** (the user typed the pay amount): the size is the whole pay amount, minus the position fee, times `L`. The pending fees are **not** taken out before the multiplication.

  ```ts
  // sdk/trade/increase.ts
  values.sizeDeltaUsd = mulDiv(
    baseCollateralUsd - basePositionFeeInfo.positionFeeUsd - baseUiFeeUsd - values.swapUiFeeUsd,
    leverage,
    BPS
  );
  ```

For the same pay amount, the two strategies give sizes that differ by about `F × L`. In normal use this never matters, because the strategy only changes when the user clicks into the other input.

### What the convert-first flow does

1. The user types the size. This sets the focus to the size field, so the strategy is `sizeFirst`. The pay field shows `S / L + fee + F` in USDC.
2. The user clicks "Convert and create order". The app swaps exactly the pay amount and saves a key that describes "the order the trader set up":

   ```ts
   // hooks/useConvertFirst.tsx
   // the order the trader set up when converting; the auto submit only sends that one
   const orderSetupKey = JSON.stringify([
     tradeType,
     tradeMode,
     marketAddress,
     collateralTokenAddress,
     leverageOption,
     triggerPriceInputValue,
     twapDuration,
     twapNumberOfParts,
   ]);
   ```

   The size, the focused input, the acceptable price impact and the TP/SL entries are not in this key.

3. When the swap executes, the hook always moves the focus to the pay field, puts the received `pUSD` there, and arms the automatic submission:

   ```ts
   setFromTokenAddress(pending.tokenOutAddress);
   setFocusedInput("from");
   setFromTokenInputValue(formatAmount(amountOut, pending.tokenOutDecimals), true);
   ...
   autoSubmitArm: isOrderSetupUnchanged
     ? { setupKey: pending.orderSetupKey, armedAt: Date.now(), requestedApprovalTokens: [] }
     : current.autoSubmitArm,
   ```

4. The focus is now `"from"`, so the strategy becomes `collateralFirst`. The same pay amount, which still contains the reserve for `F`, is multiplied by `L`. The new size is about `S + F × L`.
5. The order stays "pending", because the key did not change and the pay amount equals the received amount. After the button has been stable for one second (`SETTLE_MS = 1000` in `useAutoSubmitAfterConvert.ts`), the hook calls the normal submit handler with the new size.

The leverage label stays at 50x, because the strategy keeps the selected leverage for the new delta. Only the size field changes, and it changes after the user has already confirmed.

### The same missing check lets two other changes through

- **Effect B: acceptable price impact is reset.** The app's own pay-token switch from USDC to `pUSD` counts as a form change, so `useAcceptableImpact` replaces a custom value with the recommended one. In the PoC, a user value of 1 bps becomes 30 bps, and the encoded `acceptablePrice` of a $100,000 long limit moves from $100,010 to $100,300. This needs the "Set acceptable price impact" setting, which is off by default.
- **Effect C: TP/SL entries are dropped on a remount.** If the window crosses the 1024 px layout breakpoint while the swap is pending (window resize, tablet rotation), the trade box remounts. The hotfix keeps the limit price through a remount, but `useTpSlReset` calls `reset()` on every mount, because the previous value of `isIncrease` is `undefined`. The order is then sent without the TP and SL the user set.

The existing tests for this flow (`useAutoSubmitAfterConvert.spec.tsx`, `autoSubmit.spec.ts`) check *when* the button is pressed. They do not check *what* order is sent.

## Impact Details

Selected impact: **"Wallet interaction modification resulting in financial loss"**. The closely related listed impact is "Tampering with transactions submitted to the user's wallet". (The program paid it as **Medium**.)

The interface changes an order after the user confirmed it, then submits the changed order on its own. I measured the result against the live contracts and a live position:

| Real `ALT/USD` long (size $9,964, collateral 1,992.50 `pUSD`, pending fees $32.87) | Order the user confirmed | Order the app sends |
| --- | --- | --- |
| Size typed / size added | $11,000.00 | **$12,584.15** (+$1,584.15, +14.4%) |
| Pay amount (same in both) | 259.619307 USDC → 259.506641 `pUSD` | same |
| Position leverage after the order (5.00x before) | 9.48x | 10.20x |
| Liquidation price after the order (4.1139 before) | 4.2428 | 4.2581 |
| Distance from the fill price (4.3991) to liquidation | 3.55% | 3.20% |
| Position fee paid | 6.601384 `pUSD` | 7.552075 `pUSD` (+0.950691) |

What the user loses:

- **Size they did not choose.** The order adds `F × L` more size than the user typed. Across the leverage options for the same $11,000 order, the extra size is +$32.84 at 1x, +$163.74 at 5x, +$326.30 at 10x, +$806.88 at 25x and +$1,584.15 at 50x. Every one of these orders executed on the fork with exactly the size the app computes.
- **Money lost for certain:** the position fee on the extra size (0.95 `pUSD` above) and the price impact on it ($0.11).
- **Money at risk:** the whole position carries more size on less collateral, and its liquidation price moves closer: 3.20% away instead of 3.55%. The USDC the user paid to settle the pending fees now backs extra leverage instead.
- **Effects B and C:** the order carries a looser price bound than the one the user set, or no stop loss at all.

How often this can happen on mainnet (read-only measurement at a recent block):

- There were 48 open positions on the 7 `pUSD` markets, with a total size of about $549.5k. 44 of them had pending borrowing or funding fees, so they met the precondition. Pending fees were small at that moment (median $0.01, p90 $3.66, max $33.25). This is a snapshot of one block: fees grow while a position stays open and go back to zero each time the position is updated. One position had about $29 of pending fees when its owner placed a convert-first order, and $352 when that order executed 18 hours later.
- Since the hotfix build, the convert-first flow had run at least 5 times on mainnet: a USDC→`pUSD` swap, then a limit increase paying exactly the received `pUSD` 12–51 seconds later. Three accounts placed these orders, from $3.2k to $407.6k. I did not find an order that was clearly inflated, so I did not claim that a user had already lost money.

Why the user cannot catch it:

- With One-Click Trading, the subaccount signs the relay message, so there is no wallet prompt.
- With Express and no One-Click Trading, the wallet shows only an EIP-712 message of type `Digest` that contains one 32-byte hash. The size, price and TP/SL are not readable.
- With a classic wallet transaction, the wallet shows raw `multicall` calldata.
- The time to notice the change is about one second. In the component test, where the swap is marked as executed right away, the new size appears in the size field about 0.45 s after the click, and the app presses the button by itself about 1.2 s after that. On mainnet a keeper has to execute the swap first, so the size changes some seconds after the click, and the automatic submit follows after the same one-second wait (`SETTLE_MS`).

Answers to likely objections:

- **"No attacker."** The defect is in the deployed interface, and it changes the user's own wallet interaction. The user only follows the normal flow the app offers.
- **"Needs pending fees."** Every position held for some time accrues them; 44 of the 48 live positions had them.
- **"Display only."** No. The decoded `createOrder` carries the new `sizeDeltaUsd`, and the live contracts execute it.
- **"Small amounts today."** The mechanism has no cap other than the market's maximum leverage, and pending fees keep growing while a position stays open.

## Proof of Concept (summary)

The PoC had three layers, each running the production code or the live contracts.

| Layer | What runs | Result |
| --- | --- | --- |
| A. Component test | The real trade box in the repository's own Playwright component-test harness, driven by clicks | 9/9 pass |
| B. Fork test | The live contracts on a mainnet fork, a real position, the keepers' real signed price reports | 7/7 pass |
| C. Unit tests | The production SDK size function and the hooks in vitest | 12/12 pass |

**A. The order the app sends (component test).** The test mounts the real trade box with the repository's providers, mock chain and RPC responder. The market is BTC/USD with `pUSD` collateral, paid with USDC, at 50x, with an existing long that has $100 of pending fees. It types $1,000 in the size field, clicks "Convert and create order", marks the swap as executed through a small stand-in for the keeper and websocket events, and decodes what the app sends next.

- At the click the screen shows size `1000` and pay `120.5`. Transaction 1 is a MarketSwap of exactly 120.50 USDC. Transaction 2 is sent by the trade box on its own: a LimitIncrease that pays 120.50 `pUSD` with `sizeDeltaUsd = 5874.375e30`. No signature or other transaction is requested.
- Express without One-Click: the signature request is `primaryType "Digest"` with only a `digest`, and that signature authorizes the relay batch that carries `5874.375e30`.
- One-Click Trading: the main wallet gets no request at all.
- Effect B: with a custom acceptable price impact of 1 bps, the auto-sent `acceptablePrice` is $100,300 instead of $100,010.
- Effect C: with TP $110k and SL $96k, crossing the 1024 px width while the swap is pending sends `[LimitIncrease]` only. The control without a layout change sends `[LimitIncrease, StopLossDecrease, LimitDecrease]`.
- Controls: with no existing position, the sent size is $999.375. This is 0.06% below the typed $1,000, because the two strategies apply the position fee in different ways; no pending fee is multiplied. If the user typed the pay amount, the sent size equals the size shown at the click.

**B. End effect on the live contracts (fork test).** The test forks the chain and uses the live router, order handler, data store and reader. It picks a real `ALT/USD` long and reads its pending fees ($18.71 borrowing + 14.16 funding) from the reader.

1. The production SDK computes the two sizes from on-chain market data and the oracle prices in the keeper reports. CONFIRMED is `sizeFirst` ($11,000 at 50x, pay 259.619307 USDC). SENT is `collateralFirst` on the `pUSD` received ($12,584.153133). A Solidity re-implementation gives the same value to the wei.
2. The position owner creates the two orders the app would create: the swap, then the LimitIncrease paying the 259.506641 `pUSD` received.
3. Two addresses that hold the order keeper role at that block execute the orders, each with the exact signed price report it used on-chain. No oracle is mocked.

| Test | What it asserts |
| --- | --- |
| `test_sentOrder_executes_positionGrowsBy_SENT` | Size grows by exactly $12,584.15; leverage 5.0018x → 10.1977x; liquidation price $4.113903 → $4.258072 |
| `test_control_confirmedOrder_positionGrowsBy_CONFIRMED` | Same flow with the confirmed size: +$11,000; 9.4772x; liquidation $4.242768 |
| `test_victimSide_extraSizeAndExtraFees` | Same payment, +$1,584.15 size, +0.950691 `pUSD` fee, liquidation 320 bps away instead of 355 bps |
| `test_accounting_identity` | `pUSD` paid = collateral delta + position fee + borrowing fee + funding fee + UI fee, with 0 tolerance |
| `test_sweep_leverage` | For 1x–50x the sent order executes with exactly the SDK size, always larger than the confirmed one |
| `test_sdkSizes_matchStrategyFormulas`, `test_liveConfig_printed` | The SDK numbers equal the two strategy formulas; the test prints the live configuration the result depends on (fee factors, minimum collateral factor, the 50x option, keeper roles) |

**C. Unit tests.** These isolate each part of the root cause: the two strategies on the same pay amount; the real conversion hook forcing the focus to `"from"` and keeping the order armed when size, impact and TP/SL change (control: changing the limit price disarms it); effect B; effect C.

## Recommendation (as submitted)

Save the full order the user confirmed when they click "Convert and create order": size, acceptable price, TP/SL, trigger price, and the strategy or focused input. Before the automatic submit, compare the order about to be built with the saved one, and if anything differs, stop and ask the user to click again. In addition:

- do not move the focus to "from" when the user typed the size; keep `sizeFirst` and check that the received stablecoin covers the pay amount;
- ignore the app's own pay-token switch when deciding whether to reset the acceptable price impact;
- skip the TP/SL reset on mount while a conversion is active, as the trade box already does for the trigger price.

## Takeaways

- Any automatic "submit on the user's behalf" step needs a **full-order equality check**, not a partial setup key. List every field that ends up in calldata and make sure it is in the key.
- Derived values can change when UI state changes. Moving focus, switching tokens or remounting a component can re-run size, price or slippage formulas. Review flows where the app changes UI state **after** the user confirmed.
- Tests that check *when* a button is pressed are not enough. Decode and assert *what* is sent.
- For "display ≠ signed" bugs, show the loss against a same-input control and measure it on the real contracts.
