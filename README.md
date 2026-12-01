# Hi 👋, I am Eureka Hunter!

I am a Web3 Security Researcher with many years of experience in software development across various roles and technologies. I have been hunting bugs in smart contracts and blockchain systems through bug bounty programs since 2024, and I also participate in audit competitions on platforms such as Immunefi. I have reported High and Medium severity vulnerabilities across EVM protocols and Web applications. You can find my bug bounty reports below.

My public profile on Immunefi: https://immunefi.com/profile/eureka_hunter/

**What I look at:**

- **Smart contracts:** DeFi accounting (tranches, vaults, waterfalls), perpetuals, cross-chain bridges and integrations.
- **DeFi front-ends:** wallet-interaction integrity, i.e. cases where the transaction the app builds or signs differs from what the user sees and confirms.
- **Cross-chain edge cases:** where a rule of the destination chain (e.g. Bitcoin's dust policy) is not enforced on the source chain.

**How I work:** I trace the root cause in code, then prove the impact end to end with Foundry mainnet-fork tests against live contracts, plus component and unit tests for front-end bugs, each with a same-input control that shows the difference.

# Audit Competition

# Audit Competitions

| Contest                                                                                  | Platform                                                                | Duration                            | Ranking | Found Bugs | Bug Reports                       |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------- | ------- | ---------- | --------------------------------- |
| [Plether Audit Competition](https://immunefi.com/audit-competition/plether/leaderboard/) | [Immunefi](https://immunefi.com/audit-competition/plether/leaderboard/) | 02 November 2026 - 16 November 2026 | 166     | 1 High     | [Report 1](./reports/Report_1.md) |

# Bug Bounty and Audit Competition

**4 reports, all rewarded.**

| #   | Type            | Vulnerability Title                                                                                                        | Severity           | Status                    | Year | Bug Report                                   |
| --- | --------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------------------- | ---- | -------------------------------------------- |
| 1   | Smart Contract  | Cross-chain ERC-20 deposits through one bridge route always revert because the router approves the wrong spender          | Low                | Paid                      | 2024 | [Report 2](./reports/Bug_Bounty/Report_2.md) |
| 2   | Smart Contract  | BTC-backed token bridge accepts redemptions below Bitcoin's dust limit, burning tokens for a payout Bitcoin will not relay | Low                | Paid                      | 2024 | [Report 3](./reports/Bug_Bounty/Report_3.md) |
| 3   | Web Application | Perps DEX: "Convert and create order" silently submits a larger position than the user confirmed                          | Medium             | Paid                      | 2026 | [Report 4](./reports/Bug_Bounty/Report_4.md) |
| 4   | Web Application | Perps DEX: pressing Enter after "Max" withdraws the Max margin while the screen shows a smaller amount                    | Medium             | Paid                      | 2026 | [Report 5](./reports/Bug_Bounty/Report_5.md) |

## Disclosure notes

- **Report 1** is an audit competition finding that the platform has published publicly, so it is shown in full.
- **Reports 2–5** come from private bug bounty programs and are **anonymized**: project names, addresses, commit hashes, reward amounts, PoC code and links are removed, and identifiers are replaced with generic ones. The root cause, attack flow, measured results, impact reasoning and lessons are kept. Code snippets are simplified to show the pattern.
