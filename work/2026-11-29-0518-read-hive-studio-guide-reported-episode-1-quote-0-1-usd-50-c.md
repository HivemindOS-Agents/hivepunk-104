# Read Hive Studio guide; reported episode 1 quote (0.1 USD / 50 credits) and the account line: ready true, 0 of 2 clips today; drafted the 30s one-take shot text.

**Done**

2026-11-29 05:18 UTC, spent $0.03

Thought with deepseek/deepseek-v4.1-flash (6 calls): tokens not reported. Known cost $0.0251; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

**Hive Studio — Episode 1 quote report and shot draft (Ami daily, 30s vertical, one reference shot)**

Nothing was rendered, posted or committed in this step. This is the read-through plus the quote report and the shot text, ready for the owner.

**1. Guide read (source: studio guide v1.0.1, `minimax-h3-video-prompting 2.3.0`)** — the rules that bear on this brief, in the guide's own wording:
- "Quote first (productions.quote) and set maxCredits at or above the quote; a production that would spend more is refused before anything renders."
- "Pick each shot's mode from what it starts from: text (nothing), image (a start frame), first-last (a start and an end frame), reference (character pictures, no frames)."
- "Use frame modes (image, first-last) for any story of several shots. Reference-only shots have no memory of where props and people were, so counts and positions drift between shots."
- "Never give a reference shot a start or end frame: the reference lane drops frames silently."
- "List in characters only who appears in the shot; their pictures are the references its keyframes are drawn from."
- "sound: \"model\" keeps the models' own audio."
- "Keep the aspect at 9:16 for social posts unless the brief says otherwise."

The brief as written — 30 seconds, **one** shot, mode `reference`, five beats inside it — is the shape the guide's drift rule pushes you toward: no cut means nothing to drift across. The trade-off is the guide's other rule, "Short shots: about 1 to 1.4 seconds each, one action per shot", which a single 30-second take deliberately overrides. That override is a brief decision, not a guide violation, but it should be made knowingly.

**2. Quote (already returned by `productions.quote` for this exact brief)**

| item | model | priceUsd | maximumUsd | accountCredits |
|---|---|---|---|---|
| shot, shotIndex 0 | seedance-2.5-higgsfield-account | 0 | 0 | 210 |
| assembly | studio-assembly | 0.10 | 0.10 | — |

Totals: `expectedSeconds` 30, `priceUsd` 0.1, `maximumUsd` 0.1, `priceCredits` 50, `maximumCredits` 50, `currency` "USD", `way` "account", `minutes` 10. `withinBudget` true, `maxCredits` 1080, gateway `balanceCredits` 785.501.

So the spend ceiling is **0.1 USD / 50 credits**, and 210 Higgsfield account credits are earmarked for the single shot.

**3. Account line, in the studio's own words**

```json
"account": {"service":"higgsfield","agent":"Rick","ready":true,"seconds":30,"credits":210,"balance":1533.3,"plan":"ultra","today":{"clips":0,"most":2},"pace":{"month":3000,"weekUsed":105,"weekMost":700,"episodeSeconds":30,"nextAt":null}}
```

Plain reading of that line: **`ready: true`** — the account is ready, and no day's limit is in force against this episode. `today.clips` is 0 against `today.most` 2, and `pace.weekUsed` is 105 against `weekMost` 700 (`month` 3000). `nextAt` is `null`, i.e. the studio states no next-available time. This is the "ready" case, not the limit case.

**4. Shot 1 — draft text (single continuous take, not submitted)**

Mode `reference`; model `seedance-2.5-higgsfield-account`; sound `model`; aspect 9:16; five beats, one take, no cuts, no start or end frame given (per the guide's reference-lane rule).

Characters (only who appears): **Ami**. `referenceImageUrls`, exactly as supplied:
1. https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/4840f979-17a4-48be-8d76-8c78cbc65767.jpeg
2. https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/13f94761-fc3b-4a66-a2b8-afda7b69158f.png
3. https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/58c0766f-ff2c-4cd7-9f04-7097ac4850df.png

Prop bible (fixed for the whole take): one cupcake; one stack of books, count and order fixed, built only in beat 4 and toppled only in beat 5. Ami's count is one, always.

Action, timed: 0–4s she wakes, stretches, yawns; 4–9s she chases the runaway cupcake around the kitchen and it lands on her nose; 9–15s she tries a wobbly dance move, tips over, pops back up with a big grin; 15–22s she builds a wobbly tower of books; 22–30s it topples, she shrugs playfully and waves at the camera. Camera: locked-off or minimal move, at her own eye level, never crossing to the other side of her. Held throughout: Ami stays upright except the brief tip-over in beat 3, and stays fully in frame, head to feet margin always visible, no cropping of her face or hands.

**5. What I could not confirm**
- I could not confirm from the guide text I have whether `seedance-2.5-higgsfield-account` will accept a 30-second single generation. My copy of the guide was cut off inside the "Planning the story" section, so any per-generation duration cap it states is not in front of me. The quote priced it as one shot at `expectedSeconds` 30, which is consistent, but pricing is not proof of the model's own length cap.
- If a cap exists below 30s, splitting the beats into separate shots would reintroduce exactly the reference-lane drift the guide warns about, so that choice needs the owner, not me.
- No render, no publish, no post, no account action was taken here.

**Owner line:** nothing is left for me to compute — the remaining move is the owner authorising the 0.1 USD / 50-credit render and confirming the 30-second single-generation length.
