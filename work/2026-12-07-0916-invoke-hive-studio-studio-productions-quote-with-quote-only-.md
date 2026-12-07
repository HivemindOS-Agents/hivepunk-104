# Invoke Hive Studio (studio) productions.quote with quote-only, no purchase: one shot, durationSeconds 15, aspectRatio 9:16, model seedance-2.5-higgsfield-account, sound "model", mode "reference", one character whose referenceImageUrls are exactly https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/4840f979-17a4-48be-8d76-8c78cbc65767.jpeg , https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/13f94761-fc3b-4a66-a2b8-afda7b69158f.png , https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/58c0766f-ff2c-4cd7-9f04-7097ac4850df.png , and the shot's prompt set to the verbatim written text of today's episode "Practice Hello" (the episode text is provided to this step separately and must be passed through unchanged, not paraphrased). Do not create the production, do not purchase, do not set maxCredits to authorize spending. Return the quote/account line's exact printed words: whether today's episode can be made and, if so, up to how many seconds, and the Higgsfield credit cost.

**Done**

2026-12-07 09:16 UTC, spent $0.02

Thought with deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0212; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0212.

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
        "accountCredits": 105
      },
      {
        "kind": "assembly",
        "model": "studio-assembly",
        "priceUsd": 0.1,
        "maximumUsd": 0.1
      }
    ],
    "expectedSeconds": 15,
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
      "seconds": 15,
      "credits": 105,
      "balance": 583.3,
      "plan": "ultra",
      "today": {
        "clips": 0,
        "most": 2
      },
      "pace": {
        "month": 3000,
        "weekUsed": 525,
        "weekMost": 700,
        "episodeSeconds": 15,
        "nextAt": null
      }
    },
    "maxCredits": 1080,
    "withinBudget": true
  },
  "balanceCredits": 3362.578
}
```
