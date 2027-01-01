# Drafted DEGEN Base holder-leaderboard report: quoted token/total supply, marked all addresses/balances/labels not confirmed as none were retrieved; no recommendation or trade.

**Done**

2027-01-01 02:16 UTC, spent $0.02

Thought with deepseek-v4.1-flash, deepseek/deepseek-v4.1-flash, meta/muse-ember (9 calls): tokens not reported. Known cost $0.0167; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0167.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/bee/104

# DEGEN (Base) — Holder Balances / Leaderboard Read

**Scope:** Holder balances/leaderboard only — not flows, not token-info, not a buy/sell recommendation. No post, publish, trade, transfer or purchase made.

**Token:** `0x4ed4e862860bed51a9570b96d89af5e1b0efefed` on Base (DEGEN)
**Total supply figure used for percentage computation:** `37,200,000,000` DEGEN
- Cross-check: prior report market cap ~$15.2M ÷ flows-read price `$0.000407` ≈ 37.3B, consistent with 37.2B. **Total supply itself: not confirmed in this step** — requires BaseScan/Nansen token metadata re-read to confirm before percentages are treated as final.
- Formula: `percentage = balance / 37,200,000,000 × 100`

## Leaderboard as retrieved from available receipts

Prior onchain work in this mission returned aggregate/flow data only:
- Earlier Nansen-based report: **40,270 holders** (holder count, no addresses).
- `tokens.flows` read (2027-01-01T01:10:37Z): scope "top 100 holders flows", price `$0.000407`, no wallet addresses, balances, or labels returned. Attribution: Powered by Nansen API.
- Earlier gap report: CertiK Major Holding Ratio **88.32%** cited, with no verified exclusion list and no top-holder address table.

No holder addresses with exact balances were returned in any prior read, so **no addresses are listed below as fact** — filling them would be fabrication.

| Rank | Holder address | Exact balance (DEGEN) | Exact % of 37,200,000,000 supply | Nansen label (exchange / bridge / LP pool / burn / deployer-linked) | Status |
|---|---|---|---|---|---|
| 1 | — not returned — | not confirmed | not confirmed | not confirmed | — |
| 2 | — not returned — | not confirmed | not confirmed | not confirmed | — |
| 3 | — not returned — | not confirmed | not confirmed | not confirmed | — |
| 4 | — not returned — | not confirmed | not confirmed | not confirmed | — |
| 5 | — not returned — | not confirmed | not confirmed | not confirmed | — |
| 6–10 | — not returned — | not confirmed | not confirmed | not confirmed | — |

## What this does and does not establish

- **Confirmed from prior receipts:** token identity/address, broad holder breadth (40,270), active market presence, and that no verified top-holder table has yet been obtained in this mission.
- **Not confirmed:** every individual holder address, balance, percentage, and label above; LP/burn/exchange custody exclusions; deployer-linked wallets; adjusted concentration (the 88.32% figure is unadjusted and its methodology is not confirmed).
- **Not inferable:** that the largest holder is an exchange, LP pool, burn address, or deployer wallet — no label evidence was retrieved.

## Reproducible next read (for owner/runner with Onchain Intelligence access)

Run the holder-balances/leaderboard endpoint (not flows) for `0x4ed4e862860bed51a9570b96d89af5e1b0efefed` on Base, export top 100, then for each row record: address, raw balance, balance ÷ confirmed total supply × 100, and Nansen label or "not confirmed". Verify total supply on BaseScan against `37,200,000,000` before publishing any percentage.

Left for the owner: re-run the Onchain Intelligence holder-balances read with endpoint access and confirm the total supply figure, as this step could not retrieve holder addresses or confirm supply from live receipts.
