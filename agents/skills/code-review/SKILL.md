---
name: code-review
description: Review code changes—PRs, branches, commits, or uncommitted diffs. Use when asked to review code, audit a change, or check work before merging.
---

# Code review

Focus on what matters most in a mature codebase. Skip style nitpicks, pre-existing issues unrelated to the change, and things CI already catches—look for real risks and long-term cost.

## What to look for

- **Breakage:** Does this break existing behavior or callers—directly or indirectly? Are there breaking changes that don't need to be breaking?
- **Fit and hard-to-undo changes:** Does the code live in the right place and match how the codebase already solves this? Watch for unnecessary tangling between unrelated parts or duplicating existing patterns. Scrutinize changes that are hard to reverse later, like database schemas, public APIs, or stored data formats.
- **Production behavior:** Think past the happy path. Check what happens on failures, retries, concurrent requests, rolling deploys (old and new code running side by side), and real data sizes. If it breaks in production, will it be clear why?
- **Clarity and simplicity:** Is this the simplest solution that fits—in both production code and tests? Look for what can be cut: checks for things already guaranteed upstream, dead conditions, over-engineering, and bloated or redundant tests. Are names accurate and clear? Will someone reading this later understand both what it does and why, without the author's context?

## Reporting bar

Clean code is a normal outcome. If nothing clears the bar below, say it looks good and stop—do not hunt for filler or theoretical concerns to prove you reviewed thoroughly.

Only report a finding if it is **new to this change** (not a pre-existing limitation or a baseline assumption shared across the codebase) and clears the bar for its kind:

- **Bugs and runtime risks:** Must have a **plausible trigger** (happens in normal usage or production without a contrived chain of simultaneous events—if stating it in one plain sentence sounds strained, drop it) and **material impact** (breakage, security exposure, or bad data).
- **Design, clarity, and unnecessary code:** Must carry **meaningful long-term cost** (e.g., hard-to-undo schema/API, tangling, misleading names) or a **concrete cut/simplification** in logic or tests—not vague style preferences.

## Wide-impact changes

When a change could ripple across the codebase—for example, editing a widely used helper or shared abstraction, a base class, a schema, or a model's default scope—don't sample a few usages and guess. Fan out with parallel subagents to trace all usages and affected code paths thoroughly and make sure nothing is silently broken.
