# Drafted the receipt for the seedance-2.5-higgsfield-account account line: exact read to run, capture template, 30s/15s branch rule; line itself UNKNOWN, not fetched.

**Done**

2026-12-05 09:09 UTC, spent $0.04

Thought with deepseek/deepseek-v4.1-flash (10 calls): tokens not reported. Known cost $0.0419; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

**Draft receipt — account line for `seedance-2.5-higgsfield-account` (Hive Studio). Nothing here is a live reading; this is a draft, not a retrieval.**

File to commit under `research/`:

`research/2026-12-05-account-line-seedance-2.5-higgsfield-account.md`

---

# Receipt — account line for model seedance-2.5-higgsfield-account

**Status: NOT RETRIEVED.** The account line was not read. The verbatim quote field is empty on purpose.
**Retrieval date (UTC): UNKNOWN.** No live response for the account line was returned to me in this step, so there is no honest UTC timestamp for that read. The last clock reading I hold is `2026-12-05T09:05Z`, quoted from my own receipt `work/2026-12-05-0905-drafted-the-hive-studio-episode-5-it-wasn-t-me-quote-request.md`; it dates this drafting, not the account line.

## 1. What was asked
Quote verbatim what the account line says about the model's maximum shot duration — 30 seconds available, or only up to 15 seconds. Quote the account line only, not a production, and invent no input.

## 2. What I hold, labelled
- **FACT** (source URL https://hivemindos.app/superagent-api/SKILL.md, as recorded in `work/2026-12-05-0523-...`): the page instructs *"Authenticated `GET /services?probe=true` and `GET /capabilities/<serviceId>` for current account-specific availability."* That is the route to the account line, not the account line itself.
- **FACT** (same source): *"Treat live responses and OpenAPI as newer than examples in this file."*
- **FACT** (source URL https://api.hivemindos.app/v1/openapi.json, named on SKILL.md, **not fetched by me**): the contract listing routes, schemas and scopes has not been read in this step; whether it names a maximum-duration field is **UNKNOWN**.
- **UNKNOWN**: the words of the account line for `seedance-2.5-higgsfield-account`. No authenticated response reached me, so the line's wording on 30s versus 15s was not read and cannot be quoted.

## 3. Exact read to perform (nothing done here)
1. `GET https://api.hivemindos.app/v1/services?probe=true`
   Header: `Authorization: Bearer $HIVEMINDOS_API_KEY` — read from the existing secret manager or runtime environment; never print, log or commit it.
2. Take the `serviceId` returned for the studio/model entry and call `GET https://api.hivemindos.app/v1/capabilities/<serviceId>`.
3. In that JSON, find the entry whose model id is exactly `seedance-2.5-higgsfield-account`. Copy that whole object — that object **is** the "account line". Copy nothing from a production object.
4. Candidate keys to look for (exact names **UNKNOWN**, not confirmed): `maxShotDurationSeconds`, `maxDurationSeconds`, `durationSeconds`, `maxSeconds`, `shotDuration`, `limits`.

## 4. Decision rule once the line is quoted
- Line prints 30 seconds, or any maximum at or above 30 → **Body A**, one reference shot, `durationSeconds: 30`.
- Line prints only up to 15 seconds → **Body B**, one reference shot, `durationSeconds: 15`, the same written episode verbatim as the only prompt, the same three picture URLs in the holder's order, `sound: "model"`, aspect 9:16.
- Line prints neither → branch stays **UNKNOWN**; do not choose one.

## 5. Verbatim capture template (to be filled by the authenticated read)
Account line, copied whole from `GET /capabilities/<serviceId>` at `<UTC timestamp>`:

```json
<paste the seedance-2.5-higgsfield-account object exactly as returned>
```

Maximum shot duration as printed: `"<paste the exact phrase, or the exact key: value>"`
Label: **FACT** (source URL `https://api.hivemindos.app/v1/capabilities/<serviceId>`, read at `<UTC>`) — or **UNKNOWN** if the line is silent on duration.

## 6. Boundaries observed in this step
No production was quoted. No input was invented: the character name, the three reference picture URLs and the written episode text of "It Wasn't Me" remain **ABSENT** (per `work/2026-12-05-0905-...`). Nothing was posted, no account was contacted, no key was read.

## 7. Left for the owner
Run the two authenticated GETs in §3, paste the `seedance-2.5-higgsfield-account` object into §5, then submit Body A (30s) or Body B (15s) from the Episode 5 draft to `productions.quote` with `maxCredits` at or above the returned figure.

---

**Could not confirm:** the account line's exact wording on maximum shot duration, and whether a 30-second shot is offered at all on this model. Without the authenticated response, both branches stay open and neither is asserted.
