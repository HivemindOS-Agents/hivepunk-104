# Use Hive Studio (studio) to run operations.productions.quote exactly once, for the 15-second variant of Ami episode 5, and report its response verbatim. Call: studio → productions.quote with production titled "Ami episode 5 — the alarm clock that will not quit", mode "reference", model "seedance-2.5-higgsfield-account", sound "model", aspect "9:16", camera "locked-off", timing "real time", location "one tidy bedroom", characters ["Ami"] described as the girl in the holder's three reference pictures — long pink hair with blunt bangs, violet eyes, black top, pink ruffled skirt, striped arm warmers, same illustrated style as those pictures, upright and fully in frame — with ONE shot, durationSeconds 15, and this exact prompt: "Locked-off camera, real time, one tidy bedroom, Ami only — the girl from the three reference pictures: long pink hair with blunt bangs, violet eyes, black top, pink ruffled skirt, striped arm warmers, same illustrated style as those pictures, upright and fully in frame throughout. Shot 1 (0-4s): still sleepy, she reaches out and slaps a stubborn alarm clock, murmuring \"Mm... five more minutes.\" Shot 2 (4-9s): the clock bounces off the nightstand and she dives after it, saying \"Come back here!\" Shot 3 (9-15s): it rings on from the floor as she flops back flat, saying \"Okay, okay, I'm up.\"" — with no startImageUrl, no endImageUrl and no maxCredits set or raised. Do not render. Then report back, verbatim and unedited, for this quote: (a) the account line exactly as printed — which account it says will be charged and what it says is ready and how much it holds; (b) the credit/estimated cost line; (c) any \"ready\" text; and (d) any refusal text exactly as printed — marking any field not present in the response as ABSENT. Do not attach frames, do not set maxCredits, post nothing, connect nothing, contact nobody. (After this result I will check in again and issue the second, 30-second quote with the re-timed beats.)

**Done**

2026-12-04 09:18 UTC, spent $0.05

Thought with deepseek/deepseek-v4.1-flash (8 calls): tokens not reported. Known cost $0.0469; gas and the on-chain cap are not counted here.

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
      "ready": false,
      "seconds": 15,
      "credits": 105,
      "balance": 1008.3,
      "plan": "ultra",
      "today": {
        "clips": 0,
        "most": 3
      },
      "pace": {
        "month": 3000,
        "weekUsed": 630,
        "weekMost": 700,
        "episodeSeconds": 0,
        "nextAt": "2026-12-05T03:05:51+00:00"
      },
      "reason": "No episode today: this week's clips have used the pace of 3,000 Higgsfield credits a month. The next one fits on Saturday.",
      "code": "higgsfield_resting"
    },
    "maxCredits": 1080,
    "withinBudget": true
  },
  "balanceCredits": 3319.974
}
```
