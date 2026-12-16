# Stop a run without repeating its effects

[GH-700](../../../README.md) / [Human review and supervision](../README.md) · Practice lesson · 14 min

**Should a failed workflow be retried immediately?** Identify the exact run and last confirmed step. Reconcile actions already accepted by other systems before deciding what is safe to repeat.

[Lab 4.5](#lab-45-steer-the-right-session) · [Lab 4.7](#lab-47-check-the-stop-boundary)

## Core concepts

A running interactive session may accept a narrower instruction. An unattended workflow may instead require cancellation and a corrected definition for a future run. Use the controls available for that specific execution. A new chat about a problem may leave the old run untouched.

A timeout leaves uncertainty about the receiving service. Capture the request identifier and compare it with the destination record. Cancelling future work cannot retract an accepted message. Check scheduled triggers separately if the same error could recur.

## Worked example

Run 8 prepared a summary and sent request S. The notification service recorded S while the workflow timed out. Reconcile S with the receiving channel. Repeating the entire run could produce a second announcement.

## Practice

Run 91 is still drafting for an unauthorized audience. Run 90 failed after issuing request A5. The receiver shows A5 accepted. A supervisor approved only the internal version of the brief. State what to stop, what to reject and what can be retried.

**Answer key**

Stop run 91 using its actual control and verify whether it performed any actions. Reject the new audience and request an internal revision. For run 90, preserve the A5 receipt and check the delivery outcome. Do not retry the accepted send. Resume only an independently safe unfinished step after reconciling the records.

### Lab 4.5 Steer the right session

**Your turn.** Session S1 is analysing April and supports steering. S2 is producing an unrelated May brief. You notice that S1 includes test accounts. No external action has occurred. Write the intervention and verification.

**Lab answer 4.5**

Address S1 directly with “Exclude test accounts from April, recompute distinct accounts and show the excluded IDs before drafting.” Check that S1 acknowledged the change and inspect its revised population. Leave S2 untouched. If steering is unavailable, pause or stop the affected work for correction.

### Lab 4.7 Check the stop boundary

**Your turn.** A daily automation has one active run and another scheduled for tomorrow. A manager wants both paused. The current run has already created a draft. List the checks before reporting that work has stopped.

**Lab answer 4.7**

Cancel the intended active run and confirm its terminal state. Pause the future trigger separately through an authorized control and verify no other run is queued. Locate the existing draft and check for delivery receipts. Keep or withdraw that draft only under the appropriate decision.

## References

- [GH-700: Steer and Stop Agent Runs Without Assuming Rollback](https://learningpathx.com/guide/GH-700/gh-700-steer-and-stop-agent-runs-without-assuming-rollback.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__stop-a-run-without-repeating-its-effects) *Guide*
- [GH-700: Diagnose Agent Workflow Failures Before Retrying](https://learningpathx.com/guide/GH-700/gh-700-diagnose-agent-workflow-failures-before-retrying.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__stop-a-run-without-repeating-its-effects) *Guide*
- [Interact with agentic workflows](https://learningpathx.com/material/GH-700/interact-with-agentic-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__stop-a-run-without-repeating-its-effects) *Material*
