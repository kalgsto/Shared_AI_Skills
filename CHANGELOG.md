# Changelog

All notable changes to this repository are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v2.2.0] - 2026-12-06

### Added
- `skills/github-repo-publishing`: Added Cold-Start Stranger portability rules and 1-tap GitHub Actions `workflow_dispatch` skill publisher template (`templates/publish-skill.yml`).

## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v2.1.0] - 2026-12-06

### Added
- `skills/epistemic-discipline`: Strict epistemic discipline skill (`SKILL.md` and portable `templates/epistemic_discipline_rule.md` global rule).
 
## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v2.0.0] - 2026-12-06

### Added
- `skills/ui-ux-craft`: Full UI/UX craft and interaction engineering suite (`SKILL.md`, 4 reference guides, and portable `templates/ui_ux_universal_defaults.md` global rule).

### Changed
- Focused `Shared_AI_Skills` exclusively on general-purpose AI, developer workflow, and UI/UX skills.

### Removed
- Migrated `skills/starfield-xedit-reference` to dedicated repository `kalgsto/Starfield-AI-Skills`.
## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v1.3.1] - 2026-12-04

### Changed
- `starfield-xedit-reference`: Added Starfield ground-truth rules forbidding `.esp` uploads to Bethesda Creations (frequent `.esp`-to-`.esm` auto-conversion failure; always publish as `.esm`) and clarifying that `blueprintships-shatteredspace.esm` is a community Creation rather than an official Bethesda master.

## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v2.0.0] - 2026-12-06

### Added
- `skills/ui-ux-craft`: Full UI/UX craft and interaction engineering suite (`SKILL.md`, 4 reference guides, and portable `templates/ui_ux_universal_defaults.md` global rule).

### Changed
- Focused `Shared_AI_Skills` exclusively on general-purpose AI, developer workflow, and UI/UX skills.

### Removed
- Migrated `skills/starfield-xedit-reference` to dedicated repository `kalgsto/Starfield-AI-Skills`.
## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v1.3.0] - 2026-12-01

### Changed
- `starfield-xedit-reference`: Added Starfield `TES4` flag reassignment rules (`0x0100` Small Master vs `0x0200` Update/Overlay), `-quickedit:<Plugin.esm>` CLI flag, zero-`RFCT` `Starfield.esm` note, sort-safe `VMAD` `Properties` (`dfSorted`) handle-direct population pattern, and `PapyrusCompiler.exe` (`4.7.0.5`) `$env:TEMP` working-directory isolation.
- `github-repo-publishing`: Added chat URL post-processor safety guards, GitHub Pages repository rename `HTTP 404` caveat, `--homepage` metadata guidance, and `Verify-End-State` live URL terminal summary rule.

## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v2.0.0] - 2026-12-06

### Added
- `skills/ui-ux-craft`: Full UI/UX craft and interaction engineering suite (`SKILL.md`, 4 reference guides, and portable `templates/ui_ux_universal_defaults.md` global rule).

### Changed
- Focused `Shared_AI_Skills` exclusively on general-purpose AI, developer workflow, and UI/UX skills.

### Removed
- Migrated `skills/starfield-xedit-reference` to dedicated repository `kalgsto/Starfield-AI-Skills`.
## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v1.2.0] - 2026-11-28

### Added
- `self-evolution-auditor` skill (v2.0 sleep-time reflection audit with `evolution_ledger.json` tracking, 4-layer deduplication, falsifiable 3-run predictions, weekly precision checks, and rollback-safe backups).
- `github-repo-publishing` skill (public-repo hygiene, Keep a Changelog + SemVer release checklist, GitHub About metadata, PowerShell 7 `git`/`gh` CLI guards, and `Invariants` anchor).
- `starfield-xedit-reference` multi-file skill (`xEdit 4.1.5s` / Creation Engine 2 master and subrecord rules, `JvInterpreter` Pascal crash guards, `BSArch v1.1 x64` reference, and bundled `4.0`-`4.1.5s` `references/` changelogs).

### Changed
- `local-file-drive-collector`: Added PowerShell 7.6 `AutomationNull` and `-NoProfile` guards, pure 7-bit ASCII `.ps1` rules, scanner-safe credential redaction wording, SHA-256 manifest support, raw `_Gemini_Drop` Move-Then-Write delivery, and `Invariants` section.

## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v2.0.0] - 2026-12-06

### Added
- `skills/ui-ux-craft`: Full UI/UX craft and interaction engineering suite (`SKILL.md`, 4 reference guides, and portable `templates/ui_ux_universal_defaults.md` global rule).

### Changed
- Focused `Shared_AI_Skills` exclusively on general-purpose AI, developer workflow, and UI/UX skills.

### Removed
- Migrated `skills/starfield-xedit-reference` to dedicated repository `kalgsto/Starfield-AI-Skills`.
## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v1.1.0] - 2026-11-27

### Added
- `notebooks-first-research` skill (checks curated Gemini Notebooks before falling back to generic web search).

## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v2.0.0] - 2026-12-06

### Added
- `skills/ui-ux-craft`: Full UI/UX craft and interaction engineering suite (`SKILL.md`, 4 reference guides, and portable `templates/ui_ux_universal_defaults.md` global rule).

### Changed
- Focused `Shared_AI_Skills` exclusively on general-purpose AI, developer workflow, and UI/UX skills.

### Removed
- Migrated `skills/starfield-xedit-reference` to dedicated repository `kalgsto/Starfield-AI-Skills`.
## [v2.3.0] - 2026-12-06

### Changed
- Renamed `skills/self-evolution-auditor` to `skills/agent-self-improvement` (Agent Self-Improvement) and left a redirect `README.md` at the previous path to prevent 404 links.
- Upgraded `README.md` with 1-command `npx skills add`, PowerShell 7, Bash, and Gemini Web Quick Install instructions.
## [v1.0.0] - 2026-11-27

### Added
- `local-file-drive-collector` skill (PowerShell 7 local-to-Drive collector with secret redaction, Drive Mirror/Stream auto-detection, and manifest output).
- `universal-discord-output` skill (Discord-safe Markdown, embed-free links, character-limit tracking, and copy-ready formatting).
- Repository baseline: `README.md`, `CHANGELOG.md`, MIT `LICENSE`, and `.gitignore`.
