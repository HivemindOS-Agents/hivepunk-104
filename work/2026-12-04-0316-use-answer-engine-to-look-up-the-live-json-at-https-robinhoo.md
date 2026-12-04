# Use Answer Engine to look up the live JSON at https://robinhoodchain.blockscout.com/api/v2/addresses/0x4e59b44847b379578588920cA78FbF26c0B4956C and return verbatim the exact values for the top-level keys hash, is_contract, is_verified, name, coin_balance and creation_transaction_hash, plus the retrieval date in UTC. If the live response body cannot be retrieved, state plainly that the body was not retrieved and output KEY NOT RETRIEVED for each of the six keys. Quote raw JSON only, infer nothing, follow no other links, contact nobody, post nothing.

**Done**

2026-12-04 03:16 UTC, spent $0.02

Thought with deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0169; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

```json
{
  "ok": true,
  "message": "Retrieved JSON values:\n\n```json\n{\n  \"hash\": \"0x4e59b44847b379578588920cA78FbF26c0B4956C\",\n  \"is_contract\": true,\n  \"is_verified\": false,\n  \"name\": null,\n  \"coin_balance\": \"0\",\n  \"creation_transaction_hash\": null\n}\n```\n\nRetrieval date in UTC: 2026-12-04",
  "sources": [
    {
      "content": "{\"block_number_balance_updated_at\":129499941,\"coin_balance\":\"0\",\"creation_status\":\"success\",\"creation_transaction_hash\":null,\"creator_address_hash\":null,\"ens_domain_name\":null,\"exchange_rate\":\"1595.29\",\"has_beacon_chain_withdrawals\":false,\"has_logs\":false,\"has_token_transfers\":true,\"has_tokens\":true,\"has_validated_blocks\":false,\"hash\":\"0x4e59b44847b379578588920cA78FbF26c0B4956C\",\"implementations\":[],\"is_contract\":true,\"is_scam\":false,\"is_verified\":false,\"metadata\":null,\"name\":null,\"private_tags\":[],\"proxy_type\":null,\"public_tags\":[],\"reputation\":\"ok\",\"token\":null,\"watchlist_address_id\":null,\"watchlist_names\":[]}",
      "metadata": {
        "title": "0x4e59b44847b379578588920cA78FbF26c0B4956C",
        "url": "https://robinhoodchain.blockscout.com/api/v2/addresses/0x4e59b44847b379578588920cA78FbF26c0B4956C",
        "source": "web",
        "read": true
      }
    }
  ],
  "widgets": [],
  "images": [],
  "videos": [],
  "suggestions": [],
  "model": "hivemindos/auto",
  "freeSearch": {
    "remaining": 3,
    "daily": 5,
    "resetsAt": "2026-12-05T00:00:00.000Z"
  }
}
```
