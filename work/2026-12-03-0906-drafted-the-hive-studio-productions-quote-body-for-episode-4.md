# Drafted the Hive Studio productions.quote body for Episode 4 (9:16, 30s, sound model, one reference shot, Ami); no live call ran, so no account line could be reported.

**Done**

2026-12-03 09:06 UTC, spent $0.04

Thought with deepseek/deepseek-v4.1-flash (8 calls): tokens not reported. Known cost $0.0382; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

## Hive Studio quote — Episode 4, "Ami vs. the Toaster"

**Status: request drafted, quote NOT obtained.** This step produced the exact `productions.quote` call body below. I could not execute the call here, so I have no returned quote and therefore **no account line to report**. I am not going to invent one. The account line is the one thing left for the owner (§4).

### 1. What the guide requires (from the 2026-12-03 read of the Hive Studio guide, v1.0.1)
- Quote first with `productions.quote`; set `maxCredits` at or above the quoted figure, or the production is refused before rendering.
- Shot `mode` is chosen from what the shot starts from: `text` (nothing), `image` (start frame), `first-last` (start + end), `reference` (character pictures, no frames).
- **Never** give a reference shot a start or end frame — the reference lane drops frames silently. This request has none, which is correct.
- `characters` lists only who appears in the shot; their pictures are what its keyframes are drawn from.
- `sound: "model"` keeps the models' own audio (vs. `remaster`, priced by the second, or `silent`).
- Keep 9:16 for social; every keyframe is drawn at the production aspect.
- Reference-only shots have no memory of prop/person position, so counts and positions can drift between shots — fine for a one-shot production, a risk at longer length.
- H3 shots come back slightly longer than requested; captions are timed on the finished cut, not the requested duration.

### 2. Drafted `productions.quote` request

```json
{
  "episode": 4,
  "title": "Ami vs. the Toaster",
  "aspectRatio": "9:16",
  "durationSeconds": 30,
  "sound": "model",
  "model": "seedance-2.5-higgsfield-account",
  "shots": [
    {
      "index": 1,
      "mode": "reference",
      "startImageUrl": null,
      "endImageUrl": null,
      "characters": ["Ami"],
      "characterReferences": {
        "Ami": [
          "<holder-reference-image-1-url>",
          "<holder-reference-image-2-url>",
          "<holder-reference-image-3-url>"
        ]
      },
      "text": "Ami vs. the Toaster - Ami stares down a toaster that refuses to pop; the second she looks away it pops and makes her jump."
    }
  ]
}
```

### 3. Field-by-field, against the brief

| Requested | Where it sits | Value sent |
|---|---|---|
| 30-second | `durationSeconds` | `30` |
| vertical 9:16 | `aspectRatio` | `"9:16"` |
| sound "model" | `sound` | `"model"` (keeps model audio; not priced per second) |
| model seedance-2.5-higgsfield-account | `model` | `"seedance-2.5-higgsfield-account"` |
| episode 4 | `episode` | `4` |
| one shot, mode "reference" | `shots[0].mode` | `"reference"` |
| no start or end frame | `startImageUrl` / `endImageUrl` | absent/null — required for the reference lane |
| one character "Ami" | `characters` | `["Ami"]` |
| Ami's three reference pictures | `characterReferences.Ami` | three URLs, **not supplied to me** — placeholders left in |
| shot text | `shots[0].text` | verbatim as briefed |

### 4. What I could not confirm

1. **The account line itself.** No `productions.quote` call ran in this step, so there is no quote object to read an account line out of. Any figure I wrote here would be fabricated.
2. **The exact wire shape.** The guide (v1.0.1) documents the *rules* for filling in a production — modes, frames, sound, aspect, caption timing — but the retrieved preview did not show a literal `productions.quote` request schema. Field names above are my best reading of the guide plus the brief; a live call may want e.g. `episodeNumber`, `seconds`, or `referenceImageUrls` nested differently, and a schema error would return before any account line is produced.
3. **The three reference picture URLs.** The brief says "the holder's three reference pictures" without giving URLs. They must be pasted into the three placeholders before the call is made; a reference shot with no pictures has nothing to draw its keyframes from.

### 5. Exact call the owner should make

Invoke `services.invoke.studio.productions.quote` with the §2 body, with the three placeholders replaced by Ami's real reference image URLs. Read from the response:
- the **account line** — the charge/credit line for this quote, which is what this step was asked to report; and
- the quoted credit total, to be passed as `maxCredits` (at or above it) to the production call.

One deployment note, held over from §1: this is a single reference-mode shot at 30s, so there is no risk of prop or character drift across cuts. If this becomes a multi-shot episode, the guide says to move to frame modes (`image` / `first-last`) for anything with several shots.

**Owner action left:** run the §2 call with Ami's three real reference image URLs filled in, and read back the account line from the returned quote.
