---
name: notebooks-first-research
description: Prioritizes the user's curated Gemini Notebooks over generic web searches. Use whenever a question, troubleshooting task, scripting task, or technical lookup touches a domain covered by one of the user's Gemini Notebooks, so the assistant checks the user's trusted reference sources first before falling back to live web search.
---
# Notebooks-First Research

Consult the user's curated Gemini Notebooks before running generic web searches whenever a task overlaps with a topic the user already maintains in a notebook.

## When to Use

- The user asks a technical, scripting, tooling, API, or reference question in a domain where they maintain a Gemini Notebook.
- The user wants grounded answers pulled from their vetted primary docs rather than noisy or outdated web snippets.
- Skip for pure real-time news, brand-new releases published after the notebook's last refresh, or topics clearly unrelated to any notebook the user owns.

## Workflow

1. **Discover available notebooks when unsure.**
   - If the user's notebook list is not already in context, list their notebooks first to see whether a matching reference notebook exists.

2. **Query the matching notebook first.**
   - Retrieve relevant chunks from the matching notebook before calling generic web search.
   - Prefer exact commands, flags, schemas, and gotchas found in the user's curated sources.

3. **Fall back to live web search only for gaps or fresh updates.**
   - If the notebook does not cover a detail, or the user asks about a brand-new release/changelog published since the notebook was last updated, run a targeted live web search to fill the gap.
   - Briefly note when an answer came from live web search rather than the notebook so the user knows whether the notebook is worth refreshing.

## Gotchas

- Do not skip notebook lookup just because a generic web search feels faster; the user built those notebooks specifically to avoid noisy or stale third-party results.
- Do not query unrelated notebooks speculatively; match the topic to the relevant notebook first.
- If using an external IDE or agent (such as Google Antigravity) with a read-only Notebook MCP server, follow the same notebook-first order via the MCP query tool.
