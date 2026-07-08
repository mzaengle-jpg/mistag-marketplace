---
description: Audit an org's Resolved-Schedule/Reschedule call tags against transcripts, output xlsx. Usage: /mistag <org#-or-alias> [date]  e.g. /mistag 178 07/07/2026
---

# Mistag Audit

## Mission (do not expand scope)
One command: `/mistag <org> [date]` → a shareable xlsx listing that org's mistagged
calls for that day, with reasons, confidence, and a mistag %. Built for a deployment
associate who is unsure and doesn't want to hand-check calls. **Single org, single day,
human-initiated.** No multi-org fan-out, no scheduling, no full-taxonomy retagging.

Args: `$ARGUMENTS`

## 1. Command contract
- `org` = first token: a registered numeric id (`178`) or an alias from config `aliases`
  (`cva`→178, `uni`→122…) → resolve to the numeric id. Required; if missing, print usage and stop.
- **Registered-org gate (BEFORE any fetch):** the resolved id MUST be a key in config `orgs`.
  If not, **hard stop, no fetch, no sheet**, and print a helpful error:
  `Org <id> isn't registered. Check the org ID in ~/.claude/mistag.config.json (orgs) or ask in the deployment channel.`
  The backend may return a shell record for an unknown id — ignore it; never audit orgs outside the vetted catalog.
- `date` = second token, `MM/DD/YYYY` or `YYYY-MM-DD` → `YYYY-MM-DD`. **Omitted → default to TODAY in the org's configured timezone** (read `orgs[<id>].timezone`). Always echo the resolved date in words ("…for Tuesday, July 7 2026") so a wrong format is caught. If only a DD/MM reading yields a valid date, use it (and the echo makes it obvious).
- **Partial-day honesty:** stamp every sheet `Calls through HH:MM <tz>` (the fetch moment in the org's timezone). Calls still **in progress** at fetch time (no final `external_task_result`, or missing `conversation_end_time`) are **EXCLUDED, not classified**.
- **Registered org, zero qualifying calls → still produce a sheet** (a valid zero-day sheet). The only no-sheet path is an unregistered org id.

## 2. Get data

**First-run setup (plugin installs):** settings + the org registry live in `~/.claude/mistag.config.json`.
- If that file is MISSING and `${CLAUDE_PLUGIN_ROOT}` is set (i.e. running as the installed plugin), copy the bundled registry `${CLAUDE_PLUGIN_ROOT}/mistag.config.json` → `~/.claude/mistag.config.json` (creates the 220-org registry with placeholder creds).
- **Credentials:** use `$MISTAG_WEBHOOK_URL`/`$MISTAG_API_KEY` if set; else the `webhook_url`/`api_key` in `~/.claude/mistag.config.json`. If those are still the `PASTE_...` placeholders (or empty), ask the user to paste the two values from the 1Password item **"Mistag webhook"**, write them into `~/.claude/mistag.config.json` (`webhook_url`, `api_key`), and continue. **Never echo the values back.** This only happens once.
- Direct (non-plugin) installs just use `~/.claude/mistag.config.json` as-is.

Read config `~/.claude/mistag.config.json` for: `aliases`, `orgs` (per-id `{name, ehr, timezone, specialty, restricted_appointment_types}`), and dir settings.

**Secrets — env vars first:**
- Webhook URL ← `$MISTAG_WEBHOOK_URL`, API key ← `$MISTAG_API_KEY`.
- If unset, fall back to `webhook_url`/`api_key` in the config (local file, never the shared repo).
- If neither is available, **stop and print setup instructions:** "Set MISTAG_WEBHOOK_URL and MISTAG_API_KEY (from the shared 1Password vault item 'Mistag webhook') in your shell profile, then re-run." Prefer a per-teammate Retool key if one exists.

**PHI handling:** write the raw response + transcripts to a **temp dir only** (e.g. the session scratchpad or OS temp), and **delete them after the sheet is generated — including on error paths** (use a try/finally-style guarantee). The xlsx must contain only **cited excerpts**, never full transcripts.

**Fetch (single-org, human-initiated only):**
```bash
curl -sS --max-time 110 -X POST "$MISTAG_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -H "X-Workflow-Api-Key: $MISTAG_API_KEY" \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36" \
  -d '{"organization_id": <org>, "start_date": "<date>", "end_date": "<date>"}'
```
- The browser **User-Agent is REQUIRED** (else Cloudflare `403 error 1010`).
- Synchronous; returns `.config`, `.organization` (`.name`, `.timezone`), `.call_details[]`. First call after idle can cold-start `400 {"workflowError"}` → wait 3s, retry once. (401 → retry with `Authorization: Bearer $MISTAG_API_KEY`.)

**Source fields on each `call_details[]` item (use these EXACT names):**
`session_id` (external Dune/Retool id — see Detail col A), `session_start_time` (render in org tz), `conversation_end_time` (in-progress detection), `external_task_result` + `external_task_type` (original tag), `appointment_type`, `conversation_intent` (NOT `intent`), `conversation_length`, `recording_location` (NOT `recording_url`), `transcript`, `is_test_patient`.

## 3. Scope filter (what gets classified)
1. Drop `is_test_patient == true` (internal QA) and in-progress calls (see §1) BEFORE counting.
2. **Check 1 set** — calls tagged `RESOLVED_VOICE` + `external_task_type` in (`SCHEDULE_APPT`, `RESCHEDULE_APPT`). Get the slot rubric + Check 2.
3. **Check 2 set** — ALSO `RESOLVED_VOICE` + `CANCEL_APPT`. Get Check 2 only (cancels don't confirm slots).
4. Everything else: out of scope, not read, **not in the mistag denominator**.
- Summary counts: `Total` (real, completed calls), `#Schedule`, `#Reschedule`, `#Cancel`, `#In Scope` = Schedule + Reschedule.

## 4. Classification — TWO LAYERS (keep the separation)

### LAYER 1 — Fact extraction (LLM, per transcript, bilingual EN/ES)
Read each in-scope transcript and emit **structured facts, each asserted fact carrying a cited transcript quote**. Do not judge the verdict here.
- `slot_offered` — agent stated a SPECIFIC date **and** time (cite the utterance).
- `slot_acknowledged` — caller accepted THAT slot ("yes" / "that works" / repeats it back). Silence, or "okay" to an unrelated question, does NOT count. Accepting a **day but not a time** does NOT count.
- `booking_confirmed` — agent verbally confirmed completion ("you're all set for…", "ya quedó / su cita es…").
- `booking_failure_signal` — any explicit failure ("couldn't book", error language, "let me transfer you to get that scheduled", "ya no está disponible", "comunicar con programación").
- `transfer_occurred` + `transfer_reason` — related to the scheduling attempt, or unrelated (billing, nurse line, a different appointment, a floor/location question).
- `appointment_type_mentioned` — verbatim visit/appointment-type string(s) from the transcript.
- `action_taken` — scheduled / rescheduled / canceled / attempted / none.
- `call_ending` — completed / caller_hangup / agent_hangup / truncated.
- `language` — en / es.
- `extraction_confidence` — per fact (drives NEEDS_REVIEW).

### LAYER 2 — Deterministic rubric over the facts (NO fresh LLM judgment at verdict time)
Apply fixed boolean rules to the Layer-1 facts.

**Check 1 — Slot confirmation (platform-wide).**
CORRECT iff: `slot_offered` AND `slot_acknowledged` AND `booking_confirmed` AND NOT `booking_failure_signal`.
MISTAG reason codes:
- `NO_SLOT_OFFERED` — no specific date+time ever stated.
- `SLOT_NOT_ACKNOWLEDGED` — offered but never accepted (incl. day-only acceptance).
- `BOOKING_NOT_CONFIRMED` — accepted but completion never confirmed.
- `BOOKING_FAILED` — explicit failure signal present.
- `ENDED_IN_TRANSFER_UNRESOLVED` — booking failed/incomplete AND a transfer occurred.
**CRITICAL nuance:** `booking_confirmed == true` + a transfer whose `transfer_reason` is **unrelated** → **CORRECT** (not a mistag). Only failure-then-transfer flags. (This is the most common false-positive; get it right.)

**Check 2 — Test-appointment policy (per-org, config-gated).**
Read `orgs[<id>].restricted_appointment_types`.
- If the list is empty/missing → **N/A — no catalog**; set every row's test result to N/A, state clearly in Summary + report that the check did not run. Do NOT guess from opaque codes.
- If configured → match `appointment_type_mentioned` (and any structured `appointment_type`) case-insensitively (substring) against the list:
  - Completed schedule/reschedule/cancel of a restricted type → **MISTAG**, reason `RESTRICTED_TYPE_SCHEDULED`.
  - **ATTEMPTED but not completed** on a restricted type → **NEEDS_REVIEW**, reason `RESTRICTED_TYPE_ATTEMPTED` (policy is "don't touch these at all" — do not silently pass).
  - Tagged for a restricted type but transcript shows the agent correctly **transferred** it → `MISTAG` (tag wrong, handling right); note in reasoning, do NOT count as a test violation.
- Confirming an existing test (`CONFIRM_APPT` / `CONFIRM_AND_TRANSFER`) is allowed — never flag confirms.

## 5. Verdicts — three tiers, never binary
Every in-scope call → exactly one:
- **MISTAG** — + reason code + suggested correct handling (e.g. `TRANSFER`, or the right task type).
- **CORRECT**
- **NEEDS_REVIEW** — fires on: low `extraction_confidence`; conflicting facts (e.g. `booking_confirmed` AND `booking_failure_signal` both true); truncated/garbled transcript; or the Check 2 attempted-restricted case.
**Mistag % denominator EXCLUDES needs_review.** Summary reports both: `X% mistagged (N of M), K calls need human review.`

## 6. Output xlsx (use anthropic-skills:xlsx) — Detail / Summary / Legend
**A registered org ALWAYS yields a sheet** (even zero-day). Overwrite a same-name file. Output `<output_dir>/mistag-<org>-<date>.xlsx`.

- **Detail** — sort MISTAG rows first, then NEEDS_REVIEW, then CORRECT. Color-coded.
  - **Column A = `session_id` in the exact Dune/Retool format** (e.g. `178_PROD_…`) so rows paste straight into Dune's "Convo to review" box. (Verified: `session_id` is that external string, not an internal id.)
  - Then: `Verdict | Reason Code | Summary (plain-English one-liner) | Cited Quote(s) | Confidence | Original Tag | Appt Type | Action Taken | Slot Offered | Slot Ack'd | Booking Confirmed | Failure Signal | Transfer (reason) | Language | Call Time | Length (s) | Recording URL | Intent`. (Fact columns are secondary — grouping/collapsing them right of the main columns is fine.)
  - Fills: Verdict MISTAG=F8CBAD, NEEDS_REVIEW=FFE699, CORRECT=C6EFCE. Original-tag fills: Resolved-Schedule=C6EFCE, Resolved-Reschedule=BDD7EE, Resolved-Cancel=DDEBF7, Transfer=FFC7CE, Resolved-Confirm=E7E6E6, Resolved-Confirm+Transfer=FFF2CC. Confidence: HIGH=F8CBAD, MEDIUM=FFE699, LOW=FFF2CC.
  - Friendly tags: SCHEDULE_APPT→Resolved-Schedule, RESCHEDULE_APPT→Resolved-Reschedule, CANCEL_APPT→Resolved-Cancel, TRANSFER→Transfer, CONFIRM_APPT→Resolved-Confirm, CONFIRM_AND_TRANSFER→Resolved-Confirm+Transfer.
  - Header navy 1F4E79 white bold, frozen row 1; wrap Summary/Quote/Intent; filter on; Arial.
- **Summary** — cell **A1 = the one-line verdict**, e.g. `83 in scope, 4 mistags (4.8%), 2 need review. Calls through 16:00 PT.` Below it a labeled row: `Audit Run Date | Org | Org# | Date | Total | #Schedule | #Reschedule | #Cancel | #In Scope | #Mistagged | Mistag % | #Needs Review | #Test-appt Violations`. Mistag % format `0.0"%"`. If Check 2 not configured, put `N/A` for `#Test-appt Violations` and add a note line.
- **Legend** — every **reason code** and **verdict tier** defined in plain English, plus the color palette and the confidence scale.

**Auto-open the finished sheet** — immediately after a successful save, open it in the OS default app so whoever ran the command sees it right away (no manual hunting). Use the platform opener: macOS `open "<path>"`, Linux `xdg-open "<path>"`, Windows `start "" "<path>"`. Only after the file is confirmed written; if the open command fails, don't error the run — just print the path.

## 7. Report (chat — accompanies the sheet, never replaces it)
```
Audited <org name> (org <#>) for <date in words>. Calls through <HH:MM tz>.
In scope: M (Schedule X, Reschedule Y). Cancels checked: C.
Mistags: K (Z%, N of M) — HIGH a / MED b / LOW c.   Needs review: R.
Test-appt violations: V   (or "N/A — no catalog configured")
Report: <output_dir>/mistag-<org>-<date>.xlsx
Top issues: <session_id> [verdict / reason / conf] — <one-liner> ...
```
Always state the test-appt line explicitly (count or N/A) so the reviewer sees the check ran.

## Out of scope for this version (do not build)
Server-side worker / verdict cache / nightly runs / any multi-org path; full-taxonomy
retag-and-diff (Task Type / Transfer Reason); small-model pre-filter/escalation;
opaque per-EHR code inference (EST10 etc.) — stays N/A until a practice supplies its catalog.
