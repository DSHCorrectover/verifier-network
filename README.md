# Verifier Network — the judgment-layer contributor network

**Correctover's verdict data (42,163-server census · 229,827 security vectors · Ed25519 divergence matrix · FIRST_SEEN family) is verified by the community, for the community.** This is the operating portal: pick a task from the catalog, run it on your own infrastructure, submit the record, get permanent public credit. No payment is requested or offered in either direction — credit is the entire compensation.

## How it works (Study → Run → Submit → Credit)

1. **Pick a task** from the catalog below — every task is a published, replayable artifact (fixed vectors + deterministic commands + SHA-256 anchors).
2. **Run it** on your infrastructure. Your environment, your machine, your result.
3. **Submit** a Verification Record issue (use the template — the four anchors are mandatory).
4. **Credit**: accepted records land in the per-family conformance ledger with your name/handle and artifact link, permanently. Discovering a divergence gets you credited as the discovering party.

## Task Catalog (v1)

| # | Family | What you verify | Difficulty | Vector home |
|---|---|---|---|---|
| T1 | **Ed25519 small-order divergence** | Cross-library verdict matrix: does your verifier accept the small-order forgery? (RFC 8032 §8.8) | ★★ | DSHCorrectover/verifier-divergence-corpus |
| T2 | **FIRST_SEEN (CG-FS/1)** | Grant-time manifest snapshot vs current tools — BOUND / DRIFT / UNVERIFIABLE | ★ | DSHCorrectover/mcp-trust-failopen |
| T3 | **Session-as-Identity** | Does your framework bind sessions to subjects? 4-scenario dynamic loop | ★★★ | DSHCorrectover/mcp-session-audit |
| T4 | **Census snapshot re-hash** | Re-run sha256 + row counts on the published census snapshot; confirm the anchor | ★ | pandora-box data + DOI archive |
| T5 | **ECR recovery-admission vectors** | Six-dimensional admission verdicts on your runtime | ★★★ | DSHCorrectover/ccs-conformance-vectors |

New families are added as they ship. Highest-value contribution: **your verifier disagrees with our published matrix** — we re-check, the corpus gets updated, you are the discovering party.

## Intake

Open a **Verification Record** issue (template enforces the four anchors: command / commit / environment / raw result). We re-check every submission before ledgering. Honest negative results are first-class contributions.

## For buyers

If you are here because you need independently verifiable agent-behavior data (detection calibration, supply-chain diligence, audit evidence): see the product surface at correctover.pages.dev (Verdicts Feed / Census API / dataset licensing) — sample packs available.

## Semantics

- Attribution is explicit and permanent; we do not re-publish your record under our name.
- Credit is not endorsement, either direction.
- No financial terms, ever, until a paid program is announced separately (never retroactive).
- Family definitions CC0; checkers MIT.

*Maintained by Guigui Wang | Correctover — independent verification data. Vectors replayable without us.*
