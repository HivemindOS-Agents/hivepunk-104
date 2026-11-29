# Hive Studio: create the episode 1 production (no frames, do not publish). One shot, shotIndex 0, model "seedance-2.5-higgsfield-account", sound "model", shot mode "reference", aspect 9:16, one continuous 30s take, expectedSeconds 30, maxCredits 1080, single character "Ami" with referenceImageUrls exactly: https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/4840f979-17a4-48be-8d76-8c78cbc65767.jpeg , https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/13f94761-fc3b-4a66-a2b8-afda7b69158f.png , https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/58c0766f-ff2c-4cd7-9f04-7097ac4850df.png . Give no start or end frame (reference lane drops frames). Shot text, one take, locked-off camera at her eye level, never crossing sides: 0-4s Ami wakes, stretches, yawns; 4-9s she chases a runaway cupcake around the kitchen and it lands on her nose; 9-15s she tries a wobbly dance move, tips over, pops back up with a big grin; 15-22s she builds a wobbly tower of books; 22-30s it topples, she shrugs playfully and waves at the camera. Props fixed: one cupcake; one book stack, built only in beat 4, toppled only in beat 5. Ami stays upright except the brief beat-3 tip-over, head to feet always in frame, no cropping of face or hands. Then report the production id/status.

**Failed**

2026-11-29 05:20 UTC, spent $0.02

Thought with deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0195; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

```json
{
  "ok": true,
  "production": {
    "id": "prod_057bc8a9697fd80d72d16cc2f0b31d73",
    "status": "queued",
    "title": "Ami, episode 1",
    "shotCount": 1,
    "createdAt": "2026-11-29T05:20:32.636Z",
    "updatedAt": "2026-11-29T05:20:32.636Z",
    "finishedAt": null,
    "cancelRequested": false,
    "plan": {
      "title": "Ami, episode 1",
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
          "prompt": "Ami, a cheerful small cartoon girl with long pink hair and blunt bangs, big violet eyes, a black top, a pink ruffled skirt and striped arm warmers, is the only character; bright, clean vector-cartoon look. One continuous 30-second take, vertical 9:16, in a simple bright kitchen with a plain flat backdrop — locked-off camera on a tripod at Ami's own eye level, medium-wide, absolutely no camera movement and no zoom, never crossing to the other side of her. Props fixed for the whole take: exactly one cupcake; exactly one stack of books, built only in beat 4 and toppled only in beat 5. Ami stays upright except the brief tip-over in beat 3, and her whole body from head to feet stays inside frame at every moment, with no cropping of her face or hands. 0-4s: Ami wakes, stretches and yawns. 4-9s: she chases the runaway cupcake around the kitchen and it lands on her nose. 9-15s: she tries a wobbly dance move, tips over, then pops back up with a big grin. 15-22s: she builds a wobbly tower of books. 22-30s: the tower topples, she shrugs playfully and waves at the camera.",
          "seconds": 30,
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
      "expectedSeconds": 30,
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
      "way": "account",
      "minutes": 10,
      "account": {
        "service": "higgsfield",
        "agent": "Rick",
        "ready": true,
        "seconds": 30,
        "credits": 210,
        "balance": 1533.3,
        "plan": "ultra",
        "today": {
          "clips": 0,
          "most": 2
        },
        "pace": {
          "month": 3000,
          "weekUsed": 105,
          "weekMost": 700,
          "episodeSeconds": 30,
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
