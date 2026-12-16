# Limit proposed actions and critique rounds

[GH-700](../../../README.md) / [Agentic workflows and automations](../README.md) · Practice lesson · 11 min

**How can a workflow improve its own draft without running indefinitely?** Give the critique step a measurable test, a fixed revision budget and an exit for unresolved claims. Check requested effects separately.

[Lab 3.9](#lab-39-test-a-critique-loop-that-converges)

## Core concepts

A reviewer can compare the draft with an approved list of IDs, flag unsupported statements and return specific defects. Rechecking the same statement against the same unsupported summary adds little. Use the original records.

In GitHub Agentic Workflows, safe outputs can pass proposed actions to separate jobs with constrained permissions. Inspect the allowed operation, destination and quantity. A sensible-looking comment can still go to the wrong issue.

## Worked example

A workflow may suggest one comment on issue 19. The draft references issue 20 and requests two comments. Reject the requested actions before a writer applies them. Ask for one corrected proposal, then validate again.

## Practice

A weekly brief allows one initial draft and two revisions. Every price claim needs an approved source ID. Draft 1 lacks two IDs, revision 1 lacks one, and revision 2 still cites an unknown ID. The workflow proposes posting the latest draft anyway. Give the number of drafts, disposition and evidence to retain.

**Answer key**

Three drafts have been evaluated. Stop the loop, block the post and give the reviewer the unsupported claim, attempted ID, source list and version history. A lower defect count does not meet the zero-unsupported-claims rule. Further revision requires new evidence or an explicit new task.

### Lab 3.9 Test a critique loop that converges

**Your turn.** A second run uses the same two-revision budget. Draft 1 lacks an ID. Revision 1 cites an approved record that supports the claim. The writer requests two comments where one is allowed. Which checks pass?

**Lab answer 3.9**

Stop revising after the second draft because the evidence check passes. Reject the two-comment proposal at the action boundary. Correct the action count and recheck the destination before seeking any required approval.

## References

- [GH-700: Constrain Workflow Effects with Permissions and Safe Outputs](https://learningpathx.com/guide/GH-700/gh-700-constrain-workflow-effects-with-permissions-and-safe-outputs.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__limit-proposed-actions-and-critique-rounds) *Guide*
