---
name: physgate
description: "Physics-gated scientific computing workflow: Socratic alignment, private local logs, frozen SPEC.md physics tests, isolated worktrees, and user-approved minimal-disclosure cross-family blind review."
category: development
risk: critical
source: self
source_type: self
source_repo: oldsixxiaolv/PhysGate
license: MIT
license_source: "https://github.com/oldsixxiaolv/PhysGate/blob/e66c7310ea65946ee1a47324458dadf098f58611/LICENSE"
date_added: "2026-11-30"
author: oldsixxiaolv
tags: [science, physics, research, verification, worktrees, blind-review]
---

# PhysGate — Turn AI into a Physicist

> **Iron Rule (Zero Exceptions)**: Violating the letter of this protocol violates its spirit. Manual invocation is intended via `/physgate` or `$physgate` (manual invocation only; never auto-trigger on unrelated tasks). At every human sign-off checkpoint marked `🛑 STAGE GATE`, **never advance to the next stage, never write production scientific code early, and never invoke external review CLIs before explicit user approval of both the exact sanitized file manifest and named providers**.

## Overview

PhysGate is a 7-stage gated workflow for bounded scientific computing and physics modeling micro-tasks. Coding agents frequently produce clean code that exits `0` while silently violating conservation laws, coordinate metric factors, or thermodynamic conventions. PhysGate prevents silent physical errors by separating private local assumption alignment (`.physgate_local/QA_RAW.md`, out of Git and off-provider by default), sanitized frozen physics contracts (`SPEC.md` + `PC-01..N`), isolated `git worktree` implementation (`TICKETS.md`), and user-approved minimal-disclosure cross-family read-only blind review (`REVIEW_BOARD.md`).

- **Focus on Scientific Micro-Tasks**: Decompose clear, bounded micro-tasks for tight human–AI collaboration. If the user's initial request is overly broad, narrow Stage 1 down to the single core verifiable micro-task first.
- **Private Local Evidence by Default**: Keep Q&A transcripts (`.physgate_local/QA_RAW.md` or a user-chosen redacted decision log) and complete raw execution logs strictly **local, gitignored, and off external providers** by default. Data restrictions and confidentiality **always** override audit completeness; a read-only CLI still transmits every file it reads to its model provider.
- **On-Demand Progressive Disclosure (Anti-Premature Coding)**: To prevent context pollution and premature coding, **only `Read` the `references/` and `assets/` files for the exact stage you are entering**—never preload all reference documents and templates upfront.

## When to Use

- Use when explicitly invoked (`/physgate` or `$physgate`) for a scientific computing, numerical modeling, or physical diagnostics micro-task that requires aligning definitions, units, confidentiality boundaries, and assumptions against literature before coding.
- Use when the task requires non-circular automated physics constraint tests (conservation laws, dimensional consistency, limiting regimes, or external standard cross-checks) and user-approved cross-family read-only blind peer review.
- **Do not use** for quick exploratory plotting, general web/CRUD software development, or tasks that do not require human stage gates or physics-constraint verification (use a general coding or plotting skill instead).

## Prerequisites

- **Git repository** in the target workspace (required for Stage 4 integration branch and isolated `git worktree` slices).
- **Declared runtime environment** (e.g., Python `>= 3.10` with `pytest` in `venv`/`conda`/`uv`) for executing automated physics constraint tests in Stages 4, 6, and 7.
- **User-approved external read-only reviewer CLIs (`>= 2` distinct foundation model families)** configured and explicitly approved by the user at `🛑 GATE 4` before Stage 5 dispatch (e.g., `codex exec -s read-only`, `gemini`, `claude -p --permission-mode plan`, or `opencode --agent plan` including local/self-hosted models for restricted workflows).

---

## Stage Overview & Hard Gates

| Stage | Core Actions | On-Demand Reference | Hard Stage Gate & Completion Criteria |
| :--- | :--- | :--- | :--- |
| **Stage 1**<br>Dual-Register Socratic Questioning | Inspect reference literature and workspace facts; ask open-ended questions (**no recommended answers, no multiple-choice or `(a)/(b)` menus**; every question has **Technical + Plain-Language** registers); identify data/paper confidentiality restrictions; log Q&A locally in gitignored `.physgate_local/QA_RAW.md` (or a user-chosen redacted decision log) | [`./references/01-socratic-questioning.md`](./references/01-socratic-questioning.md) | `🛑 GATE 1`: **Stop immediately after each round of questions** and wait for the user to answer item by item.<br>**Done when**: Task boundaries, confidentiality restrictions, literature conflicts, and hidden assumptions are decided by the user and logged locally. |
| **Stage 2**<br>Initial Research Design Review | Present the complete initial research design in **both Technical and Concise Plain-Language** registers, plus **rejected alternatives and why** (logged locally) | Same (`01`, Section 4) | `🛑 GATE 2`: **Stop immediately after presenting** and wait for user approval or revisions.<br>**Done when**: The user explicitly approves the research design direction (or revisions have been re-reviewed and approved). |
| **Stage 3**<br>Physics Constraints & Contract Freeze | **3a** Propose candidate first-principles physics constraints (`PC-01..N`) and ask the user to edit/supplement;<br>**3b** Present the **final research design + sanitized physics constraints table** for sign-off;<br>**3c** Freeze sanitized `SPEC.md` (self-contained, no private chat dumps), seal local `.physgate_local/QA_RAW.md` (out of Git, off-provider by default), and echo paths | [`./references/02-constraints-spec-tickets.md`](./references/02-constraints-spec-tickets.md)<br>[`./assets/SPEC.template.md`](./assets/SPEC.template.md) | `🛑 GATE 3a`: **Stop after presenting candidate constraints**.<br>`🛑 GATE 3b`: **Stop after presenting final design + constraints**.<br>**Done when**: Sanitized `SPEC.md` is frozen on disk, local evidence is sealed under `.physgate_local/`, and paths are echoed. |
| **Stage 4**<br>Lightweight Slicing, Worktree Implementation & Self-Check | Generate `TICKETS.md` (**2–4 vertical slices**); commit `SPEC.md` and `TICKETS.md` on a new integration branch (keeping `.physgate_local/` and restricted data gitignored); before passing any paper/dataset path to an implementation sub-agent, name its provider and obtain user approval; **implement each slice in an isolated `git worktree`**, merge, codify every `PC-XX` into non-circular automated tests, save raw logs locally, and prepare a sanitized test summary | Same (`02`, Sections 3–5)<br>[`./assets/TICKETS.template.md`](./assets/TICKETS.template.md) | **Internal Verification Gate**:<br>**Done when**: All `TICKETS.md` slices are merged, first-pass outputs exist, and **all automated physics constraint tests empirically PASS with local logs saved**. |
| **Stage 5**<br>Pre-Dispatch Approval, Cross-Family Blind Review & Clerk Synthesis | **5a** Present **named reviewer providers**, **exact minimal sanitized file manifest** (`SPEC.md` and `PC-XX` tests are non-removable; private transcripts, restricted datasets/papers, and raw logs excluded by default), and **Audit Scope** (**Full Literature/Data Audit** vs. **Limited Contract+Code Audit** — requiring explicit user acceptance when materials are withheld);<br>**5b** Initialize `REVIEW_BOARD.md`; dispatch **explicitly read-only** parallel blind audits to approved `>= 2` **pairwise distinct foundation model families** using **only approved files**; archive raw outputs locally; spawn a non-voting **Clerk sub-agent** to synthesize verbatim joint action items and surface **Residual Limitations** | [`./references/03-independent-review.md`](./references/03-independent-review.md)<br>[`./assets/REVIEW_BOARD.template.md`](./assets/REVIEW_BOARD.template.md) | `🛑 GATE 4` (**Pre-Dispatch Approval**): **Stop before invoking ANY external CLI** until the user explicitly approves the exact sanitized file list, named providers, and Full vs. Limited audit scope.<br>**Fail-Closed Breaker**: If any approved seat fails, times out, or has a duplicate/unknown base family, **abort immediately—never roleplay**.<br>**Done when**: Raw audits, Clerk synthesis, and **Residual Limitations** are surfaced to the researcher (never labeling a Limited Audit as "Full Physics Audit Passed"). |
| **Stage 6**<br>First Remediation, Re-Audit & Human Review | Fix tests and solver per joint action items (never relax `SPEC.md` tolerances); re-dispatch read-only verification reusing prior `🛑 GATE 4` approval if the file list & providers are unchanged (stopping at `🛑 GATE 4` if any new file or provider is added; tracing cross-file impacts across all approved files); **re-run all physics tests and paste real output**; submit to user | Same (`03`, Section 5) | `🛑 GATE 5`: **Stop immediately after submitting** fixes, re-audit receipts, residual limitations, and real test logs; wait for user review.<br>**Done when**: The user provides supplementary physical conditions, revisions, or final sign-off. |
| **Stage 7**<br>Human Amendments & Final Verified Delivery | Log Stage 6–7 amendments locally in `.physgate_local/QA_RAW.md` (out of Git, off-provider by default); update sanitized `SPEC.md` and add automated tests; apply fixes and pass read-only re-audit within the approved manifest (re-approving at `🛑 GATE 4` if expanded); **re-run the entire physics test suite and paste passing results** | Same (`03`, Section 6) | **Final Closure Criteria**: Every user-added physical condition is enforced by automated tests, changes pass approved blind re-audit, and **all physics tests empirically pass**. |

---

## Execution Protocol (Mandatory for Main AI)

1. **On Invocation (`/physgate` or `$physgate`)**: Inspect objective facts in the user's referenced papers and workspace first; **`Read` ONLY** [`./references/01-socratic-questioning.md`](./references/01-socratic-questioning.md); initialize private local logging under `.physgate_local/` (recording `Round 0` locally, never staging it in Git); post **Stage 1** Round 1 dual-register open questions (including data/literature confidentiality boundaries), then **stop immediately and wait for the user to answer item by item**.
2. **On Every Subsequent User Reply**: Update the private local log first (verbatim or redacted per user preference); verify the current stage's **Done when** criteria in the table above—if unmet, stay in the current stage and keep aligning; if met, announce the transition, `Read` only that stage's referenced files, and stop immediately at every `🛑 STAGE GATE`.

---

## High-Risk Red Flags & Anti-Rationalization Checklist

| Common Rationalization | PhysGate Iron Rule (Reality) |
| :--- | :--- |
| "Adding a recommended default or `(a)/(b)` binary choice saves the user time." | **Never offer recommended answers or any option menu.** Ask dual-register open-ended questions so the researcher decides in their own words. |
| "The paper probably assumes steady-state / hydrostatic / linear interpolation—I'll decide for them." | **Never silently invent hidden assumptions.** Any literature conflict or unspecified premise requires another open questioning round. |
| "The user just replied on physics constraints; I'll write `SPEC.md` and start coding right away." | **Never skip `GATE 3b`.** Present the final research design + physics constraints table and obtain explicit sign-off before freezing `SPEC.md`. |
| "Let's commit `QA_RAW.md` and raw logs to Git so everything is tracked together." | **Keep transcripts and complete raw logs private, local, and gitignored under `.physgate_local/` by default.** Commit only sanitized `SPEC.md` and `TICKETS.md` unless the user explicitly asks to commit a redacted log. |
| "The external CLI is `--read-only`, so it's safe to feed it all datasets, papers, chat logs, and full logs." | **Read-only still transmits every file read to the remote provider!** Never invoke an external CLI without explicit `🛑 GATE 4` approval of the exact minimal sanitized file list, named providers, and Full vs. Limited audit scope; confidentiality always overrides completeness. |
| "We withheld papers/data for privacy, and the code+tests passed review—let's report 'Full Physics Audit Passed'." | **Never misrepresent a Limited Audit as a Full Literature/Data Physics Audit.** Explicitly record and surface all **Residual Limitations** in `REVIEW_BOARD.md` before Stage 5 can close; never drop `SPEC.md` or `PC-XX` physics tests. |
| "Splitting this 200-line script into 8 micro-tickets looks more disciplined." | **Never over-fragment.** Keep `TICKETS.md` strictly to **2–4** dependency-ordered vertical slices. |
| "The user is in a rush for tomorrow's group meeting—let's skip Stage 5 blind review or re-audit." | **Never skip cross-family blind review, re-audits, or any stage gate under time pressure.** |
| "External reviewer CLI failed or shares a model family—I'll spawn local sub-agents to roleplay." | **Roleplaying reviewers is strictly forbidden.** If an external reviewer fails, times out, or has a duplicate/unknown family, **abort immediately and report honestly**. |
| "I'll attach a brief summary explaining how careful my implementation is when sending to reviewers." | **Never contaminate blind review inputs.** Send only the user-approved sanitized file manifest + neutral audit prompt—zero summaries, self-praise, or leading questions. |
| "I only tweaked one constant / boundary line—no need to re-run all tests or check untouched files." | **Every code or constraint change requires re-running the entire physics test suite and re-auditing across the full approved sanitized code/test manifest + `git diff`**, never relaxing `SPEC.md` tolerances. |

---

## Examples

Illustrative invocation and privacy-gated Stage 1 -> Stage 5 handoff (illustrative workflow behavior, not a measured live run):

```text
User request: /physgate Compute deep-ocean Brunt-Vaisala frequency N^2(z) and 0-700 m OHC from proprietary cruise profile ./data/cruise_ctd.nc following TEOS-10 conventions.
Inputs: ./data/cruise_ctd.nc (restricted), reference equations in ./docs/
Expected result:
  1. Stage 1 logs Round 0 locally under gitignored .physgate_local/QA_RAW.md (or redacted decision log) without writing solver code, asks Technical + Plain-Language questions on reference pressure, salinity scale, integration bounds, and marks ./data/cruise_ctd.nc as Restricted — Local-Only, then stops at GATE 1.
  2. After GATE 1 -> GATE 2 -> GATE 3a -> GATE 3b sign-off, Main AI freezes sanitized SPEC.md, commits SPEC.md and TICKETS.md only (keeping .physgate_local/ and restricted data out of Git), implements 2-4 git-worktree slices, and passes synthetic-fixture physics tests locally.
  3. At Stage 5a (GATE 4), Main AI lists the named external providers and minimal sanitized files (SPEC.md, TICKETS.md, solver code, synthetic-fixture physics tests—explicitly excluding .physgate_local/QA_RAW.md, ./data/cruise_ctd.nc, and raw logs) and waits for explicit user approval before dispatching read-only blind audits.
```

## Limitations

- **Requires `>= 2` distinct external reviewer model families for Stage 5**: If only one model family is available or an approved external reviewer CLI fails/times out, Stage 5 halts fail-closed rather than substituting a same-family or simulated review.
- **Not suited for one-shot autonomous generation**: Human sign-off at `GATE 1`, `GATE 2`, `GATE 3a`, `GATE 3b`, `GATE 4`, and `GATE 5` is mandatory; unattended batch runs cannot complete the protocol.
- **Does not replace physical ground-truth validation or experimental data**: Automated physics constraint tests catch unit, conservation, boundary, and discretization defects, but remain bounded by the equations and tolerances frozen in `SPEC.md`.
- **Git worktree requirement**: Stage 4 assumes a Git-initialized workspace with permission to create local branches and worktrees.

## Safety and Side Effects

- **Private local files (gitignored by default)**: Creates and updates `.physgate_local/QA_RAW.md` (verbatim or redacted per user preference), `.physgate_local/logs/`, and `.physgate_reviews/` locally without staging them in Git or exposing them to external providers by default.
- **Tracked workspace files & Git state**: Writes sanitized `SPEC.md`, `TICKETS.md`, `REVIEW_BOARD.md`, solver code, and automated physics tests on a dedicated local integration branch using temporary `git worktree` directories; never pushes to remote repositories unless the user explicitly asks outside this protocol.
- **Explicitly gated external CLI calls & data egress**: Because read-only CLIs still transmit every file they read to their model provider, Stage 5 and Stage 6/7 re-audits require explicit `🛑 GATE 4` user approval of the **named providers** and **exact minimal sanitized file list** before dispatch. Restricted datasets, unpublished papers, unredacted transcripts, and raw logs are excluded by default; confidentiality always overrides audit completeness.

## Sources and Related Skills

- **Canonical repository**: [oldsixxiaolv/PhysGate](https://github.com/oldsixxiaolv/PhysGate) (pinned commit `e66c7310ea65946ee1a47324458dadf098f58611`, MIT License retained in [`./LICENSE`](./LICENSE)).
- **Related skills in catalog**: Complements domain data/library skills such as `claude-scientific-skills`, `scientific-writing`, `weather-data-reproducibility`, and `using-git-worktrees` by adding human-gated Socratic alignment, private local evidence, non-circular physics constraint contracts, and user-approved minimal-disclosure cross-family blind review.
