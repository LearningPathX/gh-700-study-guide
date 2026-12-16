# Design a feedback triage workflow

[GH-700](../../../README.md) / [Agentic workflows and automations](../README.md) · Practice lesson · 15 min

**Which parts of a weekly feedback report belong to an agent?** Count eligible records with explicit rules. Give the agent the narrower job of interpreting comments, then require evidence for each claim before anyone acts.

[Lab 3.4](#lab-34-choose-the-routing-pattern)

## Core concepts

Draw three columns on paper. In the first, put facts a formula can decide. In the second, put judgments that depend on language. In the third, put commitments that need a named owner. A customer promise belongs in the third column even when the first two are automated.

For a weekly digest, filter by time and status, collapse duplicate reports and preserve the source IDs. Ask a model to suggest themes with short explanations. Route ambiguous cases to a reviewer. A fixed sequence suits a known set of inputs. Routing becomes useful when a record needs a different specialist. A long-running agent loop adds little to a fixed count.

Define the counting unit in advance. Three tickets from one shop are three contacts but only one affected shop. If the decision concerns the number of affected shops, count distinct shops.

## Worked example

A product team will investigate a theme if at least two different shops report it. Only confirmed reports count.

| ID | Shop | Status | Comment |
| --- | --- | --- | --- |
| 8 | A | Confirmed | The export ends before Friday. |
| 9 | A | Confirmed | The last day is missing again. |
| 10 | B | Pending | I cannot find the Friday row. |

A model can propose a missing-day theme. The rule counts one confirmed shop, A. A reviewer should check whether 10 describes the same problem and confirm its status. No investigation threshold has been met yet.

## Practice

Keep the same rule. Build a small workflow that produces a candidate theme, qualifying IDs, distinct shop count and next action.

| ID | Shop | Status | Comment |
| --- | --- | --- | --- |
| 21 | C | Confirmed | The PDF cuts off the last column. |
| 22 | D | Confirmed | The rightmost column is absent from the PDF. |
| 23 | D | Confirmed | Same PDF issue as 22. |
| 24 | E | Pending | A spreadsheet column looks odd. |

Identify a step to automate without AI, a step for the agent and the point where a product owner takes over.

**Answer key**

Filter to confirmed items 21, 22 and 23. The agent can suggest “PDF loses the final column” with references to 21 and 22. Keep 23 as corroboration for D. A distinct-shop count gives C and D, so the theme qualifies for investigation.

Route the proposal and evidence to the product owner. Leave 24 unresolved because the status and output format differ. Opening an investigation does not authorize a delivery date. Counting all four rows would confuse contacts, shops and evidence quality.

### Lab 3.4 Choose the routing pattern

**Your turn.** Most requests need one summary. Complaints about an invoice need finance review, while delivery complaints need logistics. A message can contain both. Choose a pattern and define the result for a mixed message.

**Lab answer 3.4**

Use a classification step followed by routes to the relevant owners. Send a mixed message to both authorized queues with one shared case ID and only the necessary evidence for each. Merge their decisions before a single response. A first-match-only rule would drop one concern.

## References

- [GH-700: Design Agentic Workflows Around Business Decisions](https://learningpathx.com/guide/GH-700/gh-700-design-agentic-workflows-around-business-decisions.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__design-a-feedback-triage-workflow) *Guide*
- [Design agentic workflows and automations](https://learningpathx.com/material/GH-700/design-agentic-workflows-and-automations.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__design-a-feedback-triage-workflow) *Material*
- [GH-700: Build a Skills-Based Learning Roadmap](https://learningpathx.com/guide/GH-700/gh-700-build-a-skills-based-learning-roadmap.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__design-a-feedback-triage-workflow) *Guide*
