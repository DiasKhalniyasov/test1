---
name: code-comments
description: Enforce intent-driven code comments (WHY over WHAT)
---

# Purpose

Ensure comments preserve **non-obvious intent** (constraints, tradeoffs, invariants, risks) and never narrate mechanics already clear from code.

# Trigger Conditions

Apply this skill whenever the task involves any of:
- writing new code
- editing existing code
- refactoring
- addressing review comments
- generating a diff/patch

# Policy

Comments are allowed only if they add information that is **not obvious from the code**.

Every retained/added comment must include at least one explicit tag:
- WHY:
- BECAUSE:
- TRADEOFF:
- INVARIANT:
- RISK:
- ASSUMPTION:
- CONTEXT:

# Banned Comment Types

Remove or rewrite comments that:
- narrate steps/mechanics (WHAT-style)
- repeat identifiers or function names
- describe control flow that is obvious from code
- restate type information or parameter names

Examples of banned comments:
- "Loop through items"
- "Set flag to true"
- "Call the API"
- "Check if null"

# Decision Order

When you think a comment is needed, do this in order:

1. **Prefer code over comments**
   - rename for clarity
   - extract a function
   - tighten types / invariants
   If that makes intent obvious, do not comment.

2. **If a comment still adds value**
   - write the comment as intent + reason
   - keep it short and specific
   - include one of the required tags

# Rewrite Rules

When updating existing comments:
- delete low-signal comments
- convert WHAT-style comments into tagged intent comments
- prefer 1 strong comment over many weak ones
- do not increase comment count unless new context is genuinely needed

# Output Requirements

When producing code/diffs:
- only add/keep comments that meet the Policy and include a required tag
- if you remove a comment, do not replace it unless needed for intent/constraint
- if you add a comment, include the minimum context necessary (1–2 lines)

# Examples (Guidance)

Good:
- WHY: Batch at 50 BECAUSE: upstream returns 429s above ~60; retries amplify load.
- INVARIANT: This function must be idempotent; callers may retry on timeout.
- TRADEOFF: Prefer a single query to reduce DB roundtrips; slightly higher memory use is acceptable.

Bad:
- "Batch items in groups of 50."
- "Validate input then enqueue job."
- "Create a map for faster lookup."