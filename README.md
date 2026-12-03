# script-analyzer

A standalone skill for dissecting a SCRIPT (a text/markdown file: an
in-house production-format script, a third-party script, or a plain
transcript) into a layered, precision analysis report — the text counterpart
of `video-analyzer`: that skill dissects the finished video, this one
dissects its script. It measures before it interprets: base numbers come
from a measurement tool, structural readings are tied to named frameworks,
and every claim points at a line or chapter with a verbatim quote and an
evidence label (`[TERBUKTI-TEKS]` / `[INFERENSI]` / `[TIDAK TERBACA]`).

The skill is written in Bahasa Indonesia. It consumes the measurement tool
of `script-forge` (lint / measure / contrast) rather than duplicating it;
it dissects scripts — writing them remains `script-forge`'s job.

**Prerequisite:** `script-forge` must be installed. The measurement tool
(`scripts/naskah_cek.py`) and the K1–K8 mode bands
(`references/mode-tutur.md` §4) both belong to script-forge; without it,
the in-house-format path of this skill does not run (only the ad-hoc
counting path for third-party scripts/transcripts remains).

## Contents

- `SKILL.md` — the skill (≈550 lines): precision rules adapted to text,
  four accepted input shapes, the 5-stage pipeline (intake → measure →
  observed-axis classification → layered reading → report), batch mode with
  author/channel profiles, and the 8-layer report format (evidence basis,
  measured base numbers, observed JENIS/MODE/REGISTER classification,
  structure & beats, hook & patterns, dialogue & voice, claim audit,
  findings & recommendations, plus gaps and sources).
- `references/kerangka-beat-skor.md` — named structure frameworks, beat
  mapping (present-strong / present-weak / absent, each with evidence),
  the 8-dimension evidence-based scoring engine (no score without a quoted
  line; bands marked [T], uncalibrated), and the effort/impact
  recommendation roadmap.
- `references/taksonomi-hook-naskah.md` — the 7-category hook taxonomy in
  its text form, madlib templates, textual pattern interrupts, and the CTA
  inventory and mechanics.
- `references/audit-klaim.md` — the claim-audit procedure: claim classes,
  source-marking assessment, cross-check steps against a fact sheet, a
  fiction consistency variant, and the falsification pass that actively
  searches for lines that refute the analyst's own reading.

## Version history

- **1.0.3** (2026-12-03) — review-round additions, from an Opus-led fix round against a combined three-lens critique: the claim audit gains step 7, a viewer-text leakage audit (internal IDs and working terms that would leak into on-screen text, using the same narrowed working-phrase patterns as script-forge's `bocor-internal` lint); layer (1) gains a reference-band comparison [T] (with the standing warning that "inside the mode band" is not a quality verdict, now prohibition 11); and the hook taxonomy's hook-window tempo follows the measured VO tempo instead of an assumed one.
- **1.0.2** (2026-12-02) — canonical naming: the paired skill's folder was
  renamed `pembentuk-naskah` → `script-forge`; every "(folder
  `pembentuk-naskah`)" qualifier removed — the installation prerequisite is
  now simply "script-forge". No rule changes.
- **1.0.1** (2026-12-02) — release hygiene: Tahap 1 tool commands now use
  the script-forge repo-relative path (`<script-forge>/scripts/naskah_cek.py`)
  instead of a machine-local workspace path; the script-forge installation
  prerequisite is stated explicitly in SKILL.md and this README; skill naming
  unified to "script-forge (folder `pembentuk-naskah`)". No rule changes.
- **1.0.0** (2026-12-02) — initial release: layered script dissection with
  measured base numbers, observed-axis classification, beat mapping,
  evidence-based 8-dimension scoring, claim audit with falsification pass;
  methods absorbed (rewritten, MIT) from open-source screenplay/story
  analysis skills.

## License

Proprietary — all rights reserved. See `LICENSE`.
