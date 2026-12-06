# Shared AI Skills

Public reusable Agent Skills for Gemini, Google Antigravity, and compatible AI agent harnesses covering UI/UX engineering, agent self-evolution, research workflows, GitHub publishing, Discord formatting, and local file collection.

## Included Skills

| Skill | Focus |
| :--- | :--- |
| `skills/ui-ux-craft` | Dark-first low-density (`60-68ch`) UI/UX craft, grayscale-safe printability, `390x844` mobile responsiveness, WCAG 2.2 AA tooltips, OKLCH color systems, 4 automated browser verification gates, and a portable `always_on` rule template. |
| `skills/epistemic-discipline` | Strict epistemic discipline, primary-source verification, explicit `UNVERIFIED` labeling, premise correction, exact UI click-path steps, and a portable `always_on` rule template. |
|`skills/self-evolution-auditor` | Structured reflection audits, `evolution_ledger.json` drift tracking, falsifiable predictions, and backup-safe skill patching. |
| `skills/notebooks-first-research` | Grounding-first research workflow prioritizing curated reference notebooks before open-web search. |
| `skills/github-repo-publishing` | Public-ready GitHub repository hygiene, Keep a Changelog + SemVer releases, About metadata, and hardened PowerShell 7 Git/gh workflows. |
| `skills/local-file-drive-collector` | PowerShell 7 local file collector with secret redaction and SHA-256 manifests for cloud-drive handoff. |
| `skills/universal-discord-output` | Clean, character-capped Markdown formatting for Discord announcements, release notes, and changelogs. |

## Usage

1. Copy any skill folder from `skills/<skill-name>/` into your agent harness skills directory (for example `~/.gemini/skills/`).
2. For `ui-ux-craft`, optionally copy `skills/ui-ux-craft/templates/ui_ux_universal_defaults.md` into your global rules directory (for example `~/.gemini/config/rules/`) to enforce the four reading, dark-mode, print, and mobile defaults globally.

## Starfield Modding Skills

Starfield Creation Engine 2 and xEdit / SF1Edit modding skills (previously hosted here) now live in their own dedicated repository: [kalgsto/Starfield-AI-Skills](https://github.com/kalgsto/Starfield-AI-Skills).

## License

MIT License. See [LICENSE](LICENSE).
