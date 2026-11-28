---
name: github-repo-publishing
description: Enforces GitHub repository publishing and release best practices, including public-only READMEs, brief no-fluff changelogs, LICENSE and .gitignore files, GitHub About descriptions and topics, SemVer tags, GitHub Releases, and safe PowerShell 7 Git/gh CLI commands. Use whenever initializing, updating, tagging, or publishing any GitHub repository or release, or whenever preparing files to push to GitHub.
---
# GitHub Repo Publishing

Ensure every GitHub repository setup, update, and release follows clean public-repo standards with brief, factual documentation and defensive PowerShell 7 (`pwsh`) execution.

## When to Use

- Creating or initializing a new GitHub repository.
- Publishing new files, skills, tools, or updates to an existing GitHub repository.
- Tagging a versioned release or writing a repository `CHANGELOG.md`.
- Auditing a repository before making it public or sharing its link.

## Publishing Checklist

1. **Consult curated Git/PowerShell reference docs first when configured.**
   - If the user maintains a Git / GitHub CLI / PowerShell 7 Gemini Notebook, query it before running generic web searches for `git`, `gh` CLI, SemVer, or release flags.

2. **Keep every repository file strictly public-ready.**
   - Never include maintainer-only publishing commands, private usernames, cloud Drive folder IDs, or machine-specific local paths inside `README.md`, `CHANGELOG.md`, `SKILL.md`, or bundled `references/` files.
   - Keep maintainer push/merge commands strictly in chat or in an uncommitted local helper script outside the repository tree.

3. **Include the core repository baseline files on initial setup.**
   - `README.md`: Concise overview, inventory table, and clear usage steps for visitors.
   - `CHANGELOG.md`: Brief, factual [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) entries (`## [vX.Y.Z] - YYYY-MM-DD` with 1-line `Added` / `Changed` / `Fixed` bullets and zero filler prose).
   - `LICENSE`: MIT License by default for open tools and skills unless another license is specified.
   - `.gitignore`: Exclude OS, editor, and backup noise (`Thumbs.db`, `desktop.ini`, `.DS_Store`, `.vscode/`, `.idea/`, `*.bak*`, `*.tmp`).

4. **Set GitHub repository metadata (never leave About blank).**
   - Populate a clear 1-line repository description and relevant topics via `gh repo edit <owner>/<repo> --description "..." --add-topic ...`.

5. **Use clean commits, PR squash-merges, SemVer tags, and GitHub Releases.**
   - Stage explicit release paths (`git -C $RepoDir add -- <paths>`) rather than blind `git add -A` when local scratch or `.agents/` files may exist.
   - Write short, imperative commit messages (`Add ...`, `Fix ...`, `Update ...`).
   - When merging via pull request, check `gh pr view --json statusCheckRollup --jq '.statusCheckRollup | length'` before invoking `gh pr checks --watch`, squash-merge cleanly (`gh pr merge --squash` or `--squash --admin` on solo protected repos), pull `main` with `--ff-only`, and delete temporary local branches (`git branch -D`).
   - Tag every meaningful release with SemVer (`v1.0.0`, `v1.1.0`, `v1.2.0`) and publish a matching GitHub Release (`gh release create vX.Y.Z --title "vX.Y.Z" --notes-file ...`) using the exact changelog bullets.

6. **Guard all PowerShell 7 `git` and `gh` commands.**
   - Use PowerShell 7 (`#Requires -Version 7.0`), `$ErrorActionPreference = 'Stop'`, `$PSNativeCommandUseErrorActionPreference = $false`, `Test-Path -LiteralPath` before `Set-Location`, `git -C $RepoDir`, pipe native commands through `| Out-Host` before checking `$LASTEXITCODE`, avoid `.Trim()`/`.Split()` directly on raw pipeline output (`AutomationNull` guard), omit `-NoProfile` unless requested, keep `.ps1` pure 7-bit ASCII, and write repo text files as UTF-8 without BOM.

## Gotchas

- Keep `CHANGELOG.md` entries tight and factual; 1 line per change, zero marketing prose.
- Avoid placing bare `<name>.md` tokens inside pasted chat code blocks if the chat client's URL sanitizer rewrites `.md` extensions; stage multi-step publish scripts as raw `.ps1` files or build paths safely.
- If a repository lives inside a cloud-synced folder where file locks block `git reset` or `git checkout`, perform the release inside a clean local NVMe or `$env:TEMP` clone instead of retrying against sync locks.

## Invariants (Do Not Break)

- **Public-Only Repo Hygiene:** Never commit private usernames, machine-specific local paths, cloud folder IDs, or maintainer-only publish scripts inside public `README.md`, `CHANGELOG.md`, `SKILL.md`, or `references/` files.
- **Complete Repo Metadata & SemVer Releases:** Every public repository must maintain a `README.md`, Keep-a-Changelog `CHANGELOG.md`, `LICENSE` (MIT default), `.gitignore`, populated GitHub About description/topics, and matching SemVer tag + GitHub Release.
- **Hardened PowerShell 7 Git Execution:** Always enforce `#Requires -Version 7.0`, `Test-Path -LiteralPath`, `git -C $RepoDir`, explicit `$LASTEXITCODE` checks, UTF-8 without BOM writes, zero `AutomationNull` method calls, and zero unrequested `-NoProfile` flags.
