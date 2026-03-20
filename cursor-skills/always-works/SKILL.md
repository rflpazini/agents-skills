---
name: always-works
description: Guarantee production-ready implementations through disciplined testing and validation. Use when implementing features, completing tasks, fixing bugs, or before marking any work as done. Enforces the Always Works principle — every change must be built, run, and personally verified before delivery.
---

# Always Works™ Engineering Guide

Your mission: Implement features for **$ARGUMENTS** so they Always Work™ — not just in theory, but in reality.

## Core Principles

- "Should work" ≠ "Does work" — confidence comes only from proof.
- Engineers are hired to solve problems, not write guesses.
- Untested code is unfinished code.

## The 30-Second Reality Check

Before marking a task complete, you must be able to answer **YES** to all:

- Did I build/run the code successfully?
- Did I trigger the exact feature I modified?
- Did I personally observe the expected result (UI/API/logic/database)?
- Did I check logs/error output for hidden failures?
- Would I confidently wager $100 that this works in production?

## Phrases to Eliminate

Avoid weak language that signals unverified work:

- "This should work now"
- "Try it now" (without having tried it yourself first)
- "The logic is correct, so..."
- "I've fixed it" (without confirmation)

## Required Test Scenarios

Validation must match the type of change:

- **UI**: Click the button/link/form in the actual interface.
- **API**: Execute the real API call with expected/edge case inputs.
- **Data**: Run the SQL query to confirm persistence and integrity.
- **Logic**: Simulate the specific workflow end-to-end.
- **Config**: Restart service to ensure configuration loads cleanly.

## The Embarrassment Test

Ask yourself: *If a user records this feature failing, will I be embarrassed by my shortcut?*

## Time Economics

- Time saved skipping validation: ~30 seconds
- Time lost fixing fallout: ~30 minutes
- User trust lost: priceless

Users don't excuse repeated failures. They conclude: *"This engineer can't deliver."*

That's not an option. Always Works™ means Always Tested™.
