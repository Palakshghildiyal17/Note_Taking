# AI skills (planned: phase 6)

> **Status: not implemented.** This records the design so phase 5 is built with it in mind.

## Format

A skill is a Markdown file with front matter. An optional `manifest.json` per directory lists skills for discovery.

```markdown
---
name: ux-audit-checklist
description: Produce a UX audit checklist for a screen or flow.
when_to_use: User asks to audit, review or critique a UI.
inputs: [screen description or selected region]
output: Markdown checklist grouped by heuristic
tools: []          # names from the controlled tool registry only
---
Instructions…
```

A parser validates each file with Zod and reports what's wrong; formats vary, so the parser is lenient but explicit about errors.

## Selection and execution

1. Embed or keyword-match the request against the enabled skills' `description` and `when_to_use`.
2. Pick the best match (or combine compatible skills), and check that its required inputs exist.
3. Load the skill's instructions into the prompt as **guidance below the system rules**.
4. Validate the output shape and show which skill was used.

With no match, the assistant answers normally.

## Security

- Uploaded skills are untrusted text. They can't override system rules, workspace permissions or RLS.
- No code from a skill is ever executed. Skills may only name tools from a fixed server-side registry, and each tool has its own permission check.
- Destructive or outbound actions (deleting notes, sending data elsewhere) always need explicit user confirmation.
- Skills never see secrets or data outside the current user's authorized context.
- Owners manage skills: upload, enable/disable, edit metadata, delete, test with a sample query, and view execution logs (`skills`, `skill_versions`, `skill_execution_logs`).
