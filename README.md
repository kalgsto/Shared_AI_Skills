# Shared AI Skills

Reusable Agent Skills for Gemini and Google Antigravity, organized in the standard `skills/<skill-name>/SKILL.md` layout.

## Available Skills

| Skill | Description | File |
| :--- | :--- | :--- |
| `local-file-drive-collector` | Generates a PowerShell 7 (`.ps1`) collector script that snapshots local Windows configs, logs, or workspace files into Google Drive (`_Gemini_Drop`) with automatic secret redaction and a manifest. | [`skills/local-file-drive-collector/SKILL.md`](skills/local-file-drive-collector/SKILL.md) |
| `universal-discord-output` | Formats Discord messages, forum posts, announcements, FAQs, and `.md`/`.txt` attachments using Discord-supported Markdown, embed-free links, exact character-limit tracking, and one-click copy delivery. | [`skills/universal-discord-output/SKILL.md`](skills/universal-discord-output/SKILL.md) |
| `notebooks-first-research` | Checks the user's curated Gemini Notebooks before running generic web searches, falling back to live web search only for brand-new releases or gaps. | [`skills/notebooks-first-research/SKILL.md`](skills/notebooks-first-research/SKILL.md) |

## How to Use

### Gemini (Web)
1. Download the `SKILL.md` file for the skill you want.
2. Open **Skills Manager** in Gemini and upload `SKILL.md` (or ask Gemini to import it from this repository URL).

### Google Antigravity
1. Copy the skill folder (for example, `skills/local-file-drive-collector/`, `skills/universal-discord-output/`, or `skills/notebooks-first-research/`) into `%USERPROFILE%\.gemini\config\skills\` (global) or `<your-project>\.agents\skills\` (per-project).
2. Antigravity loads the skill automatically on your next turn.

## Changelog & License

See [CHANGELOG.md](CHANGELOG.md) for release history. Released under the [MIT License](LICENSE).
