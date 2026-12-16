# Schedule a recurring business task

[GH-700](../../../README.md) / [Agentic workflows and automations](../README.md) · Practice lesson · 11 min

**Should the report run on a laptop or in a shared service?** Choose an available runtime that can access the permitted inputs when the trigger fires. Assign an owner who can inspect failures and stop future runs.

[Lab 3.10](#lab-310-handle-a-duplicate-trigger)

## Core concepts

A recurring task needs a trigger, a time zone, an input window and an output destination. Check whether the chosen client and plan support that combination. Local execution may depend on a particular device. A shared cloud task still needs the right repository access and an accountable owner.

Choose an allowed model using a known test set. Restrict the tool list to the operations the run needs. Include a stable week identifier so a repeated trigger does not create a second report for the same window.

## Worked example

A local export exists only on an analyst’s laptop. Moving the schedule to a cloud runtime leaves the input unavailable. Arrange an authorized source the runtime can read or keep a monitored local process with a fallback owner.

## Practice

The team needs a draft at 09:00 UTC every Monday using the previous complete week. The source is a shared approved tracker. Devices are often offline. Model L passed the citation test. Model M missed two citations. Select the runtime, trigger, prompt, model and tools.

**Answer key**

Use an eligible shared runtime with a designated owner. Schedule Monday 09:00 UTC and define the previous Monday 00:00 through this Monday 00:00 exclusive. Ask L for one draft with IDs and unresolved items. Permit tracker reads and the approved draft destination only. Test a duplicate trigger against the same week identifier.

### Lab 3.10 Handle a duplicate trigger

**Your turn.** The period key is W42. At 09:00 a scheduled run starts. At 09:02 a manual retry arrives for W42 while the original is still running. What should the task do before preparing another draft?

**Lab answer 3.10**

Look up W42 in the run ledger and reserve the period only once. While the first run owns it, report the existing run to the operator. If it fails, reconcile its draft and delivery record before permitting a replacement. A different trigger does not create a different reporting week.

## References

- [GH-700: Configure Copilot Automations for Recurring Business Work](https://learningpathx.com/guide/GH-700/gh-700-configure-copilot-automations-for-recurring-business-work.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__schedule-a-recurring-business-task) *Guide*
- [Implement automations](https://learningpathx.com/material/GH-700/implement-automations.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__schedule-a-recurring-business-task) *Material*
