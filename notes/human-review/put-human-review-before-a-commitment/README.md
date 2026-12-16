# Put human review before a commitment

[GH-700](../../../README.md) / [Human review and supervision](../README.md) · Practice lesson · 14 min

**When should a person take over from an assistant?** Place a decision before an external promise, a change in audience or a consequential action that exceeds the agreed scope. Tie the decision to the exact artifact.

[Lab 4.2](#lab-42-compare-two-levels-of-autonomy) · [Lab 4.3](#lab-43-route-a-blocked-tool-request)

## Core concepts

Planning mode helps a reviewer inspect a proposed approach. Interactive work supports clarification as questions arise. A supported autopilot mode can carry out bounded steps with less intervention. The collaboration mode and the actual tool permissions answer different questions.

For each escalation, specify the triggering condition, reviewer, requested decision and default behavior when nobody responds. Approval to prepare a draft leaves distribution and commercial promises as separate decisions.

## Worked example

A sales assistant may summarize an existing policy. A customer asks for an exception. Route the exception to the policy owner before promising anything. The assistant may prepare an evidence summary while the decision is pending.

## Practice

An agent can read account notes and prepare a renewal draft. It proposes a discount, an update to the billing tool and an email. The account owner can approve wording, finance controls discounts and no one has approved sending. Choose a working mode and list the gates and fallback.

**Answer key**

Start in plan mode to separate the actions. Use interactive review for the exception. Route the amount and supporting policy to finance, then submit the revised text to the account owner. Keep billing writes and email blocked until separately authorized. If a reviewer is unavailable, preserve a pending draft and its decision log.

### Lab 4.2 Compare two levels of autonomy

**Your turn.** A nightly job formats approved IDs in a disposable workspace. A second task negotiates exceptions with a customer. Both offer plan, interactive and autopilot modes. Where might less supervision be appropriate?

**Lab answer 4.2**

The repeatable formatting job can use bounded autopilot if the permitted tools, validation and stop rule are already in place. Use planning and interactive human judgment for the exception. Selecting a mode cannot confer permission to negotiate or send.

### Lab 4.3 Route a blocked tool request

**Your turn.** A read-only assistant requests a write to a customer record. The account manager approves the wording but the operations owner is unavailable. The approval window expires in ten minutes. Specify the fallback.

**Lab answer 4.3**

Keep the write blocked, save the proposed change for the operations owner and record the request, target and expiry. On timeout mark it pending or expired under the team policy. Wording approval cannot take the place of permission to change the record.

## References

- [GH-700: Place Human Approvals and Escalation in Agent Work](https://learningpathx.com/guide/GH-700/gh-700-place-human-approvals-and-escalation-in-agent-work.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__put-human-review-before-a-commitment) *Guide*
- [Design human review and validation practices](https://learningpathx.com/material/GH-700/design-human-review-and-validation-practices.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__put-human-review-before-a-commitment) *Material*
