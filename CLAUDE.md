# Working in this repo

## How John works here: verify-first (Lauren's workflow)

John's own rule for every session in this repo (full version: the vault's `90-System/Verify-First-Workflow.md` and `90-System/Pod-Workflow.md`, also in Claude Code memory). In short:

- Ticket first. Then a check that fails on the problem (RED), then the fix (GREEN), as two separate steps.
- Verify like the real user, never as admin, in the real app on a laptop and a phone, with screenshots. Most of the effort goes to checking.
- Every report shows proof: the failing and passing lines, the test run, the screenshots.
- Fix the real cause. No workarounds, guesses, skipped or flaky tests. A wording change gets a check too.
- Code that saves, loads, deletes or signs in always gets a fresh reviewer.
- One small commit per change, signed as John, in his own first-person voice, with no Claude lines. One PR per ticket.
