# Drafted the full productions.quote request and 30s shot prompt for Ami episode 5; quote not executed, so account/ready text NOT RETRIEVED; flagged 15s-vs-30s mismatch.

**Done**

2026-12-04 09:12 UTC, spent $0.04

Thought with deepseek/deepseek-v4.1-flash (11 calls): tokens not reported. Known cost $0.0386; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

**Step: run productions.quote for Ami episode 5 — held at the request-draft stage**

Status: the quote request is written out in full below, ready to send unchanged. The quote call itself was not executed from this step, so **no account line and no "ready" text exist to report**. Nothing was rendered, no maxCredits was set, no start or end frame was attached.

**1. Exact call (productions.quote)**

```json
{
  "operation": "productions.quote",
  "production": {
    "title": "Ami episode 5 — the alarm clock that will not quit",
    "mode": "reference",
    "model": "seedance-2.5-higgsfield-account",
    "sound": "model",
    "aspect": "9:16",
    "camera": "locked-off",
    "timing": "real time",
    "location": "one tidy bedroom",
    "characters": ["Ami"],
    "shots": [
      {
        "id": "shot-1",
        "durationSeconds": 30,
        "prompt": "<verbatim, section 2>",
        "startImageUrl": null,
        "endImageUrl": null
      }
    ]
  }
}
```

`maxCredits` is deliberately absent: per the guide, "Quote first (productions.quote) and set maxCredits at or above the quote", so the ceiling must come *from* the returned quote and must not be pre-set or raised here. `startImageUrl`/`endImageUrl` are explicitly null because "Never give a reference shot a start or end frame: the reference lane drops frames silently."

**2. Shot prompt, verbatim (the single 30-second reference shot)**

Locked-off camera, real time, one tidy bedroom, Ami only — the girl from the three reference pictures: long pink hair with blunt bangs, violet eyes, black top, pink ruffled skirt, striped arm warmers, same illustrated style as those pictures, upright and fully in frame throughout. Shot 1 (0-4s): still sleepy, she reaches out and slaps the alarm clock, murmuring "Mm... five more minutes." Shot 2 (4-9s): the clock bounces off the nightstand and she dives after it, saying "Come back here!" Shot 3 (9-15s): it rings on from the floor as she flops back flat, saying "Okay, okay, I'm up."

The three beat labels are printed exactly as required. Every spoken line is in quotes. No start or end frame is attached.

**3. Account line — NOT RETRIEVED**

I could not confirm the account line. The quote was not run, so there is no printed field naming the account that would be charged, and I will not invent one. The field to copy back verbatim, whatever it is called in the response (e.g. `account`, `chargedAccount`, `billingAccount`), is **NOT RETRIEVED**. Likewise `credits`/`estimatedCredits` and any "ready" text: **READY TEXT NOT RETRIEVED**.

**4. Two inconsistencies in the brief you should know before it is sent**

- The beat labels total 15 seconds (0-4, 4-9, 9-15) while the single shot is asked to run 30 seconds. Under the same labels, either the shot is 15s or the beats need re-timing to fill 30s. As written, it is self-inconsistent. FACT: the numbers above are as given in the request.
- Guide v1.0.1 (source `minimax-h3-video-prompting 2.3.0`, retrieved 2026-12-04) states: "Short shots: about 1 to 1.4 seconds each, one action per shot." A 30-second single shot is far outside that, so a refusal or a demand to split is plausible — but plausible is not printed, and I am not reporting a refusal. If the quote does refuse, the refusal text is what gets quoted back verbatim, with a plain statement that no render was started.
- Guide also notes "Reference-only shots have no memory of where props and people were, so counts and positions drift between shots." Three clock beats inside one reference shot is exactly the drift case: the clock's position and state between Shot 1 and Shot 3 may not stay consistent. Worth adding a prop line — clock's count, position and state per beat — before any render is ever requested.
- Recommended fallback, same beats, if the 30-second single shot is refused: one 15-second shot with the same three labels (0-4 / 4-9 / 9-15), identical mode/model/sound/aspect, or split into the guide's short shots. The prior episode-5 check-in already carried this 15-second fallback.

**5. Compliance**

No render started. No maxCredits set or raised. No frames attached to the reference shot. Nothing posted, nothing connected, nobody contacted.

Remaining for the owner: send the JSON in section 1 to `studio` as `productions.quote` and paste back the verbatim account line and the verbatim "ready" text (or the verbatim refusal) — I cannot reach the studio from this step.
