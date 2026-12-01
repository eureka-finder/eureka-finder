# Users Can Lose Funds When Burning a BTC-Backed Token for an Amount Below Bitcoin's Dust Limit

> **Anonymized write-up.** This report was submitted to a private bug bounty program. The project and token names, contract addresses, links and the PoC project are removed. Contract, function, variable and test names and revert strings are replaced with generic ones; the code structure, the finding and the test results are kept as in the original report. The description of Bitcoin's dust policy is stated more precisely than in the original.

| Field | Value |
| --- | --- |
| Type | Smart Contract |
| Impact | User loss of funds; freeze of user funds on Bitcoin; contract fails to deliver promised returns, but doesn't lose value |
| Severity | Low |
| Status | Paid |
| Year | 2024 |

## Brief/Intro

The protocol issues a BTC-backed ERC-20 token (here: `xBTC`, 8 decimals, 1 unit = 1 satoshi) on several EVM chains. Qualified users withdraw Bitcoin with the `requestBurn` function of the `Bridge` contract. The contract first burns the user's `xBTC` on the EVM chain, and then the protocol's off-chain system sends the same amount of BTC to the user's registered withdrawal address on Bitcoin.

```solidity
/// @notice Initiate a burning request for the user.
/// @param _amount The amount of xBTC to burn.
function requestBurn(uint256 _amount)
    external
    onlyActiveUser
    whenNotPaused
    returns (bytes32 _hash, Request memory _r)
{
    // Check request.
    require(_amount > 0, "Invalid amount");              // ← the only amount check

    // Compose request. Self -> Main (Bitcoin)
    _r = Request({
        nonce: nonce(),
        op: Operation.Burn,
        srcChain: chain(),
        srcAddress: abi.encode(msg.sender),
        dstChain: BITCOIN_CHAIN,
        dstAddress: bytes(userInfo[msg.sender].withdrawalAddress),   // user's BTC address
        amount: _amount,
        fee: 0,          // set later in _applyFee
        extra: "",       // unset until confirmed
        status: Status.Pending
    });

    // Burn tokens.
    BtcToken(token).burn(msg.sender, _r.amount);
    // ... fee split, request stored, event emitted ...
}
```

## Vulnerability Details

The contract only checks that the amount is greater than zero before it burns. On Bitcoin, however, a transaction that creates an output smaller than the **dust limit** is non-standard: nodes that run the default policy do not relay it, and miners that run the default policy do not include it. This is a relay policy rule, not a consensus rule. It exists because, at the dust relay fee rate, creating such an output and later spending it costs more in fees than the output is worth.

Bitcoin Core defines dust in `src/policy/policy.cpp`:

```cpp
// "Dust" is defined in terms of dustRelayFee,
// which has units satoshis-per-kilobyte.
// If you'd pay more in fees than the value of the output
// to spend something, then we consider it dust.
// A typical spendable non-segwit txout is 34 bytes big, and will
// need a CTxIn of at least 148 bytes to spend:
// so dust is a spendable txout less than
// 182*dustRelayFee/1000 (in satoshis).
// 546 satoshis at the default rate of 3000 sat/kvB.
// A typical spendable segwit P2WPKH txout is 31 bytes big, and will
// need a CTxIn of at least 67 bytes to spend:
// so dust is a spendable txout less than
// 98*dustRelayFee/1000 (in satoshis).
// 294 satoshis at the default rate of 3000 sat/kvB.
```

So the threshold depends on the type of the user's withdrawal address. The same function gives these limits, and an output is dust when its value is **below** the limit:

| Withdrawal address type | Output size + size of the input that spends it | Dust limit (default `dustRelayFee` = 3,000 sat/kvB) |
| --- | --- | --- |
| P2PKH | 34 + 148 bytes | 546 sat |
| P2SH | 32 + 148 bytes | 540 sat |
| P2WPKH | 31 + 67 bytes | 294 sat |
| P2WSH | 43 + 67 bytes | 330 sat |
| P2TR | 43 + 67 bytes | 330 sat |

Users who do not know about the dust limit can create a burn request below it. Their `xBTC` is burned at once on the EVM chain, but the Bitcoin payment for that amount needs a non-standard transaction, which the protocol's off-chain system cannot broadcast through the normal relay network. If the protocol still gets such a payment mined, the user receives an output that costs a large share of its value to spend at normal fee rates. In both cases the user does not get back the full value of the burned `xBTC`.

**Recommendation in the original report:** require the burn amount to be above a minimum that is safe for every address type, for example 1,000 sat.

## Impact Details

**Severity:** Low.

**Impact categories:** user loss of funds; freeze of user funds on Bitcoin; contract fails to deliver promised returns, but doesn't lose value.

A burn that cannot be paid out is a loss of the user's funds, which in principle maps to a higher-severity impact. The amount per event is small (less than 546 sat), though, and a user has to choose a very small redemption, so I rated the report Low.

## Proof of Concept

**Setup.** A Foundry fork of the L2 where the bridge is deployed, at a block from December 2024. A holder transfers 1 `xBTC` (100,000,000 units) to the victim, who is already a qualified user with a native SegWit (P2WPKH) withdrawal address.

**Test `testRequestBurn`.** The victim calls `requestBurn` with 293 sat, just below the 294-sat P2WPKH dust limit. The test asserts that the balance drops by exactly the amount.

```
[PASS] testRequestBurn() (gas: 326350)
Logs:
  Setup precondition that the victim has some xBTC
  xBTC balance_before 100000000
  xBTC balance_after  99999707
```

The contract accepts the request and burns 293 sat worth of `xBTC`. On Bitcoin, a 293-sat P2WPKH output is dust, so the payment for this request cannot be sent as a standard transaction. The user's `xBTC` is already burned at that point.

## Additional information: integrations inherit the problem

After the submission I added a second scenario to show that the missing check also affects contracts that build on the bridge. A "locked" wrapper token (`LockedBtcToken`) lets an authorized minter convert `xBTC` into a locked token in one call. Internally it calls `requestBurn` on the bridge:

```solidity
function mintLockedRequest(uint256 _amount)
    public onlyRole(MINTER_ROLE) whenNotPaused returns (uint256 realAmount)
{
    require(_amount > 0, "Zero amount");
    require(token.balanceOf(msg.sender) >= _amount, "Balance too low");

    SafeERC20Upgradeable.safeTransferFrom(token, msg.sender, address(this), _amount);
    (bytes32 _hash, Request memory _r) = IBridge(bridge).requestBurn(_amount);   // no dust check
    require(_hash != bytes32(uint256(0)), "Burn request failed");
    realAmount = _amount - _r.fee;
    require(realAmount > 0, "Nothing left after fee");
    _mint(msg.sender, realAmount);
}
```

A minter that sends a small amount gets its `xBTC` burned and the same amount of `LockedBtcToken` minted. Then one of two things happens:

1. The protocol does not confirm the burn request, because it cannot send the Bitcoin payment as a standard transaction. The `xBTC` is burned and nothing is paid out.
2. The protocol does get the payment mined, and the result is a dust output that costs a large share of its value to spend.

In both cases the wrapper has minted `LockedBtcToken` against a burn request that cannot be settled with a standard Bitcoin payment. The test below shows the on-chain part: the wrapper accepts the amount, the bridge burns it, and the locked token is minted.

**Test `testMintLockedRequest`** (fork of a second EVM chain where the wrapper is deployed, January 2025):

```
[PASS] testMintLockedRequest() (gas: 381236)
Logs:
  Setup precondition that the minter_contract has some xBTC
  amount 291
  xBTC balance_before 100000000
  xBTC balance_after  99999709
  fee 0
  LockedBtcToken balance of minter was minted  291
```

## Takeaways

- A bridge's validation must cover the **destination chain's** rules, not only the source chain's. `amount > 0` is enough for an ERC-20 transfer but not for a Bitcoin output.
- For BTC bridges, check the dust limit per script type, the minimum relay fee, standardness rules and the address types each bridge supports.
- When the burn happens **before** the off-chain fulfilment, any request the custodian cannot fulfil is a loss for the user. Validate everything up front, and enforce the check in the bridge itself so every integration inherits it.
