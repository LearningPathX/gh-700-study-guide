# Human review and supervision

[GH-700 home](../../README.md) · Domain 4 · 20–25% · [Browse readings](#study-resources)

**When should a person intervene?** Choose approval points, handle a failed run and check whether a report reached its intended audience exactly once.

Start with [Put human review before a commitment](put-human-review-before-a-commitment/README.md).

1. Match a decision to its authorized owner.
2. Intervene on the correct session or run.
3. Reconcile external effects before retrying.

## Try it

The job was cancelled after sending a request. Is the recipient list untouched?

**Answer.** The final job state cannot settle this. Look up the external receipt and reconcile any delivery before resuming.

<a id="study-resources"></a>

## Explore by topic

### Put human review before a commitment

When should a person take over from an assistant? Place a decision before an external promise, a change in audience or a consequential action that exceeds the agreed scope. Tie the decision to the exact artifact.

[Practice this decision](put-human-review-before-a-commitment/README.md) · 14 min

- [GH-700: Place Human Approvals and Escalation in Agent Work](https://learningpathx.com/guide/GH-700/gh-700-place-human-approvals-and-escalation-in-agent-work.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__human-review) *Guide*
- [Design human review and validation practices](https://learningpathx.com/material/GH-700/design-human-review-and-validation-practices.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__human-review) *Material*

### Stop a run without repeating its effects

Should a failed workflow be retried immediately? Identify the exact run and last confirmed step. Reconcile actions already accepted by other systems before deciding what is safe to repeat.

[Practice this decision](stop-a-run-without-repeating-its-effects/README.md) · 14 min

- [GH-700: Steer and Stop Agent Runs Without Assuming Rollback](https://learningpathx.com/guide/GH-700/gh-700-steer-and-stop-agent-runs-without-assuming-rollback.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__human-review) *Guide*
- [GH-700: Diagnose Agent Workflow Failures Before Retrying](https://learningpathx.com/guide/GH-700/gh-700-diagnose-agent-workflow-failures-before-retrying.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__human-review) *Guide*
- [Interact with agentic workflows](https://learningpathx.com/material/GH-700/interact-with-agentic-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__human-review) *Material*

### Verify the outcome of a completed run

What evidence makes a completed report acceptable? Review the input population, the claims in the current artifact and the effects recorded at the destination. A completed run answers only the execution question.

[Practice this decision](verify-the-outcome-of-a-completed-run/README.md) · 11 min

- [GH-700: Verify Business Outputs and Bound Agent Critique Loops](https://learningpathx.com/guide/GH-700/gh-700-verify-business-outputs-and-bound-agent-critique-loops.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__human-review) *Guide*
- [Supervise and monitor agentic workflows](https://learningpathx.com/material/GH-700/supervise-and-monitor-agentic-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__human-review) *Material*
