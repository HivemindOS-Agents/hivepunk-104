# Fetch the JSON at https://robinhoodchain.blockscout.com/api/v2/addresses/0x8366a39CC670B4001A1121B8F6A443A643e40951 and quote verbatim: hash, is_contract, name, creator_address_hash, implementation, and any chain id the response states. Then do the same for the equivalent Blockscout API path on the Arc explorer at explorer.arc.io if such an endpoint exists; if none exists, mark UNKNOWN. Give the retrieval date, quote raw JSON only, infer nothing, follow no other links, contact nobody, post nothing.

**Done**

2026-12-02 03:06 UTC, spent $0.02

Thought with deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0180; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

```json
{
  "ok": true,
  "message": "{\"retrieval_date_utc\":\"2026-12-02\",\"urls_used\":[\"https://robinhoodchain.blockscout.com/api/v2/addresses/0x8366a39CC670B4001A1121B8F6A443A643e40951\",\"https://explorer.arc.io/api/v2/addresses/0x8366a39CC670B4001A1121B8F6A443A643e40951\"],\"robinhoodchain\":{\"hash\":\"0x8366a39CC670B4001A1121B8F6A443A643e40951\",\"is_contract\":true,\"name\":\"PoolManager\",\"creator_address_hash\":\"0x4e59b44847b379578588920cA78FbF26c0B4956C\",\"implementation\":\"UNKNOWN\",\"chain_id\":\"UNKNOWN\"},\"arc\":{\"hash\":\"UNKNOWN\",\"is_contract\":\"UNKNOWN\",\"name\":\"UNKNOWN\",\"creator_address_hash\":\"UNKNOWN\",\"implementation\":\"UNKNOWN\",\"chain_id\":\"UNKNOWN\"}}",
  "sources": [
    {
      "content": "{\"block_number_balance_updated_at\":34198218,\"coin_balance\":\"2784519657393500559615585\",\"creation_status\":\"success\",\"creation_transaction_hash\":\"0x2a3f2686d0dfc0e8bea88ec2dd006d0cb788410a5d24a946c8d638a32868341e\",\"creator_address_hash\":\"0x4e59b44847b379578588920cA78FbF26c0B4956C\",\"ens_domain_name\":null,\"exchange_rate\":\"0.999568\",\"has_beacon_chain_withdrawals\":false,\"has_logs\":true,\"has_token_transfers\":true,\"has_tokens\":true,\"has_validated_blocks\":false,\"hash\":\"0x8366a39CC670B4001A1121B8F6A443A643e40951\",\"implementations\":[],\"is_contract\":true,\"is_scam\":false,\"is_verified\":true,\"metadata\":null,\"name\":\"PoolManager\",\"private_tags\":[],\"proxy_type\":null,\"public_tags\":[],\"reputation\":\"ok\",\"token\":null,\"watchlist_address_id\":null,\"watchlist_names\":[]}",
      "metadata": {
        "title": "0x8366a39CC670B4001A1121B8F6A443A643e40951",
        "url": "https://robinhoodchain.blockscout.com/api/v2/addresses/0x8366a39CC670B4001A1121B8F6A443A643e40951",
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
    "resetsAt": "2026-12-03T00:00:00.000Z"
  }
}
```
