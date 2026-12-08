---
name: agent-self-improvement
description: Audits recent agent conversations (default past 24 hours), silent tool or formatting retries, sycophancy and over-fitting regressions, active memories, user skills, and synced IDE/CLI agent configuration snapshots using quote-verified gap analysis, evolution_ledger.json tracking, falsifiable 3-run predictions, collateral-regression checks, rollback failure distillation, and weekly rubric precision reviews. Use whenever running a self-evolution audit, checking for skill, memory, or cross-surface rule drift, reviewing recent mistakes, or applying approved patches with pre-patch backups.
---
# Agent Self-Improvement

Runs a lightweight, quote-verified sleep-time reflection audit (default `24-hour` window) across recent conversations, active workflow memories, user skills, and synced local IDE/CLI agent configurations (`_Gemini_Drop\Antigravity_Config_Audit\latest`), keeping every edit surgical, confirm-first, and rollback-safe.

## When to Use

- Running a daily scheduled sleep-time reflection audit (`24-hour` default window).
- Running a manual or dry-run audit over recent conversations or synced local agent rule snapshots.
- Reviewing `evolution_ledger.json` monitoring items or running a weekly audit-precision check.
- Applying user-approved skill or memory patches with pre-patch backups.

## Audit Workflow

1. **Read `evolution_ledger.json` First:**
   - Read `evolution_ledger.json` in `_Gemini_Drop\_Skill_Backups` (or initialize one if running for the first time).
   - Check any `applied` entries currently in `monitoring` status against sessions from the lookback window: increment `runs_observed`, check both the target symptom and any listed `non_target_checks` for collateral regressions, flag any repeat failure or collateral break for rollback, and mark `verified` once 3 relevant sessions pass cleanly.
   - Respect all `wontfix` entries, `failure_lesson` notes on rolled-back entries, and `banned_regression_tokens` so declined proposals and failed fix patterns are never re-suggested and retired paths, flags, or tool names are never re-introduced.

2. **Scope Recent Conversations & Silent Friction (Default Past 24 Hours):**
   - List conversations from the lookback window. Skip casual Q&A threads with zero friction, and read relevant workflow, coding, scripting, and publishing transcripts (delegate to parallel subagents if more than 8 transcripts require reading).
   - Extract three classes of verifiable signal:
     - **Explicit User Corrections:** Verbatim user corrections, pushbacks, retries, or newly stated workflow rules and invariants.
     - **Silent Trajectory Friction:** Repeated tool retries, parser/schema errors, or chat link/formatting mangling caused by the assistant even when the user did not complain.
     - **Sycophancy & Over-Fitting Regressions:** Quote-verified instances of (a) uncritical rule proliferation (proposing or saving a new permanent rule or memory for a one-off incident without checking overlap or pruning), (b) hedged or delayed pushback (validating a flawed premise or executing a suboptimal plan until the user hit friction), or (c) contrarian false positives (nitpicking pure style/taste or re-litigating a reversible decision after the user committed — also track as a `non_target_checks` collateral-regression guard).

3. **Deduplicate Across All Four Context Layers:**
   - **Atomic Workflow Memories:** Inspect active workflow memories and keep each domain-scoped file concise (`<= 2,500` tokens) so updates never trigger monolithic overwrite loss (Context Collapse).
   - **User Skills:** Enforce one canonical home per rule - keep detailed domain checklists inside the matching skill and brief 1-line routing pointers in always-on memories or schedules.
   - **Synced Local Agent Snapshot:** Inspect `_Gemini_Drop\Antigravity_Config_Audit\latest` (`MANIFEST.json`, global rules/skills, and project `AGENTS.md` files, when present) for cross-surface contradictions against cloud memories and skills.
   - **Reference Notebooks:** Flag upstream external documentation changes for curated Gemini Notebooks rather than pasting bulky third-party docs into skills.

4. **Check Invariants, Pruning & Falsifiable Predictions:**
   - Verify every candidate edit against the target skill's `Invariants (Do Not Break)` section and `banned_regression_tokens`.
   - Pair every proposed addition with deduplication of any superseded lines, a 1-sentence falsifiable 3-run prediction, 1 or 2 adjacent untouched workflows or sibling rules as a `non_target_checks` collateral-regression guard, and a public-repo sync flag (`Yes - sanitize paths` or `No - private`) when a shared skill is affected.

5. **Weekly Rubric Telemetry Check:**
   - Once per week (for example, on Sunday runs), compute proposal precision (`applied / (applied + wontfix)`) and rollback rate (`rolled_back / applied`) across recent `evolution_ledger.json` entries. If precision drops below `70%` or a repeated user correction escaped detection, include a confirm-first diff to tighten the audit rubric.

6. **Present a Confirm-First Report:**
   - Never modify skills or memories automatically during an audit.
   - Output a concise priority table (`ID | Target | Layer | Signal | Drift/Gap | Source Session | Public Sync`) plus quote-verified before/after diffs citing both verbatim session evidence and exact target lines, then wait for explicit user approval.

## Applying Approved Skill Patches (Rollback-Safe)

1. **Snapshot First:** Before updating any skill or memory, save a raw UTF-8 without BOM backup (`YYYY-MM-DD_<name>_SKILL.md` or `_MEMORY.md`) into `_Gemini_Drop\_Skill_Backups`.
2. **Apply Surgical Edits:** Modify only the affected lines (typically 2 to 8 lines) rather than rewriting the entire file from scratch.
3. **Preserve Multi-File Skills:** For multi-file skills containing bundled `references/`, `scripts/`, or `assets/` directories, fetch all bundled resources into a local directory first and update via `skill_dir` so bundled files are never wiped.
4. **Update `evolution_ledger.json`:** Move the prior `evolution_ledger.json` to `_Superseded` (when using mirrored Drive folders) and write the updated `evolution_ledger.json` recording `applied` (`monitoring`) with `non_target_checks`, `wontfix` outcomes, or a 1-line `failure_lesson` on any `rolled_back` entry so failed fix patterns are distilled into explicit negative rules.

## Gotchas

- Never silently edit a skill or memory during a scheduled or dry-run audit; always wait for explicit user confirmation.
- Never re-propose an item marked `wontfix` or repeat a pattern recorded in a `failure_lesson` inside `evolution_ledger.json` unless explicitly asked to revisit it.
- Never include literal credential token prefixes inside `SKILL.md` prose where platform security scanners may flag them as leaked secrets.
- When running on a recurring schedule with zero genuine open drift or friction found, stay silent (or follow the user's configured quiet-on-clean rule) rather than sending noisy all-clear messages.

## Invariants (Do Not Break)

- **Confirm-First Approval Gate:** Never apply skill, rule, or memory mutations automatically during an audit; always show surgical before/after diffs and wait for approval.
- **Pre-Patch Backups & Multi-File Safety:** Always write a raw UTF-8 backup to `_Skill_Backups` before patching, and always update multi-file skills via `skill_dir` with all bundled `references/` preserved.
- **Ledger, Collateral-Check & `wontfix` Continuity:** Always read `evolution_ledger.json` first so `non_target_checks`, `failure_lesson` anti-patterns, `wontfix` items, and `banned_regression_tokens` persist across sessions.
