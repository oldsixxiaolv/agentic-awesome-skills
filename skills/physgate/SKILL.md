---
name: physgate
description: "Manual-only (/physgate, $physgate) physics-gated workflow: Socratic alignment, private local logs, fresh SPEC.md tests, OS-jailed adversarial bug hunt, and human code review."
disable-model-invocation: true
category: development
risk: critical
source: self
source_type: self
source_repo: oldsixxiaolv/PhysGate
license: MIT
license_source: "https://github.com/oldsixxiaolv/PhysGate/blob/140c3221278441608172c56083d7d8e75e5c4ec6/LICENSE"
date_added: "2026-11-30"
author: oldsixxiaolv
tags: [science, physics, research, verification, worktrees, adversarial-review]
---

# PhysGate — Turn AI into a Physicist

> **Iron Rule (Zero Exceptions)**: Violating the letter of this protocol violates its spirit. Implicit auto-invocation is locked off via `disable-model-invocation: true` and `allow_implicit_invocation: false` in [`./agents/openai.yaml`](./agents/openai.yaml) (manual invocation only via `/physgate` or `$physgate`). At every human sign-off checkpoint marked `🛑 STAGE GATE`, **never advance to the next stage, never write production scientific code early, and never invoke external CLIs before explicit user approval of exact hashed files, named providers, and OS read-jail boundaries**.

## Overview

PhysGate is a 7-stage gated workflow for bounded scientific computing and physics modeling micro-tasks. Coding agents frequently produce clean code that exits `0` while silently violating conservation laws, coordinate metric factors, or thermodynamic conventions. PhysGate prevents silent physical errors by separating private local assumption alignment (`.physgate_local/QA_RAW.md`, gitignored in Stage 1 and off external providers by default), sanitized frozen physics contracts (`SPEC.md` + fresh-execution `PC-01..N` tests), isolated `git worktree` implementation (`TICKETS.md`), OS-jailed cross-family adversarial bug hunting (`REVIEW_BOARD.md`), and a mandatory Stage 6 human code-reading walkthrough paired with optional researcher-held private holdouts.

- **Readable Scientific Micro-Tasks & Human Code Ownership**: Keep the core solver concise enough for one researcher to read in one sitting (one module, no gratuitous framework split). Automated physics tests and cross-family AI reviews are an **adversarial bug hunt**, never proof of correctness and **never a substitute for reading your own code and verifying library semantics**.
- **Private Local Evidence & Host-Provider Honesty**: Immediately gitignore `.physgate_local/` (including `QA_RAW.md`, `withheld.md`, `holdout/`, `logs/`), `.physgate_reviews/`, `REVIEW_BOARD.md`, and user-declared restricted paths in **Stage 1** before writing `Round 0`. On a cloud-hosted Main AI, **never open workspace PDFs, datasets, or logs before the user classifies disclosure**; "off-provider" means never sent to external providers, and files restricted even from the host provider remain unopened.
- **OS Read-Jail Confinement & Progressive Disclosure**: `cd`, `-C`, and `--cwd` do **not** stop absolute paths or `..`. External reviewer and Clerk CLIs MUST run inside a deny-default OS read-jail (macOS `sandbox-exec`, Linux `bwrap`, or Windows WSL2+`bwrap` / Windows Sandbox / read-only container) allowlisting only `$STAGE_DIR` (`mktemp -d` outside `<project_root>` and `$HOME`, `cp -L` zero symlinks) plus CLI runtime paths—**whenever any private directory (`.physgate_local/`, `.physgate_reviews/`) OR any Restricted path exists on the machine**, if that jail cannot be built, **stop remote CLI dispatch immediately** (use an offline local model with outbound networking disabled, or abort). **Only `Read` the `references/` and `assets/` files for the exact stage you are entering** (Gate map: `GATE 1` → `GATE 2` → `GATE 3a/3b` → `GATE 4` → `GATE 5`).

## When to Use

- Use when explicitly invoked (`/physgate` or `$physgate`) for a scientific computing, numerical modeling, or physical diagnostics micro-task that requires aligning definitions, units, disclosure boundaries, and assumptions against literature before coding.
- Use when the task requires non-circular fresh-execution physics constraint tests (known-answer extreme regimes, conservation laws, dimensional consistency, or external benchmarks) and OS-jailed cross-family adversarial bug hunting plus human code review.
- **Do not use** for quick exploratory plotting, general web/CRUD software development, or tasks that do not require human stage gates or physics-constraint verification (use a general coding or plotting skill instead).

## Prerequisites

- **Git repository** in the target workspace (required for Stage 1 ignore protection and Stage 4 integration branch + isolated `git worktree` slices).
- **Declared runtime environment** (e.g., Python `>= 3.10` with `pytest` in `venv`/`conda`/`uv`) for executing fresh automated physics constraint tests in Stages 4, 6, and 7.
- **OS read-jail (macOS `sandbox-exec`, Linux `bwrap`, or Windows WSL2+`bwrap` / Windows Sandbox / read-only container) + user-approved external reviewer & Clerk CLIs (`>= 2` distinct foundation model families)** explicitly approved at `🛑 GATE 4` before Stage 5 dispatch—launched ONLY inside the deny-default OS read-jail on `$STAGE_DIR` (e.g., `<os-jail> codex exec -s read-only -C "$STAGE_DIR"`, `<os-jail> grok --permission-mode plan --tools "Read,Grep,Glob" --cwd "$STAGE_DIR"`, `<os-jail> claude -p --permission-mode plan --tools "Read,Grep,Glob" --settings '{"permissions":{"blockReadsOutsideWorkingDirectories":true}}'`, `<os-jail> opencode run --agent plan`, or `<os-jail> gemini -p ...`; each reviewer must belong to a different base model family from Main AI and from each other; whenever any private directory or Restricted path exists and OS confinement is unavailable, stop remote dispatch and use an offline local/self-hosted model with outbound networking disabled or abort).

---

## Stage Overview & Hard Gates

| Stage | Core Actions | On-Demand Reference | Hard Stage Gate & Completion Criteria |
| :--- | :--- | :--- | :--- |
| **Stage 1**<br>Disclosure Triage & Dual-Register Socratic Questioning | Before reading any workspace PDF/dataset/log, ask the researcher to classify file disclosure (`Public / Sanitized / Restricted`); ignore `.physgate_local/`, `REVIEW_BOARD.md`, and restricted paths first; ask open-ended **Technical + Plain-Language** questions (**no recommended answers or `(a)/(b)` menus**); log locally in `.physgate_local/QA_RAW.md` (verbatim or redacted) | [`./references/01-socratic-questioning.md`](./references/01-socratic-questioning.md) | `🛑 GATE 1`: **Stop immediately after each round of questions** and wait for the user to answer item by item.<br>**Done when**: Disclosure boundaries, task scope, literature conflicts, and hidden assumptions are decided by the user and logged locally. |
| **Stage 2**<br>Initial Research Design Review | Present the complete initial research design in **both Technical and Concise Plain-Language** registers, plus **rejected alternatives and why** (logged locally) | Same (`01`, Section 4) | `🛑 GATE 2`: **Stop immediately after presenting** and wait for user approval or revisions.<br>**Done when**: The user explicitly approves the research design direction (or revisions have been re-reviewed and approved). |
| **Stage 3**<br>Physics Constraints & Sanitized Contract Freeze | **3a** Propose candidate first-principles physics constraints (`PC-01..N`, grounded in known-answer & extreme-regime falsification) and invite the researcher to keep 1–2 private holdout tests off-AI under `.physgate_local/holdout/`;<br>**3b** Present the **final design + sanitized constraints table** for sign-off;<br>**3c** Freeze sanitized `SPEC.md` (`Public`/`Sanitized` rows only; restricted inputs recorded anonymously without paths/titles), seal `.physgate_local/QA_RAW.md`, and echo paths | [`./references/02-constraints-spec-tickets.md`](./references/02-constraints-spec-tickets.md)<br>[`./assets/SPEC.template.md`](./assets/SPEC.template.md) | `🛑 GATE 3a`: **Stop after presenting candidate constraints**.<br>`🛑 GATE 3b`: **Stop after presenting final design + constraints**.<br>**Done when**: Sanitized `SPEC.md` is frozen on disk, local log is sealed under `.physgate_local/`, and paths are echoed. |
| **Stage 4**<br>Lightweight Slicing, Worktree Implementation & Self-Check | Generate `TICKETS.md` (**2–4 vertical slices**); commit `SPEC.md` and `TICKETS.md` only; keep core solver in one readable module; whenever any private directory (`.physgate_local/`, `.physgate_reviews/`) or Restricted path exists, spawn no slice sub-agent unless confined inside a deny-default OS read-jail allowlisting only its assigned worktree (and require named-provider + exact-file approval before granting any external path); implement slices in `git worktree` using `git add -- <paths>` and pre-merge file audits; codify `PC-XX` into fresh-execution non-circular tests (synthetic/public fixtures mandatory when inputs are restricted) *(Stage 4 performs no external review dispatch; next human stop is Stage 5 `GATE 4`)* | Same (`02`, Sections 3–5)<br>[`./assets/TICKETS.template.md`](./assets/TICKETS.template.md) | **Internal Verification Gate**:<br>**Done when**: All `TICKETS.md` slices pass pre-merge checks and merge, public interface matches `SPEC.md`, and **all automated physics tests execute the current solver freshly and empirically PASS**. |
| **Stage 5**<br>Pre-Dispatch Approval, OS-Jailed Adversarial Bug Hunt & Clerk Synthesis | **5a** Present **named reviewer & Clerk providers**, **exact per-seat sanitized files + SHA-256 hashes** (sanitized `SPEC.md` and sanitized `PC-XX` tests are required for any completed remote audit—if either cannot be sanitized, **stop remote dispatch** rather than dropping them or marking review complete), OS read-jail status, and exact **Audit Scope** (**`Full Literature/Data Audit`** vs. **`Limited Contract+Code Audit`** vs. **`Limited Contract+Tests Audit (No Solver Code)`**);<br>**5b** Copy (`cp -L`, zero symlinks) approved files into `$STAGE_DIR` (`mktemp -d` outside repo & `$HOME`), run **no-repo preflight** (`--version`/`models`) and OS-jailed parallel blind bug hunts across `>= 2` **pairwise distinct foundation model families** (anti-yes-man rubric: unproven findings tagged `unproven`, uncited dimensions tagged `not examined`); run the approved jailed non-voting **Clerk** (never a host sub-agent) to synthesize verbatim action items and surface **Residual Limitations** | [`./references/03-independent-review.md`](./references/03-independent-review.md)<br>[`./assets/REVIEW_BOARD.template.md`](./assets/REVIEW_BOARD.template.md) | `🛑 GATE 4` (**Pre-Dispatch Approval**): **Stop before invoking ANY external CLI** until the user explicitly approves named reviewers, jailed Clerk seat, exact hashed files, OS jail status, and exact Audit Scope.<br>**Fail-Closed Breaker**: Whenever any private directory (`.physgate_local/`, `.physgate_reviews/`) or Restricted path exists and an OS jail cannot be built—or if a core file cannot be sanitized, or any approved seat fails/times out/has duplicate or unknown base family—**abort remote dispatch immediately (zero roleplay)**.<br>**Done when**: Raw audits, Clerk synthesis, and **Residual Limitations** are surfaced to the researcher. |
| **Stage 6**<br>Remediation, Hash-Gated Re-Audit & Human Code Review | Fix tests and solver per proven joint action items (never relax `SPEC.md` tolerances); any byte change in approved files, new path, or provider change **re-triggers `GATE 4`** (including diff SHA-256; never send diffs of paths that ever held restricted bytes) and re-runs inside fresh OS-jailed `$STAGE_DIR`s; re-run all physics tests freshly; present **Equation-to-`file:line` Map + 6-Column External Library Behavior Table** in chat and invite the researcher to run private `.physgate_local/holdout/` tests (reporting failed invariants in words only—never pasting hidden cases/tracebacks) | Same (`03`, Section 5) | `🛑 GATE 5`: **Stop immediately after submitting** fixes, re-audit receipts, residual limitations, fresh test logs, and code/library walkthrough; wait for user review.<br>**Done when**: The researcher explicitly confirms they read the solver and library table, verified any private holdout tests, and provides revisions or sign-off. |
| **Stage 7**<br>Human Amendments & Final Human-Signed Closure | Append Stage 6–7 amendments locally in `.physgate_local/QA_RAW.md` (gitignored, off-provider); update sanitized `SPEC.md` and fresh tests; apply fixes, re-confirm `GATE 4` for changed file hashes, pass OS-jailed read-only re-audit, re-run the entire physics test suite freshly, and obtain the researcher's explicit code-reading sign-off | Same (`03`, Section 6) | **Final Closure Criteria**: All user-added conditions pass fresh tests, changed bytes pass OS-jailed re-audit, exact `Full`/`Limited` scope is stated, and **the researcher explicitly confirms reading the final solver and library table** ("tests passed" alone does not close). |

---

## Execution Protocol (Mandatory for Main AI)

1. **On Invocation (`/physgate` or `$physgate`)**: **`Read` ONLY** [`./references/01-socratic-questioning.md`](./references/01-socratic-questioning.md); ensure `.physgate_local/`, `.physgate_reviews/`, `.worktrees/`, and `REVIEW_BOARD.md` are gitignored (via `.gitignore` or `.git/info/exclude`) before writing `Round 0`; **do not open workspace PDFs, datasets, or logs before the user classifies disclosure**; post **Stage 1** Round 1 dual-register open questions (starting with disclosure classification + initial scientific questions from user-pasted text), then **stop immediately and wait for the user**.
2. **On Every Subsequent User Reply**: Update `.physgate_local/QA_RAW.md` first (immediately ignoring any user-declared restricted paths); check the current stage's **Done when** criteria—if unmet, stay in the current stage; if met, announce the transition, `Read` only that stage's referenced files, and stop immediately at every `🛑 STAGE GATE`.

---

## High-Risk Red Flags & Anti-Rationalization Checklist

| Common Rationalization | PhysGate Iron Rule (Reality) |
| :--- | :--- |
| "Adding a recommended default or `(a)/(b)` binary choice saves the user time." | **Never offer recommended answers or any option menu.** Ask dual-register open-ended questions so the researcher decides in their own words. |
| "Let me open the user's PDFs/datasets first to save a round of questions." | **Never open workspace papers, datasets, or logs before the user classifies their disclosure class** (a cloud Main AI read is already host-provider egress). |
| "`cd $STAGE_DIR` or `-C $STAGE_DIR` + `--read-only` already blocks reading other files." | **`cd`, `-C`, and `--cwd` do NOT stop absolute paths or `..`!** Whenever ANY private directory (`.physgate_local/`, `.physgate_reviews/`) or Restricted path exists, require a deny-default OS read-jail (macOS `sandbox-exec`, Linux `bwrap`, or Windows WSL2+`bwrap`/Sandbox/container); if unavailable, use an offline local model (networking off) or abort. |
| "Let's spawn a regular host sub-agent as the Clerk—it's faster." | **A host sub-agent inherits the whole repo and is NOT a Clerk seat.** The Clerk must run in the same OS read-jail on scrubbed board + raw reviews + sanitized `SPEC.md` only. |
| "`SPEC.md` or `PC-XX` contains restricted data—let's either send it anyway or drop it and still mark review complete." | **Never transmit restricted bytes AND never mark a remote audit complete without sanitized `SPEC.md` + `PC-XX`.** Sanitize or swap in synthetic fixtures first; if unsanitizable, **stop remote dispatch immediately** (use an offline local model or abort). |
| "The filenames didn't change in Stage 6, so I'll auto-dispatch `git diff`." | **Approval binds paths AND SHA-256 hashes.** Any byte change re-triggers `GATE 4`; pass sanitized `git diff -- <approved paths>` (hashed) and never diff a path that ever held restricted bytes. |
| "All tests passed and the reviewers found nothing, so we're done!" | **Stage 5 is an adversarial bug hunt, not proof; tests never replace reading your own code.** Closure requires an explicit human sentence confirming they read the solver and 6-column library table (plus any private holdout run). |
| "An existing `output.npz` is already on disk, so pytest can reuse it." | **Consuming a stale artifact without re-executing the current solver is a vacuous pass.** Every automated test must verify fresh solver execution. |
| "External reviewer CLI failed or shares a model family—I'll roleplay it." | **Roleplaying reviewers is strictly forbidden.** If an external seat fails, times out, or has duplicate/unknown base family, **abort immediately and report honestly**. |

---

## Examples

Illustrative invocation and OS-jailed Stage 1 -> Stage 6 handoff (illustrative workflow behavior, not a measured live run):

```text
User request: /physgate Compute deep-ocean Brunt-Vaisala frequency N^2(z) and 0-700 m OHC from proprietary cruise profile ./data/cruise_ctd.nc following TEOS-10 conventions.
Inputs: ./data/cruise_ctd.nc (restricted), reference equations pasted in chat
Expected result:
  1. Stage 1 gitignores .physgate_local/ and REVIEW_BOARD.md before logging Round 0, does NOT open ./data/cruise_ctd.nc, records its filename only in .physgate_local/withheld.md, asks Technical + Plain-Language questions on disclosure classification, reference pressure, salinity scale, and integration bounds, then stops at GATE 1.
  2. After GATE 1 -> GATE 2 -> GATE 3a -> GATE 3b sign-off, Main AI freezes sanitized SPEC.md (Public/Sanitized rows only: "1 restricted input replaced by synthetic fixture F1"), commits SPEC.md and TICKETS.md only, implements one concise solver module in 2-4 git-worktree slices, and passes fresh synthetic-fixture physics tests locally.
  3. At Stage 5a (GATE 4), Main AI lists named reviewer & jailed Clerk providers, exact per-seat files + SHA-256 hashes, OS read-jail status, and Limited Contract+Code Audit scope; after approval, copies only approved files (cp -L, zero symlinks) into external OS-jailed staging directories for adversarial bug hunting, then presents closed-token Residual Limitations plus the Stage 6 equation->file:line map and 6-column library-call table at GATE 5 for human code reading and optional private .physgate_local/holdout/ runs.
```

## Limitations

- **Requires `>= 2` distinct external reviewer model families (and OS read-jail whenever any private directory or Restricted path exists) for Stage 5**: If only one model family is available, an OS jail cannot be constructed alongside private directories or restricted data, sanitized `SPEC.md`/`PC-XX` tests cannot be produced, or an approved seat fails/times out, Stage 5 halts fail-closed rather than substituting a same-family, unconfined, core-file-omitted, or simulated review.
- **Not suited for one-shot autonomous generation**: Human sign-off at `GATE 1`, `GATE 2`, `GATE 3a`, `GATE 3b`, `GATE 4`, and `GATE 5` (including explicit confirmation of reading the solver and library table) is mandatory; unattended batch runs cannot complete the protocol.
- **Adversarial bug hunt, not mathematical proof**: Automated physics tests and cross-family reviews catch unit, conservation, boundary, stale-cache, and discretization defects, but remain bounded by `SPEC.md` and never replace reading your own scientific code or running private holdout tests.
- **Git worktree requirement**: Stage 4 assumes a Git-initialized workspace with permission to create local branches and worktrees.

## Safety and Side Effects

- **Private local files (gitignored in Stage 1)**: Creates and updates `.physgate_local/` (`QA_RAW.md`, `withheld.md`, `logs/`), `.physgate_reviews/`, and `REVIEW_BOARD.md` locally without staging them in Git or exposing `.physgate_local/` to external providers by default.
- **Tracked workspace files & Git state**: Writes sanitized `SPEC.md`, `TICKETS.md`, solver code, and automated physics tests on a dedicated local integration branch using temporary `git worktree` directories and explicit pathspec commits; never pushes to remote repositories unless the user explicitly asks outside this protocol.
- **OS-jailed external CLI calls & hash-gated data egress**: Because `cd`, `-C`, and `--cwd` do not block absolute paths or `..`, Stage 5 and any Stage 6/7 re-audit with changed file bytes, added files, or changed providers require explicit `🛑 GATE 4` approval of named reviewer & jailed Clerk providers, exact files + SHA-256 hashes (including diff hashes), OS read-jail posture (macOS `sandbox-exec`, Linux `bwrap`, or Windows WSL2+`bwrap`/Sandbox/container), and exact Audit Scope (`Full Literature/Data`, `Limited Contract+Code`, or `Limited Contract+Tests (No Solver Code)`). Whenever any private directory or Restricted path exists and an OS jail is unavailable—or if sanitized `SPEC.md`/`PC-XX` tests cannot be produced—remote dispatch stops immediately.

## Sources and Related Skills

- **Canonical repository**: [oldsixxiaolv/PhysGate](https://github.com/oldsixxiaolv/PhysGate) (release `v0.4.0`, pinned commit `140c3221278441608172c56083d7d8e75e5c4ec6`, MIT License retained in [`./LICENSE`](./LICENSE)). Local adaptation: upstream `templates/` published here as `assets/` with internal relative links updated accordingly; template and reference contents are otherwise byte-identical.
- **Related skills in catalog**: Complements domain data/library skills such as `claude-scientific-skills`, `scientific-writing`, `weather-data-reproducibility`, and `using-git-worktrees` by adding human-gated Socratic alignment, private local evidence, fresh non-circular physics constraint contracts, OS-jailed cross-family adversarial bug hunting, and a mandatory human code-reading walkthrough.
