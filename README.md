<div align="center">

# 🔵 J.A.R.V.I.S.

### Joint Ambient Ready Variance Intelligence System

**A formally specified, empirically validated, human-governed agent control plane —
built in the open, proven phase by phase.**

[![Validate](https://github.com/basementjarvisunleashed-a11y/jarvis-estate/actions/workflows/validate.yml/badge.svg)](https://github.com/basementjarvisunleashed-a11y/jarvis-estate/actions/workflows/validate.yml)
[![Local Jarvis](https://github.com/basementjarvisunleashed-a11y/jarvis-estate/actions/workflows/local-jarvis.yml/badge.svg)](https://github.com/basementjarvisunleashed-a11y/jarvis-estate/actions/workflows/local-jarvis.yml)
[![License: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![License: CC BY 4.0](https://img.shields.io/badge/papers%20%26%20docs-CC%20BY%204.0-lightgrey.svg)](LICENSE-CC-BY-4.0)
[![Estate](https://img.shields.io/badge/estate-1.2.1-0a66c2.svg)](VERSION)

[**🌐 Live site**](https://basementjarvisunleashed-a11y.github.io/jarvis-estate/) ·
[**📚 Repository index**](INDEX.md) ·
[**🧾 Evidence ledger**](EVIDENCE.md) ·
[**🗺️ Doctoral roadmap**](formal-spec/ROADMAP.md) ·
[**🛠️ Build your own Jarvis**](BUILD-YOUR-OWN-JARVIS.md)

**HGX Engineering · HGX Academy · Jarvis** — operator: **HgX**

</div>

---

> Most personal-AI projects claim. This one **proves**.
> Every claim in this repository carries its evidence, in one of three states —
> **PROVEN** (it happened, evidence attached), **VERIFIED** (true now, checked at a
> stated time), or **TRACKED** (committed, not yet proven). Nothing is asserted
> without it. See [`EVIDENCE.md`](EVIDENCE.md).

## What Jarvis is

J.A.R.V.I.S. is a personal intelligence system with a doctoral spine: a cloud
sovereign (**Cloud JARVIS**), a local build on the operator's own machine
(**Local Jarvis**, Kali Linux — [`local-jarvis/`](local-jarvis/README.md)), a
chief-of-staff coordination layer over specialist worker bots, and — underneath
all of it — a formal specification programme that turns doctrine into
machine-checked proof.

The end-state claim is deliberately narrow and defensible:

> **A formally specified, empirically validated, human-governed agent control plane.**

That is a stronger claim than "we built a personal AI assistant" — and this
repository is the evidence package for it, assembled as University of Toronto
PhD application material at admissions-level standard.

## Doctoral programme — honest status

The **Roadmap to Fix the Missing Formalisms** ([`formal-spec/ROADMAP.md`](formal-spec/ROADMAP.md))
closes six gaps: formal state machine, invariant verification, consistency
model, idempotency guarantees, security-boundary formalism, and router
optimality. **No phase advances without HgX's explicit consent.**

| Phase | Objective | Status |
|---:|---|---|
| 0 | Freeze contracts — canonical specification | ✅ Closed 2026-10-19 |
| 1 | Formalize state machine — model-checked proof (TLC) | ✅ Closed 2026-10-20 |
| 2 | Verify invariants — L1 83/83, L2 10/10, L3 10/10, crosscheck 12/12 | ✅ Closed 2026-10-21 |
| 3 | Consistency model — L2 42/42, L3 80/80 chaos | ✅ Closed 2026-10-21 |
| 4 | Idempotency — L2 20/20, L3 15/15, 35 claims | ✅ Closed 2026-10-21 |
| 5 | Security boundaries — L2 93/93, L3 34/34, 0 findings, 146/146 claims | ✅ Closed 2026-10-22 |
| 6 | **Router Optimality** — measured routing policy | 🔬 **Open** — stages 1–2 done; tracking [#53](https://github.com/basementjarvisunleashed-a11y/jarvis-estate/issues/53) |
| 7 | Doctoral evidence package — one defensible thesis | ⏳ Gated on HgX's word |

Phase evidence lives in [`formal-spec/tests/`](formal-spec/tests/) and
[`formal-spec/proofs/`](formal-spec/proofs/); the ledger of record is
[`EVIDENCE.md`](EVIDENCE.md).

## Architecture at a glance

| Layer | What it is | Where |
|---|---|---|
| **Doctrine** | Four white papers: I Vision v1.2 · II Technical v1.1 · III Front end v1.1 · IV Roadmap to proof v1.1 (110 pp.) | [`papers/`](papers/README.md) |
| **Formal spec** | Contracts (glossary, event vocabulary v1.0.0), TLA+ state machine + TLC config, proofs, phase tests | [`formal-spec/`](formal-spec/ROADMAP.md) |
| **Cloud JARVIS** | The cloud brain and sovereign; chief of staff over specialist worker bots | [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md) |
| **Local Jarvis** | Kali Linux laptop stack: local brains, router, voice loop, REA. Placeholders only, not auto-started | [`local-jarvis/`](local-jarvis/README.md) |
| **Skills** | Eight public roles: betting-engine, bitcoin-x-memes, gameday-bot, overlord-bot, tax-bot, team-deployment, tickler-bot, usage-router | [`skills/`](skills/) |
| **Watchtower** | Honest uptime monitor; live states in its `STATUS.md` | [`watchtower/`](watchtower/README.md) |
| **Academy / Course** | OPERATOR PRIME, taught by HGX Academy (below) | [`course/`](course/README.md) · [`academy/`](academy/README.md) |
| **Chronicle** | Dated release logs, audits, stability scores — nothing deleted, ever | [`release-log/`](release-log/) · [`audits/`](audits/TEMPLATE.md) · [`scores/`](scores/README.md) |

Full map: [`INDEX.md`](INDEX.md). Versioning law: [`VERSIONING.md`](VERSIONING.md)
— versions only move forward. Current estate version: **1.2.1** ([`VERSION`](VERSION)).

## HGX Academy — OPERATOR PRIME (1.0 locked)

**1.0 = the course + all open-source hardware used in the course + the bracelet,
all open source** — locked 2026-11-04. The bracelet is one device in 1.0, not
the whole of 1.0.

- **15 modules** M0–M14 · **50 labs** L1–L50 (all locked for 1.0; L20 mid-course
  capstone, L50 Year Capstone Final Defence) · hardware H1–H30 · Project 25 ·
  21 checkpoints · assessment 40/25/15/20.
- Start here: [`BUILD-YOUR-OWN-JARVIS.md`](BUILD-YOUR-OWN-JARVIS.md) ·
  [course index](course/README.md) · [course website](https://basementjarvisunleashed-a11y.github.io/jarvis-estate/course/)
- Teaching gate: nothing reaches students until HgX approves the exact content
  for that use **and** a cohort locks.

## Sibling projects — separate, on purpose

HGX Engineering builds more than one thing. These are **separate projects with
separate repositories**; this estate does not absorb them, and they do not
absorb the estate.

| Project | What it is |
|---|---|
| [**21 Sats — Lightning Blackjack**](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack) (HGX Arcade) | Bitcoin-only, sats-only, open-source blackjack with a counting/prediction engine. Real sats are gated: the entire and only way to play with real sats is to run your own Bitcoin node + LND Lightning — no exceptions. Its frontend is built by a local LLM (Qwen4-35B in Unsloth Studio) under a documented status-sync handshake with Jarvis. |
| [**HGX Engineering profile**](https://github.com/basementjarvisunleashed-a11y/basementjarvisunleashed-a11y) | The front door to all HGX Engineering work: HGX Arcade, Jarvis Estate, HGX Academy. |

## Known gaps — stated, not hidden

Honesty is the house style, so the current gaps are on the front page:

- **Phase 6 is open.** Router optimality is being measured, not claimed.
- **CI is not all-green on `main`.** Validate and Local Jarvis pass; the
  **Secret scan (gitleaks)** and **Links (lychee)** workflows currently fail on
  pre-existing findings (first seen before this README; tracked for cleanup,
  not papered over).
- **A misplaced audit page.** `pr62-audit.html` (merged in PR #86, 2026-12-20)
  audits a *21 Sats* pull request and landed in this repository by mistake. It
  is retained — this estate deletes nothing — pending HgX's word on relocation
  to the 21 Sats repository. See
  [`docs/estate-status-2026-12-20.md`](docs/estate-status-2026-12-20.md).
- **Paper downloads.** Dropbox share links in [`papers/`](papers/README.md)
  currently answer with a login page (checked 2026-10-27); in-repo text is the
  readable source until the shares are reminted.
- **GitLab mirror** is staged and blocked on token handover
  ([#8](https://github.com/basementjarvisunleashed-a11y/jarvis-estate/issues/8)).

## Contribute

Read [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md),
and [`SECURITY.md`](SECURITY.md). House rules: no deletions, a pull request for
every change, no secrets in public, evidence for every claim. Citation:
[`CITATION.cff`](CITATION.cff).

## Licence

Code: [MIT](LICENSE). Papers and documentation: [CC BY 4.0](LICENSE-CC-BY-4.0).

---

<div align="center">

**J.A.R.V.I.S. — Joint Ambient Ready Variance Intelligence System**
HGX Engineering · HGX Academy · Jarvis

@basementjarvisu · basementjarvisunleashed@gmail.com

</div>
