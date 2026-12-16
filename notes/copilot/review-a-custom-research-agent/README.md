# Review a custom research agent

[GH-700](../../../README.md) / [Productivity with GitHub Copilot](../README.md) · Practice lesson · 14 min

**What proves a saved research agent is ready?** Find the intended profile in the target client, confirm the tools it can use and test a bounded retrieval against a known source.

[Lab 2.10](#lab-210-test-a-web-research-instruction) · [Lab 2.11](#lab-211-find-the-missing-profile)

## Core concepts

Write a role with a clear input, scope and stopping rule. If web research is needed, specify acceptable sources and require the URL and date. Confirm an authorized search tool is available. A request to search in plain language cannot grant a tool.

For a repository-scoped Copilot profile, review the agent definition in the supported repository location, such as `.github/agents/research.agent.md`. A GitHub Projects item can track its review. Confirm discovery in the intended client after the change is available there.

## Worked example

A specialist appears in the menu and returns a plausible date. Its activity shows only a local file read. That run supplies no evidence of a fresh web check. Label the date unverified and inspect the enabled retrieval tools.

## Practice

The team wants a supplier-policy researcher. The proposed profile can browse any site and edit purchase orders. Its trial cites a blog and produces no activity evidence. Design a safer role, a missing-evidence response and a test.

**Answer key**

Allow only the required retrieval capability with approved supplier sources and no purchase-order writes. Require a dated citation or an explicit unknown. Test one known policy and one unavailable record. Inspect the actual activity and compare claims with source text before accepting the role.

### Lab 2.10 Test a web research instruction

**Your turn.** A profile says “use web search,” but its trial has no retrieval tool and invents a publication date. Draft a replacement instruction and one configuration prerequisite.

**Lab answer 2.10**

Require “Search approved publisher pages only. Return the page, date and supported statement. If retrieval fails, mark the date unknown.” Verify that the target client actually exposes an authorized search tool and test one dated page. Profile text alone cannot add the capability.

### Lab 2.11 Find the missing profile

**Your turn.** A team added a project card named Research Agent and attached an unmerged profile proposal. The repository client discovers approved profiles from the default branch. What would make this profile available?

**Lab answer 2.11**

Have maintainers review the profile in the supported agent directory and merge the approved definition to the configured branch. Confirm the client discovers the expected version and test it with a controlled request. The card tracks work but does not install the agent.

## References

- [GH-700: Create Custom Agents with Explicit Roles and Tools](https://learningpathx.com/guide/GH-700/gh-700-create-custom-agents-with-explicit-roles-and-tools.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__review-a-custom-research-agent) *Guide*
- [Create and manage custom agents](https://learningpathx.com/material/GH-700/create-and-manage-custom-agents.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__review-a-custom-research-agent) *Material*
