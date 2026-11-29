# Hive Studio — call productions.create for Ami episode 2, one 15-second vertical 9:16 take, mode reference, model seedance-2.5-higgsfield-account, sound model, expectedSeconds 15, maxCredits 1080, no start or end frame. Single character Ami, referenceImageUrls exactly: https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/4840f979-17a4-48be-8d76-8c78cbc65767.jpeg , https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/13f94761-fc3b-4a66-a2b8-afda7b69158f.png , https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/58c0766f-ff2c-4cd7-9f04-7097ac4850df.png . Shot text, one continuous 15-second take: bright clean vector-cartoon look; Ami — small cheerful cartoon girl, long pink hair with blunt bangs, big violet eyes, black top, pink ruffled skirt, striped arm warmers — the only character, upright and fully in frame throughout, plain bright flat backdrop, locked-off camera at her eye level, no camera movement, no zoom. Shot 1 (0-4s): she tries to lick frosting off a spoon and it flicks onto her cheek. Shot 2 (4-9s): she spins chasing a runaway dish towel that wraps her up. Shot 3 (9-15s): she pops free, wiggles and waves at the camera. Then wait for it to finish.

**Failed**

2026-11-29 09:05 UTC, spent $0.01

Thought with deepseek/deepseek-v4.1-flash (2 calls): tokens not reported. Known cost $0.0082; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

```json
{
  "ok": true,
  "production": {
    "id": "prod_a5475494557ffc696272b0140bd4a6f1",
    "status": "queued",
    "title": "Ami, episode 2",
    "shotCount": 1,
    "createdAt": "2026-11-29T09:05:46.803Z",
    "updatedAt": "2026-11-29T09:05:46.803Z",
    "finishedAt": null,
    "cancelRequested": false,
    "plan": {
      "title": "Ami, episode 2",
      "characters": [
        {
          "name": "Ami",
          "referenceImageUrls": [
            "https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/4840f979-17a4-48be-8d76-8c78cbc65767.jpeg",
            "https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/13f94761-fc3b-4a66-a2b8-afda7b69158f.png",
            "https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/58c0766f-ff2c-4cd7-9f04-7097ac4850df.png"
          ],
          "description": "Ami: a cheerful small cartoon girl with long pink hair and blunt bangs, big violet eyes, a black top, a pink ruffled skirt and striped arm warmers; bright, clean vector-cartoon look."
        }
      ],
      "shots": [
        {
          "mode": "reference",
          "prompt": "Ami, a cheerful small cartoon girl with long pink hair with blunt bangs, big violet eyes, a black top, a pink ruffled skirt and striped arm warmers, is the only character; bright, clean vector-cartoon look. One continuous 15-second take, vertical 9:16, on a plain bright flat backdrop — locked-off camera on a tripod at Ami's own eye level, medium-wide, absolutely no camera movement and no zoom, never crossing to the other side of her. Ami stays upright and her whole body from head to feet stays inside frame at every moment, with no cropping of her face or hands. 0-4s: she tries to lick frosting off a spoon and it flicks onto her cheek. 4-9s: she spins around chasing a runaway dish towel that wraps her up. 9-15s: she pops free, wiggles and waves at the camera.",
          "seconds": 15,
          "model": "seedance-2.5-higgsfield-account",
          "characters": [
            "Ami"
          ]
        }
      ],
      "sound": {
        "mode": "model"
      },
      "captions": [],
      "aspect": "9:16",
      "maxCredits": 1080,
      "keyframeModel": "gpt-image-2-image-to-image"
    },
    "quote": {
      "priceCredits": 50,
      "maximumCredits": 50,
      "priceUsd": 0.1,
      "expectedSeconds": 15,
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
      "way": "account",
      "minutes": 10,
      "account": {
        "service": "higgsfield",
        "agent": "Rick",
        "ready": true,
        "seconds": 15,
        "credits": 105,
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
        }
      }
    },
    "shots": [],
    "assemblyFee": "pending",
    "billing": "Each keyframe and shot is held and settled by Managed Media on your credits; a failed generation is refunded there. The assembly fee is charged once, when the finished video is delivered. A cancelled production stops launching new generations; ones already running finish and are charged. A production that rendered every shot but failed before they were cut together keeps its clips: productions.finish makes the cut from them, so nothing is rendered or charged a second time. A shot made on your holder's own Higgsfield account costs no HivemindOS credits: it is paid in that account's own credits, the figure the quote's account line shows, and only cutting it is charged here. Shots made on a rented GPU are not charged by the clip: the machine is rented on your credits for the production, charged by the GPU rentals service for the minutes it ran (it holds ten minutes at a time and gives back what was not used; the quote's rental line is its expected and its most), and given back when its clips are made, when the production fails and when it is cancelled."
  }
}
```
