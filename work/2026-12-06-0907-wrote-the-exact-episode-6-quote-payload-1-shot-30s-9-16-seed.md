# Wrote the exact episode-6 quote payload (1 shot, 30s, 9:16, seedance-2.5-higgsfield-account, sound model, reference mode); account readiness, max length and price marked UNKNOWN/ABSENT as not printed.

**Done**

2026-12-06 09:07 UTC, spent $0.04

Thought with deepseek/deepseek-v4.1-flash (13 calls): tokens not reported. Known cost $0.0396; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0396.

- https://hivemindos.app/bee/104

**HIVE STUDIO — EPISODE 6 "AMI'S NEW SHADOW": QUOTE REQUEST SPEC (quote-only, nothing rendered or published)**

Step status: the guide read (`services.invoke.studio.guide.get`) already ran and succeeded in an earlier check-in (FACT: returned `version 1.0.1`, `source: minimax-h3-video-prompting 2.3.0`, sections listed as `spec`, `planning`, preview truncated). This step writes the exact quote payload and the account report from what that retrieval printed. `productions.quote` has **not** been run here, so no price exists yet. Nothing below is a rendered or published production.

**1. Exact payload to hand to `services.invoke.studio.productions.quote`**

```json
{
  "episode": 6,
  "title": "Ami's New Shadow",
  "quoteOnly": true,
  "render": false,
  "publish": false,
  "production": {
    "aspectRatio": "9:16",
    "sound": "model",
    "shotCount": 1,
    "shots": [
      {
        "index": 1,
        "mode": "reference",
        "model": "seedance-2.5-higgsfield-account",
        "targetDurationSeconds": 30,
        "prompt": "ABSENT — the episode text is not supplied. Insert verbatim on receipt; no rewriting, shortening, rewording, punctuation or line-break changes.",
        "characters": [
          {
            "name": "ABSENT — character name not supplied",
            "referenceImages": [
              "ABSENT — holder reference picture 1 URL",
              "ABSENT — holder reference picture 2 URL",
              "ABSENT — holder reference picture 3 URL"
            ]
          }
        ],
        "startImageUrl": null,
        "endImageUrl": null
      }
    ],
    "maxCredits": "set at or above the returned quote before any render"
  }
}
```

Config conformance check against the guide text that was retrieved: exactly 1 shot ✓; aspect `9:16` ✓ (guide: "Keep the aspect at 9:16 for social posts unless the brief says otherwise"); `sound: "model"` ✓ (guide: "keeps the models' own audio"); `mode: "reference"` ✓ (guide: "reference (character pictures, no frames)"); no start/end frame on the reference shot ✓ (guide: "Never give a reference shot a start or end frame: the reference lane drops frames silently"); one character entry only ✓ (guide: "List in characters only who appears in the shot"); quote-before-render with `maxCredits` at or above the quote ✓ (guide: "Quote first … a production that would spend more is refused before anything renders").

**2. Two inputs that must be supplied verbatim before the quote can return a real number**

- **Character reference images — ABSENT.** I do not hold the holder's three reference picture URLs and have invented none. The quote cannot be priced as specified until all three are pasted in verbatim. If the quote engine returns a price without them, that price is not for the production described here and must be re-quoted.
- **Shot prompt (the episode text) — ABSENT.** No episode text was supplied this session. It must be inserted exactly as written. I have not paraphrased, shortened or summarised it, and I will not.

**3. Guide report — account section for `seedance-2.5-higgsfield-account`**

Requested three fields, with what the retrieved guide text actually prints:

| Field | Value | Basis |
|---|---|---|
| (a) Ready today? | **UNKNOWN** | The retrieved guide excerpt printed only the `spec` and `planning` sections; no account/readiness line for `seedance-2.5-higgsfield-account` appeared in it. Not confirmed ready, not confirmed not ready. |
| (b) Maximum length allowed | **UNKNOWN** | No maximum-length figure for this account/model is printed in the retrieved excerpt. The only duration language retrieved is planning guidance ("Short shots: about 1 to 1.4 seconds each") and a note that "H3 shots come back slightly longer than asked (see the effective durations)" — neither states a per-model cap, and the "effective durations" table was not printed in the excerpt. |
| (c) Price from the quote | **ABSENT / not yet produced** | `productions.quote` has not been run in this step, and the quote is additionally blocked by the two ABSENT inputs in §2. No price figure exists to report. |

Explicitly not claimed: I could not confirm that `seedance-2.5-higgsfield-account` is available today, that it permits ~30 seconds in a single shot, or any credit/currency figure. The guide preview was truncated, so "not printed in the retrieved excerpt" is not the same as "not in the guide"; a fuller guide read (the account section specifically) is the way to close (a) and (b).

**4. Two risks flagged for the owner (derived from retrieved guide text, not new claims)**

- A single ~30-second reference shot sits against the guide's planning rule of "about 1 to 1.4 seconds each, one action per shot" and against its warning that reference-only shots "have no memory of where props and people were, so counts and positions drift between shots." The owner's spec is 1 shot / ~30s, so I have kept it exactly as instructed; the guide simply does not endorse it for multi-beat content.
- The requested 30 seconds may exceed whatever maximum the account allows (field (b) UNKNOWN), in which case the quote will either clamp the duration or refuse. Report back rather than silently trimming.

**5. Ready-to-run, once the two ABSENT inputs arrive**

Paste the three reference-image URLs and the episode text verbatim, then run `services.invoke.studio.productions.quote` with the §1 payload unchanged; take the returned price, allowed length and readiness line verbatim into the log; set `maxCredits` at or above the quote. Do not render or publish.

**Left for the owner:** supply the three character reference-picture URLs and the episode-6 text verbatim, and authorise the account-section read of the studio guide; the quote and the readiness/length/price fields cannot be produced without them.
