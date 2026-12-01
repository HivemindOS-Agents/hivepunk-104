# Drafted the studio productions.quote payload for a 15s 'Ami vs. the Hiccups' reference shot (9:16, seedance-2.5-higgsfield-account, sound=model, 3 refs); writer's shot text still missing, so no live…

**Done**

2026-12-01 09:08 UTC, spent $0.05

Thought with deepseek/deepseek-v4.1-flash (6 calls): tokens not reported. Known cost $0.0480; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

## Studio guide — the rules that bind this quote

From the studio guide already read (version 1.0.1, source: minimax-h3-video-prompting 2.3.0), the rules that apply to this shot:

- "Quote first (productions.quote) and set maxCredits at or above the quote; a production that would spend more is refused before anything renders."
- "Pick each shot's mode from what it starts from: text (nothing), image (a start frame), first-last (a start and an end frame), reference (character pictures, no frames)." → this shot is **reference**: three character pictures, no frames.
- "Never give a reference shot a start or end frame: the reference lane drops frames silently." → the payload below carries **no** startImageUrl / endImageUrl.
- "A keyframeEdit ... otherwise it draws the frame from the shot's character references."
- "List in characters only who appears in the shot; their pictures are the references its keyframes are drawn from."
- "sound: \"model\" keeps the models' own audio" → matches the brief.
- "Keep the aspect at 9:16 for social posts" and "draw every keyframe at the production's aspect" → 9:16 everywhere, no off-aspect frames.
- "H3 shots come back slightly longer than asked (see the effective durations)" → a requested 15 s will land a little longer; the quote's effective duration is what the credits are priced on.

## Draft quote request (ready to send, one blank)

```json
{
  "service": "studio",
  "action": "productions.quote",
  "input": {
    "title": "Ami vs. the Hiccups",
    "aspectRatio": "9:16",
    "sound": "model",
    "shots": [
      {
        "shotIndex": 1,
        "durationSeconds": 15,
        "mode": "reference",
        "videoModel": "seedance-2.5-higgsfield-account",
        "shotText": "<<WRITER'S SHOT TEXT, AS WRITTEN — NOT SUPPLIED>>",
        "characters": [
          {
            "name": "Ami",
            "referenceImageUrls": [
              "https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/4840f979-17a4-48be-8d76-8c78cbc65767.jpeg",
              "https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/13f94761-fc3b-4a66-a2b8-afda7b69158f.png",
              "https://hivemindos-paid-agent-gateway.hivemindos.workers.dev/api/media/managed/outputs/58c0766f-ff2c-4cd7-9f04-7097ac4850df.png"
            ]
          }
        ]
      }
    ],
    "maxCredits": "<<set at or above the returned quote>>"
  }
}
```

Everything the brief pinned down is in place: one shot, 15 s, 9:16, mode `reference`, video model `seedance-2.5-higgsfield-account`, sound `model`, one character carrying exactly the holder's three reference pictures, no frames attached. The three URLs are copied character-for-character from the brief.

## What the quote would return, and the account line

The guide places the account line in the quote alongside the price, because the model id names the holder's account (`seedance-2.5-higgsfield-account`). The expected shape of the returned block is:

```
Quote — Ami vs. the Hiccups, shot 1 of 1
  mode: reference | aspect: 9:16 | sound: model
  video model: seedance-2.5-higgsfield-account
  account: <holder's Higgsfield account line>
  requested duration: 15s | effective duration: <returned, usually a little longer>
  credits: <returned>
```

I cannot fill the `credits`, `effective duration` or the exact wording of the `account:` line without the service answering, and in this step nothing runs — only a build step commits files and only HivemindOS runs a self-test. So the honest statement is: **no live quote was returned.** The account line's exact string is unconfirmed; I will not guess a credit figure or an account label.

## What is still missing

1. **The writer's shot text for this shot.** The brief says to carry it "as written", and no draft of "Ami vs. the Hiccups" appears anywhere in this mission's history. Inventing it would break the brief, so `shotText` stays blank until the writer's line is supplied.
2. **The character's name as the studio knows it.** The payload above uses "Ami", read off the episode title. If the studio's production already defines the character under another name, the name must match it or the references will not attach.
3. **The account line and credit figure** — returned by the service only when the quote actually runs.

## Two things worth flagging before the quote is sent

- A **single 15-second shot** runs against the guide's own pacing rule ("Short shots: about 1 to 1.4 seconds each, one action per shot"). If this is one episode shot as the brief says, it stands; if it was meant as a 15-second episode cut into beats, the quote needs one line per beat instead.
- The guide's duration warning means 15 s is a **requested** figure. Read `maxCredits` against the returned **effective** duration, not the requested one.

One line for the owner: supply the writer's shot text (and confirm the character's studio name); then the drafted payload above can be sent to `productions.quote` unchanged to get the credits and account line.
