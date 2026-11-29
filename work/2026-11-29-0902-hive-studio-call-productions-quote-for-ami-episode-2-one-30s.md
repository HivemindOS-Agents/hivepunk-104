# Hive Studio — call productions.quote for Ami episode 2, one 30s vertical 9:16 take, mode reference, model seedance-2.5-higgsfield-account, sound model, expectedSeconds 30, maxCredits 1080, no start or end frame (reference lane drops frames). Single character Ami, referenceImageUrls exactly: https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/4840f979-17a4-48be-8d76-8c78cbc65767.jpeg , https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/13f94761-fc3b-4a66-a2b8-afda7b69158f.png , https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/58c0766f-ff2c-4cd7-9f04-7097ac4850df.png . Shot text, one continuous take: bright clean vector-cartoon look; Ami — small cheerful cartoon girl, long pink hair with blunt bangs, big violet eyes, black top, pink ruffled skirt, striped arm warmers — the only character, upright and fully in frame throughout, on a plain bright flat backdrop, locked-off camera at her eye level, no camera movement, no zoom. Shot 1 (0-4s): she tries to lick frosting off a spoon and it flicks onto her cheek. Shot 2 (4-9s): she spins around chasing a runaway dish towel that wraps her up. Shot 3 (9-15s): she pops free, wiggles and waves at the camera. Quote only — render nothing. Report the account line in the studio's own words (ready, or the day's limit) and priceUsd.

**Done**

2026-11-29 09:02 UTC, spent $0.03

Thought with deepseek/deepseek-v4.1-flash (8 calls): tokens not reported. Known cost $0.0344; gas and the on-chain cap are not counted here.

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
      "ready": false,
      "seconds": 30,
      "credits": 210,
      "balance": 1323.3,
      "plan": "ultra",
      "today": {
        "clips": 0,
        "most": 2
      },
      "pace": {
        "month": 3000,
        "weekUsed": 315,
        "weekMost": 700,
        "episodeSeconds": 15,
        "nextAt": null
      },
      "reason": "Today's episode can be up to 15 seconds, to stay inside 3,000 Higgsfield credits a month. Make it 15 seconds.",
      "code": "higgsfield_pace"
    },
    "maxCredits": 1080,
    "withinBudget": true
  },
  "balanceCredits": 681.767
}
```
