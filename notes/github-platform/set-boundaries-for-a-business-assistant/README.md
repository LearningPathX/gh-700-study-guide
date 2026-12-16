# Set boundaries for a business assistant

[GH-700](../../../README.md) / [GitHub platform features](../README.md) · Practice lesson · 14 min

**Can a team use real complaints to test a new assistant?** First check the permitted purpose, fields, destination and reviewer. Use a fictional record when a real one adds no evidence to the test.

[Lab 1.10](#lab-110-place-three-kinds-of-guidance) · [Lab 1.11](#lab-111-decide-whether-to-connect-a-tool)

## Core concepts

A support record may combine public product facts, customer identifiers and private notes. Match the proposed use to the organization’s approved data classes. Remove unnecessary fields before sharing context. Keep credentials in the approved secret store and limit access to the service that needs them.

A prompt describes the immediate task. Instructions state recurring expectations. A skill packages a procedure and supporting resources. A Model Context Protocol (MCP) server can expose data or actions. Each new connection adds an access decision. Start with the smallest sufficient input.

## Worked example

An approved exercise checks whether summaries include report IDs. The original ticket also contains an email address and an internal account reference. A fictional report with a test ID is enough to evaluate formatting. There is no reason to connect the assistant to the live customer system.

## Practice

Policy permits sanitized categories and issue numbers in a restricted project. An analyst proposes copying names, transcripts and a service credential into a prompt. A model will rank customers for faster service using their writing style. Identify the permitted inputs, fix the credential handling and replace the ranking rule.

**Answer key**

Use approved categories and issue numbers only. Keep the credential out of the prompt and reports. If access becomes necessary, have the responsible service retrieve it through the approved store. Writing style can penalize language differences. Apply a published impact rubric, allow human correction and review examples where the model cannot establish severity.

### Lab 1.10 Place three kinds of guidance

**Your turn.** Every brief must omit customer names. This week uses export W9. A recurring procedure deduplicates accounts and produces a table. Assign each requirement to the most useful form of guidance.

**Lab answer 1.10**

Put the standing privacy rule in durable instructions and enforce it in review. Supply W9 in the current prompt. Package the repeatable procedure and worked test in a skill. Never rely on model instructions alone to enforce access.

### Lab 1.11 Decide whether to connect a tool

**Your turn.** The team has an approved static export for Friday. A second task needs the current status of one restricted order. What additional access is justified for each?

**Lab answer 1.11**

Use the export for Friday. For the live lookup, first check whether an existing approved tool covers the need. If it does not, consider an MCP server exposing only the authorized read for that order. Decline a general write-capable integration.

## References

- [GH-700: Apply Governance Controls to Copilot Business Work](https://learningpathx.com/guide/GH-700/gh-700-apply-governance-controls-to-copilot-business-work.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__set-boundaries-for-a-business-assistant) *Guide*
- [Apply GitHub management best practices and policies](https://learningpathx.com/material/GH-700/apply-github-management-best-practices-and-policies.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__set-boundaries-for-a-business-assistant) *Material*
- [GH-700: Certification Scope and the Agentic AI Business Role](https://learningpathx.com/guide/GH-700/gh-700-certification-scope-and-the-agentic-ai-business-role.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__set-boundaries-for-a-business-assistant) *Guide*
