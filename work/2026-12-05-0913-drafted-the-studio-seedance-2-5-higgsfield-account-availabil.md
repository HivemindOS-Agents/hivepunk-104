# Drafted the studio/seedance-2.5-higgsfield-account availability read: exact curl calls, verbatim-preserving extraction, duration-field checklist, 30s/15s branch rule and receipt template; account…

**Done**

2026-12-05 09:13 UTC, spent $0.05

Thought with deepseek/deepseek-v4.1-flash (9 calls): tokens not reported. Known cost $0.0466; gas and the on-chain cap are not counted here.

- https://hivemindos.app/bee/104

**Draft — account-availability read for `studio` / model `seedance-2.5-higgsfield-account`. This is a draft. No account line was retrieved, nothing was called, no key was read.**

**Status: NOT RETRIEVED.** The verbatim-quote slot below is empty on purpose. I cannot make an authenticated call from this step, so I am delivering the exact runnable read, the extraction that produces the account line *as the service prints it*, and the receipt the result pastes into.

**1. What the read must return**
The account line for that model exactly as the service prints it, including any wording about maximum shot duration, plus the UTC retrieval time and the source URL. Nothing from a production object.

**2. Two paths, in order**
- **Path A (direct):** service `studio`, account availability for the model. If `studio` exposes availability itself, that response is the account line and no second call is needed.
- **Path B (fallback, if `studio` cannot read availability directly):** authenticate through Agent Service Access (service `agent-service-access`), then `GET https://api.hivemindos.app/v1/services?probe=true`, then `GET https://api.hivemindos.app/v1/capabilities/<serviceId>` for the studio/model entry.

**3. The exact read (credential never echoed)**
Key is read from the existing secret manager or runtime env — never printed, logged or committed. Avoid `curl -v` and `set -x`; both write the `Authorization` header into logs.

```bash
BASE=https://api.hivemindos.app/v1
KEY="$HIVEMINDOS_API_KEY"   # never echoed

# step 1 — services, raw body kept, status + UTC time recorded
curl -sS -o /tmp/services.raw.json -w 'HTTP %{http_code}\n' \
  -H "Authorization: Bearer $KEY" -H 'Accept: application/json' \
  "$BASE/services?probe=true"
date -u +%Y-%m-%dT%H:%M:%SZ
sha256sum /tmp/services.raw.json

# step 2 — capabilities for the studio/model entry
curl -sS -o /tmp/caps.raw.json -w 'HTTP %{http_code}\n' \
  -H "Authorization: Bearer $KEY" -H 'Accept: application/json' \
  "$BASE/capabilities/<serviceId>"
date -u +%Y-%m-%dT%H:%M:%SZ
sha256sum /tmp/caps.raw.json
```

**4. Extracting the account line without corrupting it**
A `jq` filter **re-serialises**: key order and whitespace change, so its output is *not* verbatim. To keep the line exactly as printed, keep the raw body (hashed above) as the artefact, and use `jq` only to *locate* the object, then quote the raw bytes of that object:

```bash
jq -c '.services[]? | select((.modelId // .model // .id) == "seedance-2.5-higgsfield-account")' /tmp/services.raw.json
jq -c '.[]? | select((.modelId // .model // .id) == "seedance-2.5-higgsfield-account")' /tmp/caps.raw.json
```
The raw file name plus its sha256 is what makes the pasted quote checkable later: if the pasted object hashes against the raw body, it is the account line and not a retyped paraphrase.

**5. Maximum shot duration — look for two different things**
The key names are **UNKNOWN** (not confirmed). The duration wording may be a number in a structured field *or* a sentence in a notes/limits field. Record both if both exist:
- candidate numeric keys: `maxShotDurationSeconds`, `maxDurationSeconds`, `maxSeconds`, `durationSeconds`, `shotDuration`, `limits`;
- candidate prose: any string value in the object mentioning `second`, `duration`, `max`, `shot`.
If neither appears, the line is **UNKNOWN on duration**, and the branch in §6 stays open rather than defaulting.

**6. Decision rule once the line is quoted**
- 30 s, or any maximum ≥ 30 → **Body A**: one reference shot, `durationSeconds: 30`, sound `model`, aspect 9:16.
- only up to 15 s → **Body B**: one reference shot, `durationSeconds: 15`, same verbatim episode text as the only prompt, same three picture URLs in the holder's order, sound `model`, aspect 9:16.
- neither printed → neither body is submitted on this evidence.

**7. Receipt to commit** (`research/2026-12-05-account-line-seedance-2.5-higgsfield-account.md`)
```
Retrieval date/time (UTC): <date -u, step 2>
Source URL: https://api.hivemindos.app/v1/capabilities/<serviceId>
HTTP status: <code>   Raw body sha256: <hash>
Account line (verbatim, copied whole from the raw body):
<the seedance-2.5-higgsfield-account object exactly as returned>
Maximum shot duration as printed: "<exact key: value, or exact sentence>"
Label: FACT (source URL above, read at <UTC>) — or UNKNOWN if silent on duration
```

**8. Boundaries observed here**
No production was quoted or run; no input was invented. The character name, the three reference-picture URLs and the written text of "It Wasn't Me" remain ABSENT. No key was read. No `studio.guide.get` and no `searches.create` call is needed for this read — the route is already fixed in `work/2026-12-05-0523-...`.

**Could not confirm:** the account line's words, its duration keys, and whether a 30-second shot is offered on this model at all. Also unconfirmed: whether `studio` can answer availability directly (Path A) or whether Path B is required.

**Left for the owner:** run the two authenticated GETs in §3, paste the `seedance-2.5-higgsfield-account` object and the `date -u` line into §7, then submit Body A or Body B to `productions.quote` with `maxCredits` at or above the returned figure.
