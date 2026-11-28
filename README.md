# Shared AI Skills

Reusable Agent Skills for Gemini and Google Antigravity, organized in the standard `skills/<skill-name>/SKILL.md` layout (with optional `references/` subfolders for multi-file reference skills).

## Available Skills

| Skill | Description | Path |
| :--- | :--- | :--- |
| `local-file-drive-collector` | Generates a PowerShell 7 (`.ps1`) collector script that snapshots local Windows configs, logs, or workspace files into Google Drive (`_Gemini_Drop`) with automatic secret redaction, manifest hashes, and raw Drive delivery. | [`skills/local-file-drive-collector/SKILL.md`](skills/local-file-drive-collector/SKILL.md) |
| `self-evolution-auditor` | Runs a quote-verified sleep-time reflection audit across recent agent sessions, atomic memories, skills, and synced IDE/CLI agent configs with `evolution_ledger.json` tracking, falsifiable 3-run predictions, and rollback-safe backups. | [`skills/self-evolution-auditor/SKILL.md`](skills/self-evolution-auditor/SKILL.md) |
| `github-repo-publishing` | Enforces public-ready GitHub repository hygiene, Keep a Changelog + SemVer releases, GitHub About metadata, and defensive PowerShell 7 `git`/`gh` CLI workflows. | [`skills/github-repo-publishing/SKILL.md`](skills/github-repo-publishing/SKILL.md) |
| `starfield-xedit-reference` | Ground-truth reference for xEdit / SF1Edit (through `v4.1.5s`), Starfield Creation Engine 2 `.esm` record and master-chain rules, `JvInterpreter` Pascal scripting crash guards, and `BSArch v1.1 x64` (includes bundled `references/` changelogs). | [`skills/starfield-xedit-reference/`](skills/starfield-xedit-reference/SKILL.md) |
| `universal-discord-output` | Formats Discord messages, forum posts, announcements, FAQs, and `.md`/`.txt` attachments using Discord-supported Markdown, embed-free links, exact character-limit tracking, and one-click copy delivery. | [`skills/universal-discord-output/SKILL.md`](skills/universal-discord-output/SKILL.md) |
| `notebooks-first-research` | Checks the user's curated Gemini Notebooks before running generic web searches, falling back to live web search only for brand-new releases or gaps. | [`skills/notebooks-first-research/SKILL.md`](skills/notebooks-first-research/SKILL.md) |

## How to Use

### Gemini (Web)
1. For single-file skills, download `SKILL.md` and upload it in **Skills Manager** (or ask Gemini to import it from this repository URL).
2. For multi-file skills with a `references/` directory (such as `starfield-xedit-reference`), download the skill folder as a `.zip` archive containing `SKILL.md` and `references/` at its root, or ask Gemini to import the full skill directory.

### Google Antigravity
1. Copy the desired skill folder (for example, `skills/self-evolution-auditor/` or `skills/starfield-xedit-reference/`) into `%USERPROFILE%\.gemini\config\skills\` (global) or `<your-project>\.agents\skills\` (per-project).
2. Antigravity discovers `SKILL.md` and any bundled `references/` files automatically on the next turn.

## Changelog & License

See [CHANGELOG.md](CHANGELOG.md) for release history. Released under the [MIT License](LICENSE).
