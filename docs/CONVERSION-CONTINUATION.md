# Conversion continuation

Logical project: `bolt-spreadsheet-auditor`.

This file is the product continuation pointer for the 2026-11-12 SoftwareFactory conversion. [PHASE-B-HANDOFF.md](PHASE-B-HANDOFF.md) stays the historical phase B record. Do not treat its older builder, reviewer, or `npm test` wording as the current obligation.

Canonical skill: `C:\Users\Roy Harden\OneDrive\PJ-OD\skills\skills-bts\software-factory\SKILL.md`. Installed release: SoftwareFactory 0.1.1. Live service: `http://127.0.0.1:24308`, authority epoch 3.

Private coordination root: `C:\Users\Roy Harden\OneDrive\PJ-OD\Bolt.New\spreadsheet-auditor`. Public source is this repository. Transcripts, credentials, and auth stores stay outside this repository. The outer shell export root is `C:\Users\Roy Harden\OneDrive\PJ-OD\Bolt.New\spreadsheet-auditor\.chatexports`.

Seats:

- DL `0266_Grok_Grok47_SFCONV_DL_SFCONV-DL19`, session `93b2e8f0-a102-4e49-80a5-c8f124bad849`.
- RV `0265_Grok_Grok47_SFCONV_RV_SFCONV-RV19`, session `6a68df15-c7c9-4fd6-9fa6-177f650ccdbb`.
- INT `0228_Grok_Grok47_SFCONV_INT_SFCONV-INT`, session `8c2d3a18-2f75-4a57-a310-d1c606ac2d13`.

The outer shell coordination entry is `C:\Users\Roy Harden\OneDrive\PJ-OD\Bolt.New\spreadsheet-auditor\START.md`. From this worktree the continuation command is:

```text
npx vitest run src/core/audit.test.ts
npx vitest run src/storage/localAdapter.test.ts
```

The second command is the shipped local rulings store. It must append a ruling through `createLocalRulingsStore` on a localStorage backing and read that ruling back from a new store instance. Memory-only persistence is not that check.

Branch: `gdl18/activation-001`. Worktree: `C:\Worktrees\Bolt.New\spreadsheet-auditor\gdl18-activation-001`. The commit that contains this file is the conversion candidate. The primary checkout stays at `130530d3463618704b6990f0302dcb20e0950594` on `repo-s/preserve-construction-20261028` in `C:\Users\Roy Harden\OneDrive\PJ-OD\Bolt.New\spreadsheet-auditor\spreadsheet-auditor`. Do not check this branch out there. Do not push.

Logical on-demand profiles. Run only the needed target:

- S0 outer-shell coordination records. No port.
- S1 the two vitest commands above. This is the needed target.
- S2 `npm run typecheck`. Not required for this journey.
- S3 `npm run lint`. Not required for this journey.
- S4 production preview. Unpublished: this project has no agent-ports block.
- S5 full `npm test`, eval, heldout, Deno, and Supabase. Not instantiated.

Remaining obligations: `npm test` is disclosed as failed and flaky in `src/app/App.m6.test.tsx` and is not the carried check. The 10 npm-audit findings stay unfixed. Eval, heldout, live or paid model calls, Deno deploy, Supabase, and browser-gold qualification stay out. Service acceptance of this conversion is still required through claim, candidate, evidence, the dedicated RV, and INT. Prior accepted work items are history, not this candidate.
