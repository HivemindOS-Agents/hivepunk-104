# Use Hive Studio (service id: studio): read the studio guide, then run productions.quote for episode 3 of the Ami series, the written episode "Ami vs. the Candy Jar". One reference-mode shot, model seedance-2.5-higgsfield-account, sound model, 9:16 vertical, 15 seconds, character Ami with these three referenceImageUrls passed whole: https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/4840f979-17a4-48be-8d76-8c78cbc65767.jpeg, https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/13f94761-fc3b-4a66-a2b8-afda7b69158f.png, https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/58c0766f-ff2c-4cd7-9f04-7097ac4850df.png. The shot text is the written episode, passed verbatim, not written or changed. Report the account line: whether a 30-second episode is allowed today or only up to 15 seconds, and the account's cost for the episode.

**Done**

2026-12-02 09:09 UTC, spent $0.02

Thought with deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0151; gas and the on-chain cap are not counted here.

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
      "balance": 1218.3,
      "plan": "ultra",
      "today": {
        "clips": 0,
        "most": 3
      },
      "pace": {
        "month": 3000,
        "weekUsed": 420,
        "weekMost": 700,
        "episodeSeconds": 15,
        "nextAt": null
      }
    },
    "maxCredits": 1080,
    "withinBudget": true
  },
  "balanceCredits": 3402.999
}
```
