# change-why-log

A Claude skill that records **why** every meaningful code change was made, so the reason travels with the code.

Git remembers what changed. This skill remembers the reasons: the problem, the evidence, what was tried, and what breaks if someone reverts it.

## What it does

- **Before editing**, Claude checks `DECISIONS.md` and any `WHY:` comments for the code it's about to touch, so it doesn't silently undo an earlier decision.
- **After a meaningful change**, Claude:
  1. adds a short entry to `DECISIONS.md` at the repo root,
  2. writes the reason into the commit message,
  3. adds a one-line `WHY:` comment only on lines that look surprising out of context.
- **Never interrupts you.** It infers the reason from your request, the conversation, errors, logs and test results, and marks each entry `confirmed` or `inferred` so a guess never passes as fact.
- Skips trivial changes (typos, formatting, renames).

## Install

**Claude Code:** copy the `change-why-log` folder into `~/.claude/skills/` (all projects) or `.claude/skills/` in a repo (that project only).

**Claude app:** download this repo as a ZIP and upload the `change-why-log` folder as a skill in Settings, if your plan allows custom skills.

## Example entry

```markdown
## 2026-12-20: Read cookie consent on the client

**Files:** `app/layout.tsx`, `components/CookiePanel.tsx`
**Problem:** every page rendered as a server function on each request.
**Evidence:** the home page ran ~200 times in 12 hours, burning CPU daily.
**Decision:** moved the consent check from `cookies()` to a client component.
**Do not revert unless:** consent must be known before first paint.
**Reason source:** confirmed
```
