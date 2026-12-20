# J.A.R.V.I.S. Estate — Status, 2026-12-20

Public record, on HgX's direct order of 2026-12-20 to bring the estate front
door current. Estate version **1.2.1** ([`../VERSION`](../VERSION)). Operator:
**HgX**. No real names.

## What changed

- [`../README.md`](../README.md) was a one-word placeholder (`PLACEHOLDER`) on
  `main`. It is now the epic, current front door: what Jarvis is, doctoral
  programme status, architecture, HGX Academy / OPERATOR PRIME 1.0, sibling
  projects, and known gaps stated plainly.
- [`../INDEX.md`](../INDEX.md): stale course counts corrected — Labs are
  **L1–L50, all locked for 1.0 (2026-11-04)**, hardware H1–H30 (H21–H30 locked
  as lab hardware), per [`../course/README.md`](../course/README.md) and
  [`../BUILD-YOUR-OWN-JARVIS.md`](../BUILD-YOUR-OWN-JARVIS.md). The index no
  longer points at a README anchor that did not exist.

## Doctoral programme — unchanged by this update

Phases 0–5 closed (evidence in [`../EVIDENCE.md`](../EVIDENCE.md) and
[`../formal-spec/`](../formal-spec/ROADMAP.md)). **Phase 6 — Router
Optimality** is open, stages 1–2 done, tracking issue
[#53](https://github.com/basementjarvisunleashed-a11y/jarvis-estate/issues/53).
Phase 7 (doctoral evidence package) remains gated. **No phase was advanced by
this update; phases advance only on HgX's explicit consent.**

## Sibling project note

[21 Sats — Lightning Blackjack](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack)
(HGX Arcade) is a separate HGX Engineering project in its own repository. Its
frontend is produced by a local LLM (Qwen4-35B in Unsloth Studio) under a
documented status-sync handshake; that pipeline belongs to the 21 Sats
repository, and is mentioned here only so the boundary is unambiguous.

## Misplaced content — documented, not deleted

On 2026-12-20 a 21 Sats audit was published into this repository by mistake:
Discussion #85, a Wiki page ("PR-62 Audit"), a project-board item, and
`pr62-audit.html` merged via PR #86 (now live on GitHub Pages). That content
audits a pull request in the *21 Sats* repository and does not belong to the
doctoral estate record.

**Nothing has been deleted** — the estate's no-deletions rule holds even for
mistakes. Proposed cleanup, awaiting HgX's word: relocate the audit to the
21 Sats repository (Discussion, Wiki, board, Pages), then retire the copies
here by a superseding commit that records the move. Until then, this note is
the honest marker.

## CI state on `main` (checked 2026-12-20)

| Workflow | State |
|---|---|
| Validate | ✅ passing |
| Local Jarvis | ✅ passing |
| Pages build and deployment | ✅ passing |
| Secret scan (gitleaks) | ❌ failing — pre-existing findings (also failing 2026-11-17) |
| Links (lychee) | ❌ failing — pre-existing link failures |

These failures predate this update and are not introduced by it. They are
tracked for cleanup; no merge should claim all-green until they are resolved.

---

@basementjarvisu · basementjarvisunleashed@gmail.com
HGX Engineering · HGX Academy · Jarvis
