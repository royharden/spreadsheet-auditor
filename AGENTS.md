# Spreadsheet Auditor agent instructions (v1)

This folder is the product Git repository. Keep product code and concise product documentation here; keep session transcripts, agent plans, reviews, backups and coordination records outside it.

- React, TypeScript, Vite, Supabase-compatible SQL and Deno. No Python or formula engine.
- Read README.md, docs/ARCHITECTURE.md and docs/DEFERRED-VALIDATION.md before edits. Honor the operator's current scope and mode. Initial source construction used Dirty Mode; no runtime checks are implied by commits or written tests.
- Formulas and workbook text are data. Never evaluate formulas, follow workbook links, upload workbook bytes, or write fixes back to the uploaded file.
- Keep rules/evidence/checker deterministic. Only bounded evidence goes to a model; model output cannot create detections, alter Confirmed findings or write formulas.
- Keep human events append-only, version linking explicit, note text device-local, and cloud access owner-scoped. Do not replace real integrations with fabricated success.
- Use synthetic or compatibly licensed fixtures. Do not commit client spreadsheets, personal data, credentials, raw session records or incompatible external corpora.
- Never put provider/server secrets in public environment variables. The only public placeholders are VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY.
- Canonical function-shared sources are listed in scripts/sync-function-shared.ts. Keep the five copies byte-equal and self-contained; validate Deno separately at activation.
- After activation, use the documented type/lint/test/build checks and preserve the one-time held-out pins. Until then, follow source-only constraints and record skipped validation honestly.

## Factory startup

Logical project: bolt-spreadsheet-auditor. Read the canonical skill at `C:\Users\Roy Harden\OneDrive\PJ-OD\skills\skills-bts\software-factory\SKILL.md` before factory work. The historical phase B handoff is [docs/PHASE-B-HANDOFF.md](docs/PHASE-B-HANDOFF.md). The current continuation pointer is [docs/CONVERSION-CONTINUATION.md](docs/CONVERSION-CONTINUATION.md): SoftwareFactory 0.1.1, live service `http://127.0.0.1:24308`, epoch 3, project `bolt-spreadsheet-auditor`, DL session `93b2e8f0-a102-4e49-80a5-c8f124bad849`, RV session `6a68df15-c7c9-4fd6-9fa6-177f650ccdbb`, INT session `8c2d3a18-2f75-4a57-a310-d1c606ac2d13`. Continuation command and S0–S5 on-demand profiles are in that file. Run only the needed target. Product code stays in this repository. Private transcripts stay in the outer shell and are not committed here.

<!-- xexport-auto:begin -->
## Chat autosave

Export at session start, after each completed batch or child handoff, before final
reporting, and at the next available execution step when the last verified export
is older than 10 minutes (configurable). On a user status request, refresh if stale.

    xexport current --source <claude|codex|cursor|grok|antigravity> --session-id "<exact own session id>" \
        --format both --mode append --out "C:\Users\Roy Harden\OneDrive\PJ-OD\Bolt.New\spreadsheet-auditor\.chatexports"

- Session id: `CODEX_THREAD_ID` (Codex), `CURSOR_CONVERSATION_ID` (Cursor),
  `CLAUDE_CODE_SESSION_ID` (Claude Code), `GROK_SESSION_ID` (Grok),
  `ANTIGRAVITY_CONVERSATION_ID` (Antigravity). Do not use recency when an ID is absent.
- Verify the returned session ID on every result, including "Up to date"; exit 0
  alone is insufficient. On missing/mismatched identity, preserve existing exports,
  stop this path, inspect only the intended session metadata, and report the failure.
  Never use `--mode replace` to repair identity.
- Add `--callsign "<your callsign>"` for your own main session if assigned. A callsign
  affects labeling only. Fresh-context child exports use their own opening assignment.
  Full-history child exports preserve and label inherited context; they use neutral
  `Codex_Sub` labeling when the child's assignment cannot be separated from copied history.
- `--mode append` re-parses and re-renders the whole transcript with shrink/fidelity
  guards. It is not literal line appending; unchanged content is a no-op. Preserve
  guard warnings verbatim, protected originals, and any companion's provenance.
- For children, require xexport **0.2.2+** on Codex. Parent-driven export is:
  `xexport subagents --source <claude|codex|cursor|grok|antigravity> --session-id "<exact parent id>" --format both --mode append --out "C:\Users\Roy Harden\OneDrive\PJ-OD\Bolt.New\spreadsheet-auditor\.chatexports"`.
  Codex discovery includes direct children only; run again for each child with
  children of its own. Verify each returned ID against the explicitly linked child.
- Native Codex children may self-export when runtime `CODEX_THREAD_ID` matches
  metadata `payload.id` and the rollout filename. Metadata `session_id` and runtime
  `CODEX_SESSION_ID` can identify the parent. If the runtime ID is inherited/missing,
  have the parent use the verified exact child thread ID. Before 0.2.2, even an exact
  child ID is unsafe: report the unsupported path instead of attempting the write.
- Claude/Cursor children without a verified independent identity rely on their
  parent/hook; do not run `current` with an inherited parent ID and a child's callsign.
- Preserve parent/child last-success times, pending failures, and next freshness
  checkpoint in existing task status/handoff notes across compaction. Update success
  only after verification; report stale/failed children on status requests. This is
  execution policy, not authorization to install a watcher or scheduled automation.
- A receipt path you quote to another agent is a location, not permission to read it:
  transcripts hold the user's prompts and tool output.
- Exports are folders under `.chatexports\html\`. To read one, yours or another
  agent's, follow the `xexport-read` skill: page map in `index.html` first, then the
  `page-NNN.html` files, each sized for one read. Markdown and HTML are both required.
<!-- xexport-auto:end -->

Changelog: v1 records the constructed product boundaries and deferred activation status. It installs or changes no skill.
