---
name: physgate
description: "Manual-only (/physgate, $physgate) physics-gated workflow: Socratic alignment, private local logs, fresh SPEC.md physics tests, isolated blind review, and code walkthrough."
disable-model-invocation: true
category: development
risk: critical
source: self
source_type: self
source_repo: oldsixxiaolv/PhysGate
license: MIT
license_source: "https://github.com/oldsixxiaolv/PhysGate/blob/e525a179c4ab46851769e702b74cb6f65ca33c3d/LICENSE"
date_added: "2026-11-30"
author: oldsixxiaolv
tags: [science, physics, research, verification, worktrees, blind-review]
---

# PhysGate — Turn AI into a Physicist

> **Iron Rule (Zero Exceptions)**: Violating the letter of this protocol violates its spirit. Implicit auto-invocation is locked off via `disable-model-invocation: true` and `allow_implicit_invocation: false` in [`./agents/openai.yaml`](./agents/openai.yaml) (manual invocation only via `/physgate` or `$physgate`). At every human sign-off checkpoint marked `🛑 STAGE GATE`, **never advance to the next stage, never write production scientific code early, and never invoke external review CLIs before explicit user approval of exact hashed files and named providers**.

## Overview

PhysGate is a 7-stage gated workflow for bounded scientific computing and physics modeling micro-tasks. Coding agents frequently produce clean code that exits `0` while silently violating conservation laws, coordinate metric factors, or thermodynamic conventions. PhysGate prevents silent physical errors by separating private local assumption alignment (`.physgate_local/QA_RAW.md`, gitignored in Stage 1 and off external providers by default), sanitized frozen physics contracts (`SPEC.md` + fresh-execution `PC-01..N` tests), isolated `git worktree` implementation (`TICKETS.md`), process-isolated cross-family read-only blind review (`REVIEW_BOARD.md`), and a mandatory Stage 6 human code-reading & library-call walkthrough.

- **Focus on Scientific Micro-Tasks & Human Code Ownership**: Decompose bounded micro-tasks so the researcher can read and own every line of scientific code. Automated physics tests and blind AI audits are a safety net—**never a substitute for reading your own code and verifying library semantics**.
- **Private Local Evidence & Host-Provider Honesty**: Immediately gitignore `.physgate_local/` and user-declared restricted paths in **Stage 1** before writing `Round 0`. On a cloud-hosted Main AI, **do not open Restricted workspace files** before the user classifies disclosure boundaries; "off-provider" means never sent to external providers, and files restricted even from the host provider remain unopened.
- **Process-Enforced Isolation & Progressive Disclosure**: External reviewer and CLI Clerk processes launch only inside an **isolated per-seat staging directory** containing pure copies of that seat's approved files—never `<project_root>`. **Only `Read` the `references/` and `assets/` files for the exact stage you are entering** (Gate map: `GATE 1` → `GATE 2` → `GATE 3a/3b` → `GATE 4` → `GATE 5`).

## When to Use

- Use when explicitly invoked (`/physgate` or `$physgate`) for a scientific computing, numerical modeling, or physical diagnostics micro-task that requires aligning definitions, units, disclosure boundaries, and assumptions against literature before coding.
- Use when the task requires non-circular fresh-execution physics constraint tests (known-answer extreme regimes, conservation laws, dimensional consistency, or external standard cross-checks) and process-isolated cross-family read-only blind peer review.
- **Do not use** for quick exploratory plotting, general web/CRUD software development, or tasks that do not require human stage gates or physics-constraint verification (use a general coding or plotting skill instead).

## Prerequisites

- **Git repository** in the target workspace (required for Stage 1 ignore protection and Stage 4 integration branch + isolated `git worktree` slices).
- **Declared runtime environment** (e.g., Python `>= 3.10` with `pytest` in `venv`/`conda`/`uv`) for executing fresh automated physics constraint tests in Stages 4, 6, and 7.
- **User-approved external read-only reviewer CLIs (`>= 2` distinct foundation model families)** configured and explicitly approved at `🛑 GATE 4` before Stage 5 dispatch (e.g., `codex exec -s read-only`, `gemini`, `grok --permission-mode plan`, `claude -p --permission-mode plan`, or `opencode --agent plan` including local/self-hosted models—each seat must belong to a different base model family from your Main AI and from each other).

---

## Stage Overview & Hard Gates

| Stage | Core Actions | On-Demand Reference | Hard Stage Gate & Completion Criteria |
| :--- | :--- | :--- | :--- |
| **Stage 1**<br>Dual-Register Socratic Questioning | Before reading any workspace PDF/dataset/log, ask the researcher to classify file disclosure (`Public / Sanitized / Restricted`); ignore `.physgate_local/` and restricted paths first; ask open-ended **Technical + Plain-Language** questions (**no recommended answers or `(a)/(b)` menus**); log locally in `.physgate_local/QA_RAW.md` (verbatim or redacted) | [`./references/01-socratic-questioning.md`](./references/01-socratic-questioning.md) | `🛑 GATE 1`: **Stop immediately after each round of questions** and wait for the user to answer item by item.<br>**Done when**: Disclosure boundaries, task scope, literature conflicts, and hidden assumptions are decided by the user and logged locally. |
| **Stage 2**<br>Initial Research Design Review | Present the complete initial research design in **both Technical and Concise Plain-Language** registers, plus **rejected alternatives and why** (logged locally) | Same (`01`, Section 4) | `🛑 GATE 2`: **Stop immediately after presenting** and wait for user approval or revisions.<br>**Done when**: The user explicitly approves the research design direction (or revisions have been re-reviewed and approved). |
| **Stage 3**<br>Physics Constraints & Contract Freeze | **3a** Propose candidate first-principles physics constraints (`PC-01..N`, grounded in known-answer & extreme-regime falsification) and invite the user to keep 1–2 private holdout tests off-AI;<br>**3b** Present the **final design + sanitized constraints table** for sign-off;<br>**3c** Freeze sanitized `SPEC.md`, seal local `.physgate_local/QA_RAW.md` (out of Git, off-provider), and echo paths | [`./references/02-constraints-spec-tickets.md`](./references/02-constraints-spec-tickets.md)<br>[`./assets/SPEC.template.md`](./assets/SPEC.template.md) | `🛑 GATE 3a`: **Stop after presenting candidate constraints**.<br>`🛑 GATE 3b`: **Stop after presenting final design + constraints**.<br>**Done when**: Sanitized `SPEC.md` is frozen on disk, local log is sealed under `.physgate_local/`, and paths are echoed. |
| **Stage 4**<br>Lightweight Slicing, Worktree Implementation & Self-Check | Generate `TICKETS.md` (**2–4 vertical slices**); commit `SPEC.md` and `TICKETS.md` only; obtain named-provider + exact-file consent before giving any paper/data path to slice sub-agents; implement each slice in an isolated `git worktree` using explicit `git add -- <paths>` and pre-merge file audits; codify every `PC-XX` into fresh-execution non-circular tests (synthetic/public fixtures mandatory when inputs are restricted) *(Stage 4 performs no external review dispatch; next human stop is Stage 5 `GATE 4`)* | Same (`02`, Sections 3–5)<br>[`./assets/TICKETS.template.md`](./assets/TICKETS.template.md) | **Internal Verification Gate**:<br>**Done when**: All `TICKETS.md` slices pass pre-merge checks and merge, first-pass outputs exist, and **all automated physics tests execute the current solver freshly and empirically PASS**. |
| **Stage 5**<br>Pre-Dispatch Approval, Isolated Blind Review & Clerk Synthesis | **5a** Present **named reviewer & Clerk providers**, **exact per-seat sanitized file list + content hashes** (confidentiality refusal always overrides core items; never name withheld paths in dispatch prompts), and **Audit Scope** (**Full Literature/Data Audit** requiring primary papers + raw data vs. **Limited Contract+Code Audit**);<br>**5b** Copy approved files into an **isolated per-seat staging directory** (never `<project_root>`), run no-repo preflight (`--version`/`models`) and parallel blind audits across `>= 2` **pairwise distinct foundation model families**; have the approved non-voting **Clerk** synthesize verbatim action items and surface **Residual Limitations** | [`./references/03-independent-review.md`](./references/03-independent-review.md)<br>[`./assets/REVIEW_BOARD.template.md`](./assets/REVIEW_BOARD.template.md) | `🛑 GATE 4` (**Pre-Dispatch Approval**): **Stop before invoking ANY external CLI** until the user explicitly approves named reviewers, Clerk seat, exact files + hashes, and Full vs. Limited scope.<br>**Fail-Closed Breaker**: If any approved seat fails, times out, or has duplicate/unknown base family, **abort immediately—never roleplay**.<br>**Done when**: Raw audits, Clerk synthesis, and **Residual Limitations** are surfaced to the user. |
| **Stage 6**<br>First Remediation, Re-Audit & Human Code Walkthrough | Fix tests and solver per joint action items (never relax `SPEC.md` tolerances); whenever approved file bytes change, new files are added, or providers change, **re-confirm `GATE 4`** and re-dispatch into fresh isolated staging directories with `git diff -- <approved paths>` (re-reading all approved files in staging); re-run all physics tests; present a **Human Code-Reading & Library-Call Walkthrough** (`A-01..N` → `file:line`) and invite the researcher to run any private holdout tests | Same (`03`, Section 5) | `🛑 GATE 5`: **Stop immediately after submitting** fixes, re-audit receipts, residual limitations, real test logs, and code walkthrough; wait for user review.<br>**Done when**: The researcher verifies code/holdout tests and provides supplementary conditions, revisions, or final sign-off. |
| **Stage 7**<br>Human Amendments & Final Verified Delivery | Append Stage 6–7 amendments locally in `.physgate_local/QA_RAW.md` (out of Git, off-provider); update sanitized `SPEC.md` and tests; apply fixes, re-confirm `GATE 4` for changed bytes, pass isolated read-only re-audit, and **re-run the entire physics test suite freshly** before final delivery | Same (`03`, Section 6) | **Final Closure Criteria**: All user-added conditions are tested freshly, changed bytes pass approved isolated re-audit, and **all physics tests empirically pass**. |

---

## Execution Protocol (Mandatory for Main AI)

1. **On Invocation (`/physgate` or `$physgate`)**: **`Read` ONLY** [`./references/01-socratic-questioning.md`](./references/01-socratic-questioning.md); ensure `.physgate_local/` is gitignored (via `.gitignore` or `.git/info/exclude`) before writing `Round 0`; **do not open workspace PDFs, datasets, or logs before the user classifies their disclosure class**; post **Stage 1** Round 1 dual-register open questions (starting with disclosure classification + initial scientific questions grounded in text the user supplied), then **stop immediately and wait for the user**.
2. **On Every Subsequent User Reply**: Update `.physgate_local/QA_RAW.md` first (adding any user-declared restricted paths to ignore rules immediately); check the current stage's **Done when** criteria—if unmet, stay in the current stage; if met, announce the transition, `Read` only that stage's referenced files, and stop immediately at every `🛑 STAGE GATE`.

---

## High-Risk Red Flags & Anti-Rationalization Checklist

| Common Rationalization | PhysGate Iron Rule (Reality) |
| :--- | :--- |
| "Adding a recommended default or `(a)/(b)` binary choice saves the user time." | **Never offer recommended answers or any option menu.** Ask dual-register open-ended questions so the researcher decides in their own words. |
| "Let me open the user's PDFs/datasets first to save a round of questions." | **Never open workspace papers, datasets, or logs before the user classifies their disclosure class** (a cloud Main AI read is already provider egress). |
| "The external CLI is `--read-only`, so launching it in `<project_root>` with a prompt rule is safe." | **Never root an external reviewer or Clerk CLI at `<project_root>`!** Stage pure copies of only that seat's approved files into an isolated directory, and never name excluded paths in the prompt. |
| "`SPEC.md` and `PC-XX` are non-removable, so I'll send them even though a fixture has restricted data." | **Confidentiality refusal ALWAYS overrides the non-removable core.** Sanitize or swap in synthetic fixtures first; if a file cannot be sanitized, withhold it and refuse Full certification. |
| "We withheld papers/data for privacy, and the code+tests passed—let's call it 'Full Physics Audit Passed'." | **Never mislabel a Limited Audit as a Full Literature/Data Audit.** Only primary papers + raw data qualify as Full; surface all **Residual Limitations** before Stage 5 closes. |
| "The filenames didn't change in Stage 6, so I'll auto-dispatch `git diff` without re-checking `GATE 4`." | **Approval binds paths AND file bytes.** Any byte change in approved files, new path, or provider change re-triggers `GATE 4`; pass only sanitized `git diff -- <approved paths>` inside the isolated staging dir. |
| "All 66 unit tests passed, so the researcher doesn't need to read the solver code." | **No test suite replaces reading your own scientific code.** Stage 6 (`GATE 5`) must deliver a `file:line` equation & library-call walkthrough and encourage private researcher-held holdout tests. |
| "An existing `output.npz` is already on disk, so pytest can reuse it to run faster." | **Consuming a stale artifact without re-executing the current solver is a vacuous pass.** Every automated test must verify fresh solver execution. |
| "External reviewer CLI failed or shares a model family—I'll spawn local sub-agents to roleplay." | **Roleplaying reviewers is strictly forbidden.** If an external seat fails, times out, or has duplicate/unknown base family, **abort immediately and report honestly**. |

---

## Examples

Illustrative invocation and process-isolated Stage 1 -> Stage 6 handoff (illustrative workflow behavior, not a measured live run):

```text
User request: /physgate Compute deep-ocean Brunt-Vaisala frequency N^2(z) and 0-700 m OHC from proprietary cruise profile ./data/cruise_ctd.nc following TEOS-10 conventions.
Inputs: ./data/cruise_ctd.nc (restricted), reference equations in ./docs/
Expected result:
  1. Stage 1 gitignores .physgate_local/ before logging Round 0, does NOT open ./data/cruise_ctd.nc yet, asks Technical + Plain-Language questions on disclosure classification, reference pressure, salinity scale, and integration bounds, then stops at GATE 1.
  2. After GATE 1 -> GATE 2 -> GATE 3a -> GATE 3b sign-off, Main AI freezes sanitized SPEC.md, commits SPEC.md and TICKETS.md only (keeping .physgate_local/ and restricted paths gitignored), implements 2-4 git-worktree slices, and passes fresh synthetic-fixture physics tests locally.
  3. At Stage 5a (GATE 4), Main AI lists named reviewer & Clerk providers, exact per-seat files + SHA-256 hashes (SPEC.md, solver code, synthetic PC-XX tests), and Limited Contract+Code Audit scope; after approval, copies only approved files into isolated per-seat staging directories (never <project_root>) for blind review, then delivers Residual Limitations and a Stage 6 file:line code & library walkthrough at GATE 5.
```

## Limitations

- **Requires `>= 2` distinct external reviewer model families for Stage 5**: If only one model family is available or an approved external reviewer CLI fails/times out, Stage 5 halts fail-closed rather than substituting a same-family or simulated review.
- **Not suited for one-shot autonomous generation**: Human sign-off at `GATE 1`, `GATE 2`, `GATE 3a`, `GATE 3b`, `GATE 4`, and `GATE 5` is mandatory; unattended batch runs cannot complete the protocol.
- **Does not replace reading your own code or physical ground-truth validation**: Automated physics constraint tests catch unit, conservation, boundary, stale-cache, and discretization defects, but remain bounded by the equations in `SPEC.md` and must be paired with researcher code review and optional private holdout tests.
- **Git worktree requirement**: Stage 4 assumes a Git-initialized workspace with permission to create local branches and worktrees.

## Safety and Side Effects

- **Private local files (gitignored in Stage 1)**: Creates and updates `.physgate_local/QA_RAW.md` (verbatim or redacted per user preference), `.physgate_local/logs/`, and `.physgate_reviews/` locally without staging them in Git or exposing them to external providers by default.
- **Tracked workspace files & Git state**: Writes sanitized `SPEC.md`, `TICKETS.md`, `REVIEW_BOARD.md`, solver code, and automated physics tests on a dedicated local integration branch using temporary `git worktree` directories and explicit pathspec commits; never pushes to remote repositories unless the user explicitly asks outside this protocol.
- **Process-isolated external CLI calls & hash-gated data egress**: Because read-only CLIs transmit every file they can read to their model provider, Stage 5 and any Stage 6/7 re-audit with changed file bytes, added files, or changed providers require explicit `🛑 GATE 4` approval of named reviewer & Clerk providers, exact files + SHA-256 hashes, and Full vs. Limited audit scope. Every approved external CLI runs inside a fresh per-seat staging directory containing pure copies of only its approved files (never `<project_root>`), and confidentiality refusal always overrides completeness and baseline core lists.

## Sources and Related Skills

- **Canonical repository**: [oldsixxiaolv/PhysGate](https://github.com/oldsixxiaolv/PhysGate) (pinned commit `e525a179c4ab46851769e702b74cb6f65ca33c3d`, MIT License retained in [`./LICENSE`](./LICENSE)). Local adaptation: upstream `templates/` published here as `assets/` with internal relative links updated accordingly; template and reference contents are otherwise byte-identical.
- **Related skills in catalog**: Complements domain data/library skills such as `claude-scientific-skills`, `scientific-writing`, `weather-data-reproducibility`, and `using-git-worktrees` by adding human-gated Socratic alignment, private local evidence, fresh non-circular physics constraint contracts, process-isolated cross-family blind review, and a mandatory human code-reading walkthrough.
