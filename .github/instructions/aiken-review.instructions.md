---
applyTo: "**/*.ak"
description: "Use when reviewing, auditing, or checking Aiken (.ak) smart contracts for issues. Automatically delegates review work to the @aiken-reviewer subagent for pitfall detection, missing tests, handler complexity, and stdlib under-use."
---

# Aiken Review Delegation

When the task involves **reviewing**, **auditing**, **checking quality**, or **looking for issues** in Aiken smart contract code, delegate the work to the `aiken-reviewer` subagent.

## When to delegate

Hand off to `@aiken-reviewer` when the user asks to:

- Review or audit validators or library modules.
- Check for common pitfalls, bugs, or bad practices.
- Verify test coverage for validators.
- Assess handler complexity or suggest extractions.
- Check import hygiene or stdlib usage.
- Perform a pre-merge or pre-deploy quality check.

## How to delegate

Use the `runSubagent` tool with `agentName: "aiken-reviewer"`. Provide a prompt that specifies:

1. **Which files or folders** to review (e.g. `smartcontracts/validators/`, a single file, or the entire `smartcontracts/` tree).
2. **Focus areas** if the user mentioned specific concerns, otherwise ask for a full audit.
3. That findings should be returned as a **severity-ranked Markdown report** grouped by file.

Example delegation prompt:

> Review all Aiken smart contract files under `smartcontracts/` for common pitfalls. Check every validator for: missing `else` fallbacks, opaque-type misuse in datums/redeemers, handler complexity over ~40 lines, stray `todo` outside test blocks, missing success/failure test pairs, stdlib under-use, and import hygiene. Return a Markdown report grouped by file with severity (error/warn/info), line numbers, and a summary count.

## After the review

- Present the subagent's report to the user.
- If the user asks to **fix** findings, proceed with edits yourself — the reviewer is read-only.
- If the report is clean, confirm that no issues were found.
