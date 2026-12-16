# Plan a queue in GitHub Projects

[GH-700](../../../README.md) / [GitHub platform features](../README.md) · Practice lesson · 14 min

**What does a team need to see at Monday triage?** Build a view that exposes the decision, its owner and the next deadline. Keep the underlying issue as the record of the work.

[Lab 1.15](#lab-115-turn-a-chat-report-into-an-issue) · [Lab 1.16](#lab-116-resolve-an-undocumented-decision)

## Core concepts

Begin with a project owner and an existing template that matches the process. A table helps compare dates and impact. A board makes queues visible. Separate fields such as review status, severity and due date allow several views without duplicating issues.

A project role controls the planning surface. Access to a private repository remains a separate consideration. Check a representative user’s ability to open a linked issue as well as their ability to edit the project.

## Worked example

A team creates a board grouped by product. Urgent items remain scattered across six columns. A second table filtered to unresolved urgent items and sorted by due date answers the immediate question while preserving the board.

## Practice

A recurring intake team has a tested triage template and an unrelated release roadmap. Two urgent reports lack owners. One reviewer needs to read private evidence but must not edit planning fields. Choose a starting point, fields, view and permission checks.

**Answer key**

Start from the triage template. Use status, owner, impact and due date. Filter a table to urgent unresolved records without an owner and sort by deadline. Give the reviewer read access to the project and independently verify authorized read access to the private issues. Test that they cannot alter the fields.

### Lab 1.15 Turn a chat report into an issue

**Your turn.** A colleague reports that invoice totals vanish on export. Mina owns billing and issue 8 tracks the export initiative. Describe the new issue and how a colleague can locate it later.

**Lab answer 1.15**

Create an issue with the observed symptom, expected result and a sanitized example. Assign Mina, apply the team’s billing label and link issue 8. Add the issue to the intake project. Keep one canonical issue so further reports can link back.

### Lab 1.16 Resolve an undocumented decision

**Your turn.** A manager accepts a revised due date in a private chat. The project still shows Tuesday and the assignee is working toward Friday. What should change?

**Lab answer 1.16**

Confirm the manager’s authority, record the approved date and reason in the permitted issue discussion, update the project field and notify the assignee there. Keep private chat content out of public records.

## References

- [GH-700: Plan Business Work with GitHub Projects](https://learningpathx.com/guide/GH-700/gh-700-plan-business-work-with-github-projects.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__plan-a-queue-in-github-projects) *Guide*
- [Plan and manage work](https://learningpathx.com/material/GH-700/plan-and-manage-work.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__plan-a-queue-in-github-projects) *Material*
