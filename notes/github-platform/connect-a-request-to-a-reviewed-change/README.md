# Connect a request to a reviewed change

[GH-700](../../../README.md) / [GitHub platform features](../README.md) · Practice lesson · 11 min

**How can a reviewer tell which proposal resolves a request?** Link the issue, project item and pull request. Identify the destination branch and ask an authorized reviewer to check the current change.

[Lab 1.21](#lab-121-maintain-an-operating-procedure)

## Core concepts

An issue captures the need and acceptance criteria. A pull request (PR) presents a change from a head branch into a base branch. Assignment identifies responsibility for the proposal. A review request directs attention to the decision. Approval depends on the applicable rules.

Keep durable operating instructions in a maintained wiki when its audience and permissions fit. A wiki page can explain the procedure while the issue retains the history of one request.

## Worked example

Issue 15 asks for a clearer renewal policy. A PR changes a draft for another region. Matching titles are insufficient. Check the actual edited file, destination branch and acceptance criteria before asking for approval.

## Practice

Issue 31 requests a correction to the current handbook on main. A branch called refund-note holds the edit. Jo owns the change and Kai is the policy reviewer. Specify the PR direction, responsible people, links and one protection rule. Where should future staff find the approved procedure?

**Answer key**

Open the PR from refund-note into main with a description linking issue 31 and showing the corrected wording. Assign Jo and request review from Kai. Track the issue and PR in the relevant project. Require current approval on the protected target. After acceptance, update the authorized wiki with the effective procedure and a link to the decision.

### Lab 1.21 Maintain an operating procedure

**Your turn.** A wiki page still says “one reviewer” after a policy change requiring two. A draft issue describes a possible third reviewer. Draft the update and one follow-up.

**Lab answer 1.21**

Update the current page to say two reviewers, identify the approved policy and effective date, and verify that authorized staff can find it from the index. Keep the third-reviewer discussion on the open issue until a decision is recorded.

## References

- [GH-700: Trace Business Work from Issues to Pull Requests](https://learningpathx.com/guide/GH-700/gh-700-trace-business-work-from-issues-to-pull-requests.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__connect-a-request-to-a-reviewed-change) *Guide*
- [Track and capture work](https://learningpathx.com/material/GH-700/track-and-capture-work.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__connect-a-request-to-a-reviewed-change) *Material*
- [GH-700: Maintain Shared Operational Documentation in GitHub Wikis](https://learningpathx.com/guide/GH-700/gh-700-maintain-shared-operational-documentation-in-github-wikis.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__connect-a-request-to-a-reviewed-change) *Guide*
