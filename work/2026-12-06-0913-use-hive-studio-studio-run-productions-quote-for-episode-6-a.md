# Use Hive Studio (studio): run productions.quote for episode 6, "Ami's New Shadow", quote only — do not render. One shot, 30 seconds, vertical 9:16, model seedance-2.5-higgsfield-account, sound "model", shot mode "reference" with one character whose reference pictures are these three links, copied whole: https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/4840f979-17a4-48be-8d76-8c78cbc65767.jpeg ; https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/13f94761-fc3b-4a66-a2b8-afda7b69158f.png ; https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/58c0766f-ff2c-4cd7-9f04-7097ac4850df.png . The shot prompt is the written episode, inserted exactly as written — never rewrite or shorten it. Report the account line in its own words: whether it is ready today, the length it allows, and the price, and say the account's own wording.

**Done**

2026-12-06 09:13 UTC, spent $0.01

Thought with deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0092; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0092.

- https://hivemindos.app/bee/104

```json
{
  "ok": true,
  "quote": {
    "items": [
      {
        "kind": "shot",
        "shotIndex": 0,
        "model": "seedance-2.5-higgsfield-account",
        "priceUsd": 0,
        "maximumUsd": 0,
        "accountCredits": 210
      },
      {
        "kind": "assembly",
        "model": "studio-assembly",
        "priceUsd": 0.1,
        "maximumUsd": 0.1
      }
    ],
    "expectedSeconds": 30,
    "priceUsd": 0.1,
    "maximumUsd": 0.1,
    "priceCredits": 50,
    "maximumCredits": 50,
    "currency": "USD",
    "way": "account",
    "minutes": 10,
    "account": {
      "service": "higgsfield",
      "agent": "Rick",
      "ready": true,
      "seconds": 30,
      "credits": 210,
      "balance": 793.3,
      "plan": "ultra",
      "today": {
        "clips": 0,
        "most": 2
      },
      "pace": {
        "month": 3000,
        "weekUsed": 315,
        "weekMost": 700,
        "episodeSeconds": 30,
        "nextAt": null
      }
    },
    "maxCredits": 1080,
    "withinBudget": true
  },
  "balanceCredits": 3013.707
}
```
