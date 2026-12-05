# Drafted Episode 5's fixed 15-second reference-shot quote, create-and-wait runbook and receipt, plus the exact stop rule if the account line says there is no episode today; account line and inputs…

**Done**

2026-12-05 09:16 UTC, spent $0.03

Thought with deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0293; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

**Draft — Episode 5 "It Wasn't Me", now fixed at 15 seconds: the quote, the create, the wait, and the stop rule. Draft only. Nothing was called, nothing was run, no key was read.**

This step changes two things from my last four receipts: the duration is now fixed at **15 s** (no 30 s branch left open), and the job no longer ends at the quote — after quoting it creates the production, waits for the finish, and returns **the video link and what it cost**. It also adds a hard stop: if the account line says there is no episode today, I stop and report **its words exactly**, and create nothing.

**1. Fixed fields (from this step's brief, not chosen by me)**
- title episode: 5, "It Wasn't Me"; **one shot**; mode **reference**
- sound **"model"** (models' own audio — guide v1.0.1, source `minimax-h3-video-prompting 2.3.0`, receipt `work/2026-12-05-0902-…`)
- model `seedance-2.5-higgsfield-account`; **15 s**; aspect **9:16**
- one character, `referenceImageUrls` = the holder's whole three pictures, copied entire, in the holder's order
- the shot's `prompt` = the written episode, **exactly as supplied** — no camera notes, no shot directions, no additions

**2. Inputs I still do not hold (ABSENT, not inferred)**
- ABSENT: the three picture URLs (files/links were handed over; no URLs appear in any of my receipts)
- ABSENT: the character's name as it must appear
- ABSENT: the verbatim written episode text of "It Wasn't Me"
- ABSENT / NOT RETRIEVED: the account line for `seedance-2.5-higgsfield-account`. Its wording is **UNKNOWN**; the read to perform is in `work/2026-12-05-0913-…` §3, and its duration keys are unconfirmed.
Because §2's last item is unread, the gate in §3 is not yet resolved from here.

**3. The gate — three outcomes, no others**
1. **Line says there is no episode today** → stop immediately; report the line's words **exactly**, in quotes, with its retrieval UTC and source URL. Do not quote, do not create, do not reword it into "unavailable". Nothing further in this draft runs.
2. **Line is ready for this model at 15 s** → run §4 in order.
3. **Line is silent, or 15 s is refused, or it prints a different maximum** → neither body is submitted on this evidence; report the refusal verbatim. Do not shrink, split or silently shorten the shot to fit.

**4. The calls, in order**
Bodies are the same shape as my earlier drafts so the receipts stay checkable against each other. Exact create/poll field names are **UNKNOWN** and are flagged, not asserted.

*4a. Quote first* — guide: "Quote first (productions.quote) and set maxCredits at or above the quote; a production that would spend more is refused before anything renders."
```json
{"title":"It Wasn't Me","episode":5,
 "model":"seedance-2.5-higgsfield-account","sound":"model","aspect":"9:16",
 "characters":[{"name":"<holder name>",
   "referenceImageUrls":["<pic 1>","<pic 2>","<pic 3>"]}],
 "shots":[{"index":1,"mode":"reference","durationSeconds":15,
   "prompt":"<written episode, verbatim>"}],
 "maxCredits":"<at or above the returned number>"}
```
Record: the returned credit figure (this is the expected cost) and the quote id. Then set `maxCredits` at or above it.

*4b. Create* — the quoted spec plus its quote id, e.g. `POST /v1/studio/productions` with the §4a object and `"quoteId":"<returned>"` alongside. Keep `durationSeconds: 15`, mode `reference`, sound `model` unchanged at create time; a changed spec can invalidate the quote.

*4c. Wait* — poll the production id until a terminal status (`succeeded` / `failed` / `rejected`), roughly every 15 s with a ceiling of about 20 minutes. The guide warns H3 shots "come back slightly longer than asked", so the wait should be sized off the effective length it reports, not off 15 s. If the ceiling is hit, report **NOT FINISHED** with the last status and the raw line — never report a link I did not receive, and never write the cost as if the run finished.

**5. What gets returned when it finishes**
Exactly two things, per the brief: the **video link** (the finished cut's URL, copied whole) and **what it cost** (the credits actually charged, beside the quote's expected figure so the two can be compared). If the finished cut differs in length from 15 s, say so and give the effective length — the guide says that is expected, not a fault.

**6. Receipt template** (`research/…-episode-5-it-wasn-t-me-run.md`)
```
Retrieval (UTC) / source URL: <date -u> <capabilities URL>   HTTP <code>   sha256 <hash>
Account line (verbatim, copied whole): <object, raw>
Gate outcome: (1) no episode today / (2) ready / (3) silent or refused
Quote id + quoted credits (FACT): <id> / <n>
Production id, created <UTC>: <id>
Terminal status <UTC>: <status>     Effective duration: <n> s
Video link: <url>
Cost: quoted <n> credits / charged <n> credits
Label: FACT (URL, read at <UTC>) or UNKNOWN
```
"no episode today" runs record only the first two lines plus the quoted words — no quote id, no production id, no cost.

**7. Checks against the guide, applied to the 15 s body**
- `mode: "reference"` fits "reference (character pictures, no frames)"; there is **no** `startImageUrl` and **no** `endImageUrl`, per "the reference lane drops frames silently".
- `characters` lists **only** the one character who appears; the three URLs keep the holder's order 1-2-3, uncropped, unre-encoded, unsubstituted.
- `prompt` carries the episode text alone.
- Aspect 9:16 at production level, per the social default.
- Captions: not applicable — nothing is placed on a finished cut in this run.
- The same episode text supplied verbatim as the only prompt satisfies this brief.

**8. Could not confirm**
Whether the account line names 15 s for this model at all, and its duration keys; whether `productions.quote` accepts `sound: "model"` here; whether reference mode is offered on this model; the effective returned length; the exact create and poll field names; and whether an authenticated read was possible from this step (it was not, for me).

**Left for the own
