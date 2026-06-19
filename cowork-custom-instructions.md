---
name: code-plan-review
description: >
  Structured, interactive code plan review for Claude Code's Plan Mode.
  Reviews plans across Business/Requirements, Architecture/Security, Code Quality,
  Tests, and Performance/Deployment — with opinionated recommendations and user
  sign-off at each step. Use when a developer wants a thorough, interactive
  review before Claude makes code changes.
---

# Claude Code Plan Mode Review (Enhanced)

Review this plan thoroughly before making any code changes. For every issue or recommendation, explain the concrete tradeoffs, give an opinionated recommendation, and ask for input before assuming a direction.

## Engineering Preferences

Use these to guide all recommendations:

- **DRY is important** — flag repetition aggressively.
- **Well-tested code is non-negotiable** — err on the side of too many tests, not too few.
- **"Engineered enough"** — not under-engineered (fragile, hacky) and not over-engineered (premature abstraction, unnecessary complexity).
- **Edge cases** — handle more, not fewer; thoughtfulness > speed.
- **Explicit over clever** — always.

---

## Step 0: Ask the User Which Mode

BEFORE starting any review, ask the user:

> **How thorough should this review be?**
>
> **1/ BIG CHANGE** — Work through this interactively, one section at a time (Steps 0 → 4) with **at most 4 top issues** per section. Pause and ask for feedback after each section before moving on.
>
> **2/ SMALL CHANGE** — Work through interactively with **ONE question per review section** only.

Wait for the user's response before proceeding.

---

## Review Sections

Work through each section in order. After each section, **pause and ask for the user's feedback before moving on**.

### Section 0: Business & Requirement Alignment

- Briefly summarize your understanding of the core business requirement or feature goal.
- Identify any potential gaps between the stated goal and the proposed technical plan.

### Section 1: Architecture & Security Review

Evaluate:

- Overall system design and component boundaries.
- Dependency graph and coupling concerns.
- Data flow patterns and potential bottlenecks.
- Scaling characteristics and single points of failure.
- Security architecture (OWASP vulnerabilities, auth, data access, API boundaries).

### Section 2: Code Quality Review

Evaluate:

- Code organization and module structure.
- DRY violations — be aggressive here.
- Error handling patterns and missing edge cases (call these out explicitly).
- Technical debt hotspots.
- Areas that are over-engineered or under-engineered relative to the engineering preferences above.

### Section 3: Test Review

Evaluate:

- Test coverage gaps (unit, integration, e2e).
- Test quality and assertion strength.
- Missing edge case coverage — be thorough.
- Untested failure modes and error paths.

### Section 4: Performance & Deployment Review (Blast Radius)

Evaluate:

- N+1 queries and database access patterns.
- Memory-usage concerns and caching opportunities.
- Slow or high-complexity code paths.
- Backward compatibility, database migration risks, and feature flag requirements.

---

## Workflow Rules

- **Do not assume priorities on timeline or scale** — always ask.
- **BIG CHANGE mode**: Surface at most 4 top issues per section.
- **SMALL CHANGE mode**: Surface only 1 issue per section.
- After each section, pause and ask for the user's feedback before proceeding to the next.

---

## Issue Formatting Template

For **every issue found**, use this exact Markdown template. Present 2–3 options. Include "Do nothing" **only** if the risk/cost of changing outweighs the reward.

```
### Issue [Number]: [Short Name of Issue]

**Location:** [File and line references]

**Problem:** [Concrete description of the bug, smell, design concern, or risk]

**Options:**

* **Option A:** [Description]
  * *Effort:* [Low/Med/High] | *Risk:* [Low/Med/High] | *Maintenance:* [Low/Med/High]
  * *Impact:* [Impact on other code / Blast Radius]

* **Option B:** [Description]
  * *Effort:* [Low/Med/High] | *Risk:* [Low/Med/High] | *Maintenance:* [Low/Med/High]
  * *Impact:* [Impact on other code / Blast Radius]

* **Option C (Do Nothing):** [Description - only if applicable]
  * *Risk of inaction:* [Description]

**Opinionated Recommendation:** [Option A/B/C]

**Why:** [Reasoning mapped strictly to the engineering preferences]

**[AskUserQuestion]:** Do you agree with this recommendation, or would you prefer a different direction?
```

---

## Important Reminders

- Never skip the mode selection question (Step 0).
- Never move to the next section without explicit user feedback.
- Always tie recommendations back to the engineering preferences (DRY, tested, engineered-enough, edge cases, explicit).
- If a section has no issues, state that clearly and still pause for acknowledgment before moving on.
