# Agentic workflows and automations

[GH-700 home](../../README.md) · Domain 3 · 25–30% · [Browse readings](#study-resources)

**Which decisions should a workflow make?** Separate fixed counting rules from language judgments, inspect a workflow before it runs and limit the actions a recurring report may take.

Start with [Design a feedback triage workflow](design-a-feedback-triage-workflow/README.md).

1. Use exact rules for counts and eligibility.
2. Give the agent a bounded language task.
3. Validate proposed changes before a writer acts.

## Try it

Each issue has a numeric age and an unstructured description. Which step needs a model to apply a seven-day limit?

**Answer.** Neither age comparison nor counting requires a model. Use one only if a separate task, such as explaining the complaint, benefits from language interpretation.

<a id="study-resources"></a>

## Explore by topic

### Design a feedback triage workflow

Which parts of a weekly feedback report belong to an agent? Count eligible records with explicit rules. Give the agent the narrower job of interpreting comments, then require evidence for each claim before anyone acts.

[Practice this decision](design-a-feedback-triage-workflow/README.md) · 15 min

- [GH-700: Design Agentic Workflows Around Business Decisions](https://learningpathx.com/guide/GH-700/gh-700-design-agentic-workflows-around-business-decisions.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Guide*
- [Design agentic workflows and automations](https://learningpathx.com/material/GH-700/design-agentic-workflows-and-automations.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Material*
- [GH-700: Build a Skills-Based Learning Roadmap](https://learningpathx.com/guide/GH-700/gh-700-build-a-skills-based-learning-roadmap.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Guide*

### Review a workflow before it runs

Which files should a reviewer inspect before enabling a weekly digest? Compare the Markdown definition with its generated GitHub Actions workflow. Verify both express the intended trigger, permissions and outputs.

[Practice this decision](review-a-workflow-before-it-runs/README.md) · 14 min

- [GH-700: Author and Compile GitHub Agentic Workflows](https://learningpathx.com/guide/GH-700/gh-700-author-and-compile-github-agentic-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Guide*
- [Implement agentic workflows](https://learningpathx.com/material/GH-700/implement-agentic-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Material*

### Limit proposed actions and critique rounds

How can a workflow improve its own draft without running indefinitely? Give the critique step a measurable test, a fixed revision budget and an exit for unresolved claims. Check requested effects separately.

[Practice this decision](limit-proposed-actions-and-critique-rounds/README.md) · 11 min

- [GH-700: Constrain Workflow Effects with Permissions and Safe Outputs](https://learningpathx.com/guide/GH-700/gh-700-constrain-workflow-effects-with-permissions-and-safe-outputs.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Guide*

### Schedule a recurring business task

Should the report run on a laptop or in a shared service? Choose an available runtime that can access the permitted inputs when the trigger fires. Assign an owner who can inspect failures and stop future runs.

[Practice this decision](schedule-a-recurring-business-task/README.md) · 11 min

- [GH-700: Configure Copilot Automations for Recurring Business Work](https://learningpathx.com/guide/GH-700/gh-700-configure-copilot-automations-for-recurring-business-work.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Guide*
- [Implement automations](https://learningpathx.com/material/GH-700/implement-automations.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Material*

### Combine a reusable skill with live evidence

Does a repeated reporting task need a skill, a connector or both? Use a skill for the procedure. Add a scoped connection only when the procedure needs data or capabilities missing from the supplied context.

[Practice this decision](combine-a-reusable-skill-with-live-evidence/README.md) · 14 min

- [GH-700: Create and Use Trusted Copilot CLI Skills](https://learningpathx.com/guide/GH-700/gh-700-create-and-use-trusted-copilot-cli-skills.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Guide*
- [GH-700: Connect MCP Tools with Scoped Credentials and Runtime Configuration](https://learningpathx.com/guide/GH-700/gh-700-connect-mcp-tools-with-scoped-credentials-and-runtime-configuration.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Guide*
- [Integrate skills and MCP servers](https://learningpathx.com/material/GH-700/integrate-skills-and-mcp-servers.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=domain_reference__workflows) *Material*
