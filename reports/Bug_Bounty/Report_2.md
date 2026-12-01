# All ERC-20 Transfers Through Bridge ID 2 (Bridge-Aggregator Registry) Always Revert Because the Router Approves the Wrong Spender

> **Anonymized write-up.** This report was submitted to a private bug bounty program. The project name, the bridge aggregator's name, contract addresses, links and the PoC project are removed. Contract, file, function, variable, error and event names are replaced with generic ones; the code structure and the execution flow are kept as in the original report.

| Field | Value |
| --- | --- |
| Type | Smart Contract |
| Impact | Contract fails to deliver promised returns, but doesn't lose value |
| Severity | Low |
| Status | Paid |
| Year | 2024 |

## Brief/Intro

The protocol is a cross-chain yield aggregator: a user on chain A can deposit into a vault on chain B through its router. When the deposit needs a bridge, the router sends the tokens with a bridge address taken from the protocol registry, and the bridge is chosen by a numeric **bridge ID**. The protocol's documentation lists a third-party bridge aggregator as one of the supported bridges.

On every supported chain, `CoreRegistry.bridgeOf(2)` returns the **registry contract of that bridge aggregator**:

```
CoreRegistry.bridgeOf(1) = <Bridge A implementation>
CoreRegistry.bridgeOf(2) = <Bridge aggregator: Registry contract>
CoreRegistry.bridgeOf(3) = <Bridge C implementation>
```

All transactions that dispatch ERC-20 tokens through bridge ID 2 always revert, because the router approves the aggregator's registry while a different contract pulls the tokens.

## How the router dispatches tokens

Take `depositCrossChain` as the example. The other cross-chain entry points (multi-vault, withdraw with bridging) use the same path.

```solidity
// VaultRouter.sol
function depositCrossChain(CrossChainDepositRequest memory req_) external payable override {
    uint256 balanceBefore = address(this).balance - msg.value;
    _depositCrossChain(req_);
    _refundExcessNative(balanceBefore);
}
```

If the token has to be bridged, `_depositCrossChain` resolves `bridgeAddr_ = registry.bridgeOf(req_.bridgeId)` and calls `_sendToBridge` with the user-supplied `txData_`:

```solidity
// BridgeDispatcher.sol
function _sendToBridge(
    address bridgeAddr_,
    bytes memory txData_,
    address token_,
    uint256 amount_,
    uint256 nativeAmount_
) internal virtual {
    if (amount_ == 0) revert Error.AMOUNT_IS_ZERO();
    if (bridgeAddr_ == address(0)) revert Error.BRIDGE_NOT_SET();

    if (token_ != NATIVE) {
        IERC20(token_).safeIncreaseAllowance(bridgeAddr_, amount_);          // (1) approve bridgeAddr_
    } else {
        if (nativeAmount_ < amount_) revert Error.NATIVE_AMOUNT_TOO_LOW();
        if (nativeAmount_ > address(this).balance) revert Error.NATIVE_BALANCE_TOO_LOW();
    }

    (bool success,) = payable(bridgeAddr_).call{ value: nativeAmount_ }(txData_);   // (2) call bridgeAddr_
    if (!success) revert Error.BRIDGE_CALL_FAILED(token_);

    if (token_ != NATIVE) {
        IERC20 token = IERC20(token_);
        if (token.allowance(address(this), bridgeAddr_) > 0) token.forceApprove(bridgeAddr_, 0);   // (3) clean up
    }
}
```

## Vulnerability Details

The bug is at step (1):

```solidity
if (token_ != NATIVE) {
    IERC20(token_).safeIncreaseAllowance(bridgeAddr_, amount_);
}
```

For bridge IDs 1 and 3 this is correct: the contract at `bridgeAddr_` is the one that calls `transferFrom` on the router.

For bridge ID 2 it is wrong. The aggregator's registry only validates the request and **dispatches** it to a route contract from its own route table. The registry has a single entry point for transfers:

```solidity
// Bridge aggregator: Registry (simplified from the verified source)
function outboundTransfer(TransferRequest calldata _req) external payable {
    require(_req.amount != 0, Errors.ZERO_AMOUNT);
    require(_req.bridge.id != 0, Errors.NO_BRIDGE_ROUTE);
    require(_req.bridge.inputToken != address(0), Errors.ZERO_TOKEN);

    // Route id 0 is a reserved entry that stands for "no middleware"; it passes this check
    RouteInfo memory middlewareInfo = routes[_req.middleware.id];
    require(middlewareInfo.route != address(0) && middlewareInfo.isEnabled && middlewareInfo.isMiddleware,
            Errors.ROUTE_DISABLED);

    RouteInfo memory bridgeInfo = routes[_req.bridge.id];
    require(bridgeInfo.route != address(0) && bridgeInfo.isEnabled && !bridgeInfo.isMiddleware,
            Errors.ROUTE_DISABLED);

    emit TransferRequested(_req.middleware.id, _req.bridge.id, _req.amount);

    // No middleware: the bridge route pulls tokens directly from msg.sender
    if (_req.middleware.id == 0) {
        BridgeRoute(bridgeInfo.route).outboundTransfer{value: msg.value}(
            _req.amount,
            msg.sender,                                  // ← tokens are pulled from the router
            _req.receiver,
            _req.bridge.inputToken,
            _req.dstChainId,
            _req.bridge.data
        );
        return;
    }

    // With middleware: the middleware route pulls tokens from msg.sender first
    uint256 _amountOut = MiddlewareRoute(middlewareInfo.route).executeAction{ value: ... }(
        msg.sender,                                      // ← tokens are pulled from the router
        _req.middleware.inputToken,
        _req.amount,
        address(this),
        _req.middleware.data
    );

    if (_req.bridge.inputToken != NATIVE) {
        IERC20(_req.bridge.inputToken).safeIncreaseAllowance(bridgeInfo.route, _amountOut);
    }
    BridgeRoute(bridgeInfo.route).outboundTransfer{value: nativeInput}(_amountOut, address(this), ...);
}
```

So the token transfer from the router happens in one of these calls:

```
BridgeRoute(bridgeInfo.route).outboundTransfer()       // no middleware
MiddlewareRoute(middlewareInfo.route).executeAction()  // middleware first
```

In both cases the contract that calls `transferFrom(router, …)` is `bridgeInfo.route` or `middlewareInfo.route`, **never the registry**. I checked the aggregator's published address list for every chain the protocol supports: the registry and each bridge or middleware route implementation always have different addresses. For example, on one L2 the list has one `registry` address and more than ten separate route addresses, each with its own `routeId` and `isMiddleware` flag.

The allowance the router gives to the registry is never used. The route implementation has zero allowance, so its `transferFrom` reverts with `ERC20: transfer amount exceeds allowance`. The router then reverts with `BRIDGE_CALL_FAILED(token)`.

```
VaultRouter ──safeIncreaseAllowance──▶ Aggregator Registry       (allowance = amount)
VaultRouter ──call(txData)───────────▶ Aggregator Registry
                                         └─▶ Route Implementation
                                               └─ transferFrom(VaultRouter, self, amount)
                                                    allowance(VaultRouter, RouteImpl) = 0  ✗ revert
```

Bridge ID 2 therefore cannot be used for any ERC-20 token, on any chain.

## Impact Details

**Impact:** all transactions that dispatch ERC-20 tokens through bridge ID 2 (the aggregator registry) always revert because the router approves the wrong address.

**Category:** Contract fails to deliver promised returns, but doesn't lose value.

**Severity:** Low. No funds are at risk, because the whole transaction reverts and the user keeps their tokens. One of the advertised bridges, however, does not work at all.

## Proof of Concept

**Setup.** A Foundry test on a mainnet fork of an L2, using the deployed router, registry and the aggregator's deployed contracts. The user holds USDC and has approved the router.

**Steps.**

1. The user approves the router to spend 242.923721 USDC.
2. The user calls `depositCrossChain` to deposit into a vault on another chain, with bridge ID 2 and aggregator `txData` that selects one bridge route (route id 23) and no middleware.
3. The transaction reverts.

**Test 1: `testBridgeAggregator` (fails as expected).** The trace, with addresses replaced by labels:

```
├─ USDC::allowance(VaultRouter, AggregatorRegistry) → 0
├─ USDC::approve(AggregatorRegistry, 242923721)
│   └─ emit Approval(owner: VaultRouter, spender: AggregatorRegistry, amount: 242923721)
├─ AggregatorRegistry::outboundTransfer{value: 0.01 ETH}(TransferRequest({ dstChainId: 137, amount: 242923721,
│        middleware: { id: 0, … }, bridge: { id: 23, inputToken: USDC, … } }))
│   ├─ emit TransferRequested(middlewareId: 0, bridgeId: 23, amount: 242923721)
│   ├─ BridgeRouteImpl::outboundTransfer{value: 0.01 ETH}(242923721, VaultRouter, receiver, USDC, 137, …)
│   │   ├─ USDC::transferFrom(VaultRouter, BridgeRouteImpl, 242923721)
│   │   │   └─ ← revert: ERC20: transfer amount exceeds allowance
│   │   └─ ← revert: ERC20: transfer amount exceeds allowance
│   └─ ← revert: ERC20: transfer amount exceeds allowance
└─ ← BRIDGE_CALL_FAILED(USDC)
```

The approval goes from the router to the **registry**, but `transferFrom` is called by the **route implementation**.

**Test 2: `testBridgeAggregatorFixed` (passes).** Before the user's deposit, the test pranks the router to approve the route implementation for the same amount. With that single change the same deposit succeeds. This shows that the wrong approval target is the only cause of the revert.

```
forge test --match-path test/CrosschainBridgeAggregator.t.sol -vvvvv
# testBridgeAggregatorFixed  [PASS]
# testBridgeAggregator       [FAIL. Reason: BRIDGE_CALL_FAILED(USDC)]
```

A real fix needs more than this prank. For example, the router has to approve the route or middleware implementation that the `txData` selects, or bridge ID 2 has to point to an adapter.

## Takeaways

- "Approve the address you call" is an assumption, not a rule. Aggregators, registries and proxies often pull tokens from a different contract than the one you call. Check who `msg.sender` is at the `transferFrom`.
- When a protocol integrates several bridges through one generic `call(txData)` path, review each bridge's token-pull model separately. A pattern that is correct for two bridges can break silently for the third.
- A full `-vvvvv` fork trace shows this right away: compare the `Approval` spender with the caller of `transferFrom`.
