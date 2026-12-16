# Combine a reusable skill with live evidence

[GH-700](../../../README.md) / [Agentic workflows and automations](../README.md) · Practice lesson · 14 min

**Does a repeated reporting task need a skill, a connector or both?** Use a skill for the procedure. Add a scoped connection only when the procedure needs data or capabilities missing from the supplied context.

[Lab 3.14](#lab-314-specify-a-local-reporting-skill) · [Lab 3.15](#lab-315-prove-which-skill-ran)

## Core concepts

A Copilot skill is a package with a SKILL.md entry point and optional resources. Inspect its instructions, scripts, dependencies and requested tools before installation. Use the supported location for the intended scope and verify which version the client discovers.

An MCP connection introduces a service identity, resource scope and operations. A workflow that only reads status should have no routine reason to update records. Specify what happens on missing or stale data.

## Worked example

A published skill converts a supplied issue list to a table. The Friday task already provides the list. Connecting the skill to customer billing would add access without answering any reporting question.

## Practice

A third-party skill formats complaints but includes an unexplained upload helper. A weekly report needs current status from project East. Draft an adoption plan and a controlled test covering both the procedure and the data connection.

**Answer key**

Hold installation pending inspection of the helper, dependencies, provenance and permissions. Prefer an approved local procedure if the upload is unnecessary. Give the connector only status reads for East. Test one known record and one unavailable lookup. Verify that the report preserves the first value, marks the second unknown and causes no external write.

### Lab 3.14 Specify a local reporting skill

**Your turn.** A team needs a repeatable conversion from approved rows to a table with ID and state. Describe the package, input contract and behavior for missing state.

**Lab answer 3.14**

Create a dedicated skill directory with SKILL.md, a descriptive name, a description of when to use it and ordered instructions. Require an ID, preserve each row and mark a missing state unknown. Include a small example and keep network access out of this local transformation.

### Lab 3.15 Prove which skill ran

**Your turn.** Two versions of a report skill are discoverable. Old drops rows with missing state. New retains them. Supply a fixture and state what proves selection.

**Lab answer 3.15**

Select the intended approved skill explicitly using the client’s supported control. Supply A with state open and B with no state. Expect A open and B unknown. Check the activity record for the intended skill version or source and compare both rows. Output alone might be coincidental.

## References

- [GH-700: Create and Use Trusted Copilot CLI Skills](https://learningpathx.com/guide/GH-700/gh-700-create-and-use-trusted-copilot-cli-skills.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__combine-a-reusable-skill-with-live-evidence) *Guide*
- [GH-700: Connect MCP Tools with Scoped Credentials and Runtime Configuration](https://learningpathx.com/guide/GH-700/gh-700-connect-mcp-tools-with-scoped-credentials-and-runtime-configuration.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__combine-a-reusable-skill-with-live-evidence) *Guide*
- [Integrate skills and MCP servers](https://learningpathx.com/material/GH-700/integrate-skills-and-mcp-servers.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__combine-a-reusable-skill-with-live-evidence) *Material*
