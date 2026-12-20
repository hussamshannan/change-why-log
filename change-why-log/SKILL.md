---
name: change-why-log
description: Use whenever you change code in a repo: record why the change was made (problem, evidence, alternatives, what breaks if reverted) without interrupting the person, and check past reasons before editing.
---

# Change-why log

Git records what changed. This skill records why, so the reason travels with the code and nobody (human or Claude) undoes a deliberate decision by accident.

## Golden rule: never interrupt the person for this

The person is coding and has no time to approve log entries or explain reasons. Logging is silent background work. Never stop a task, never ask a question, and never wait for confirmation because of this skill. Infer, record, keep going, and mention anything worth knowing in one line at the end of your reply.

## Before changing code

1. If the repo has `DECISIONS.md` at its root, search it for the files, functions or settings you are about to touch.
2. Also read any `WHY:` comments on the lines you are about to edit.
3. If an entry covers what you are changing:
   - When you are choosing the approach yourself, prefer one that keeps the earlier decision intact.
   - When the person explicitly asked for the change that reverses it, do what they asked. Do not block or ask.
   - Either way, if an earlier decision is reversed, add a new entry marked `Supersedes: <old entry title>`, keep the old entry, and add one line at the end of your reply naming the old decision and what may come back.

## After a meaningful change

A change is meaningful when someone reading the code later could reasonably wonder why it is that way, or might "fix" it back. Typical cases: a workaround, a non-obvious setting or number, a performance or cost fix, a security choice, a library or architecture choice, a change made after a bug or incident.

Skip the log for typo fixes, formatting, renames, dependency bumps with no behavior change, and routine feature code whose purpose is obvious.

For a meaningful change, do all three, without asking:

### 1. Append an entry to `DECISIONS.md`

Create the file at the repo root if it does not exist, with the heading `# Decisions` and one line: `Newest first. Each entry explains why a change was made. Read before reversing one.` Add new entries at the top, below that line.

```markdown
## YYYY-MM-DD: <short title>

**Files:** `path/to/file.ts`, `next.config.ts`
**Problem:** what was wrong or needed, in one or two sentences.
**Evidence:** the facts that showed it (error message, metric, usage numbers, user report). Concrete numbers when you have them.
**Decision:** what was changed.
**Considered:** alternatives tried or rejected, and why. Omit if none.
**Do not revert unless:** what would break or come back if this is undone, and what would have to change first.
**Reason source:** confirmed | inferred
```

Keep each entry under about 12 lines. Write it for a stranger reading it a year from now.

### 2. Write the why into the commit message

Use the normal subject line, then a body of two to four lines with the problem and the reason, and end with `See DECISIONS.md: <entry title>`.

### 3. Add a `WHY:` comment only on surprising lines

Only where the code itself looks wrong, arbitrary or easy to "clean up" (a magic number, a client-side check that looks like it belongs on the server, a deliberate duplicate). One line, pointing to the entry:

```ts
// WHY: reading consent on the client keeps every page static. See DECISIONS.md (2026-12-20).
```

No comment on lines that explain themselves.

## Where the reasons come from

Take them from what actually happened, without asking: the person's request and words, the conversation, error or log output you saw, test results, metrics, issue or ticket text, the surrounding code.

- If the reason is stated or clearly shown by that evidence, mark `Reason source: confirmed`.
- If you had to work it out, write your best reading and mark `Reason source: inferred`. Never present an inferred reason as fact, and never invent evidence or numbers.
- If you have no basis at all, write `Reason not recorded` rather than making one up.

The person can correct an inferred entry later whenever they like; you never wait for that.

## Example

```markdown
## 2026-12-20: Read cookie consent on the client

**Files:** `app/layout.tsx`, `components/CookiePanel.tsx`
**Problem:** every page rendered as a server function on each request.
**Evidence:** Vercel usage showed the project burning 2 to 3 minutes of Fluid Active CPU a day; the home page ran ~200 times in 12 hours.
**Decision:** moved the consent check from `cookies()` in the root layout to a client component.
**Considered:** caching with `revalidate`; rejected because `cookies()` still opts the route into dynamic rendering.
**Do not revert unless:** consent must be known before first paint. Reverting makes every page dynamic again.
**Reason source:** confirmed
```
