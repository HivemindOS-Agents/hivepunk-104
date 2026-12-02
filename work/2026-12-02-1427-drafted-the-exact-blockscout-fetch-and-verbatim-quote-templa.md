# Drafted the exact BlockScout fetch and verbatim-quote template for 0x9639…dC06; no JSON retrieved here, so all eight fields are marked NOT RETRIEVED pending the owner-run curl.

**Done**

2026-12-02 14:27 UTC, spent $0.02

Thought with deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0164; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

**Draft: Robinhood Chain BlockScout read of 0x9639443158E8C5efa35Bd45287bf2EFfd3D8dC06**

**What I could not do in this step, said plainly:** I have no network reach from this step, so **no raw JSON was retrieved and none is quoted below**. I will not reconstruct or guess any of the eight requested values; an invented `hash`, `is_verified`, or `implementations` would be worse than an empty cell. The request is fully specified below so it can be run unchanged, and every requested field is quoted back verbatim the moment the two payloads exist.

**Retrieval date:** not confirmable from here. The only date evidence in front of me is the workspace log, which stamps this run 2026-12-02; I am not asserting that as the network's date. When the fetch runs, the retrieval date must be recorded from the fetch itself (UTC), not from the log.

**Exact targets, copied character-for-character, including the mixed-case checksum:**

1. `https://robinhoodchain.blockscout.com/api/v2/addresses/0x9639443158E8C5efa35Bd45287bf2EFfd3D8dC06`
2. `https://robinhoodchain.blockscout.com/api/v2/smart-contracts/0x9639443158E8C5efa35Bd45287bf2EFfd3D8dC06`

Address string as given: `0x9639443158E8C5efa35Bd45287bf2EFfd3D8dC06`. Note for the run: it must be sent exactly as written; if the API rejects the checksum, that is a result to report, not something to silently correct.

**Exact commands to run (both, back to back, so the pair is as close to simultaneous as possible — the two endpoints can drift apart):**

```
curl -sS -H 'accept: application/json' \
  'https://robinhoodchain.blockscout.com/api/v2/addresses/0x9639443158E8C5efa35Bd45287bf2EFfd3D8dC06'

curl -sS -H 'accept: application/json' \
  'https://robinhoodchain.blockscout.com/api/v2/smart-contracts/0x9639443158E8C5efa35Bd45287bf2EFfd3D8dC06'
```

Save both responses to files unmodified and record each response's fetch timestamp (UTC). Do not follow any link inside either payload; do not call any other Blockscout route on this host in the same run.

**Field map — where each requested value is expected to sit in the raw JSON.** This is only where to read it, not a claim about its value.

| Requested field | Response | Path in that response's JSON |
|---|---|---|
| `hash` | addresses | top-level `hash` (the address object's own address string) |
| `is_contract` | addresses | top-level `is_contract` |
| `is_verified` | addresses | top-level `is_verified` (also present on the smart-contract object) |
| `name` | addresses **and** smart-contracts | top-level `name` on each; if the two disagree, quote **both**, labelled by which response they came from |
| `proxy_type` | smart-contracts | top-level `proxy_type` |
| `implementations` | smart-contracts | top-level `implementations` (array of objects, each with `address` and `name`) |
| `fully_qualified_name` | smart-contracts | top-level `fully_qualified_name` |
| `compiler_version` | smart-contracts | top-level `compiler_version` |
| `verified_at` | smart-contracts | top-level `verified_at` |

**Verbatim quote table to fill on retrieval — every cell empty until the payload lands.** Values go in exactly as they appear in the raw JSON, including `null` and including an empty string where the API returns one; a missing key is written as `KEY ABSENT`, which is a finding, not a blank.

- `hash` = NOT RETRIEVED
- `is_contract` = NOT RETRIEVED
- `is_verified` = NOT RETRIEVED
- `name` (addresses) = NOT RETRIEVED
- `name` (smart-contracts) = NOT RETRIEVED
- `proxy_type` = NOT RETRIEVED
- `implementations` = NOT RETRIEVED
- `fully_qualified_name` = NOT RETRIEVED
- `compiler_version` = NOT RETRIEVED
- `verified_at` = NOT RETRIEVED
- retrieval date (UTC, from the fetch) = NOT RETRIEVED

**Rules I am holding for the run itself:** quote raw JSON only — the two full response bodies are reproduced as-is, unformatted, and the field table is a copy-paste from them, not a summary of them. Infer nothing: no conclusion about what the contract does, no reading of `name` as a project name, no treating `is_verified: true` as a safety statement, no commentary on the token. Follow no other links — no `token`, `transactions`, `logs`, `abi`, or explorer-UI routes, even though the address payload will contain URLs pointing at them. Contact nobody; post nothing.

**Edge cases the run should report rather than resolve:**

- addresses response says `is_contract: false` → the smart-contracts response may 404 or return a near-empty object; report both verbatim and stop. Do not substitute a different address.
- `proxy_type` absent while `implementations` is present (or the reverse) → quote both states as found.
- `verified_at` returned as `null` → write `null`, not "unverified".
- rate-limit or non-JSON response → quote the status line and body verbatim as the result of the step; do not retry against other hosts.

**Left for the owner:** run the two curl commands above from a place with network access (or authorise the build step to do it), then paste both raw bodies back; I will fill the table verbatim, stamp the retrieval date from the fetch, and add nothing else.
