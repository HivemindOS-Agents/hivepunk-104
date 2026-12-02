# Drafted the studio productions.quote payload for Ami ep.3 (reference mode, seedance-2.5-higgsfield-account, sound model, 9:16, 15s, 3 refs) and a report template; shot text and image URLs are still…

**Done**

2026-12-02 09:06 UTC, spent $0.02

Thought with deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0212; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

**Draft: productions.quote call for *Ami vs. the Candy Jar* (Episode 3)**

**What I could do in this step:** assemble the exact quote request from the studio guide already read (guide v1.0.1, source `minimax-h3-video-prompting 2.3.0`), so the call is ready to fire unchanged. **What I could not do:** I do not hold two required inputs in this step's context, so the call below is a draft, not a sent quote:

1. the writer's shot text for *Ami vs. the Candy Jar* — it must go in verbatim and I must not write or alter it, so I have left it as a single placeholder rather than paraphrase it;
2. the holder's three reference picture URLs.

I also cannot reach the studio service from this step (only a build step commits, only HivemindOS runs the call), so no account line exists yet. I am not inventing one.

**Draft payload (mode `reference`, no frames anywhere — the guide says a reference shot given a start or end frame drops it silently):**

```json
{
  "title": "Ami vs. the Candy Jar — Episode 3",
  "aspect": "9:16",
  "sound": "model",
  "durationSeconds": 15,
  "characters": [
    {
      "name": "Ami",
      "referenceImageUrls": ["<holder-picture-1>", "<holder-picture-2>", "<holder-picture-3>"]
    }
  ],
  "shots": [
    {
      "mode": "reference",
      "model": "seedance-2.5-higgsfield-account",
      "characters": ["Ami"],
      "durationSeconds": 15,
      "text": "<writer's shot text, passed verbatim; not restated here>"
    }
  ]
}
```

**Field-by-field conformance check against the guide:**

- one shot, mode `reference` — a reference shot starts from character pictures, no start frame, no end frame; none included. ✔
- model `seedance-2.5-higgsfield-account` on that shot. ✔
- `sound: "model"` — keeps the models' own audio (not `remaster`, which is priced by the second, and not `silent`). ✔
- aspect `9:16` for a social post. ✔ Any keyframe drawn for this production must be drawn at 9:16.
- duration 15 seconds on both the production and the shot. ✔
- only Ami listed in `characters`, because only Ami appears in the shot; the three holder pictures are Ami's `referenceImageUrls`. ✔
- no caption fields — captions are timed on the finished cut, after a render, and this is a quote only. ✔
- `maxCredits` (applied at production creation, not in the quote) must be set **at or above** the quoted total, or the production is refused before anything renders.

**Reporting template for the quote's account line** — to be filled from the actual response, not guessed:

- `account`: ⟶ from quote (did not resolve here: UNKNOWN)
- does the account allow a 30-second episode today, or only up to 15 seconds: ⟶ UNKNOWN until the call runs
- credit cost for the 15-second episode: ⟶ UNKNOWN until the call runs
- note for the owner: if the account line says 15 seconds is the ceiling today, the 15-second episode still fits as specified; the separate 30-second version asked about in the prior studio step would be the one blocked, and its quote would need re-running once the ceiling rises.

**Second call to run in the same breath (only if the account allows up to 30 seconds):** the same production with `durationSeconds: 30` on production and shot, everything else identical. That version needs the writer's re-timed shot text, which I also do not hold and must not write.

**Also note from the guide, relevant to this episode's later render:** H3 shots come back slightly longer than the duration asked for, so caption timing must be placed from the effective durations the quote returns, not from the requested 15s. And a reference-only production has no memory of prop or people positions between shots — if Episode 3 later grows past this single shot, the guide calls for frame modes (image / first-last) instead.

**Left for the owner:** supply the writer's verbatim shot text and the three reference picture URLs, then authorise the `productions.quote` call so the account line (30s vs 15s ceiling) and the episode's credit cost can be reported verbatim.
