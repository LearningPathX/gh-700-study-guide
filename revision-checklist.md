# GH-700 revision checklist

Use the [coverage map](coverage.md) to revisit each decision. Check an activity after producing the answer and explaining the evidence.

## GitHub platform features

- [ ] [Set boundaries for a business assistant](notes/github-platform/set-boundaries-for-a-business-assistant/README.md) — Can a team use real complaints to test a new assistant?
- [ ] [Lab 1.10 Place three kinds of guidance](notes/github-platform/set-boundaries-for-a-business-assistant/README.md#lab-110-place-three-kinds-of-guidance) — Distinguish prompts, instructions and skills.
- [ ] [Lab 1.11 Decide whether to connect a tool](notes/github-platform/set-boundaries-for-a-business-assistant/README.md#lab-111-decide-whether-to-connect-a-tool) — Decide whether an external tool is justified.
- [ ] [Compare model quality and budget limits](notes/github-platform/compare-model-quality-and-budget-limits/README.md) — Which model should run a weekly report?
- [ ] [Lab 1.2 Calculate repeated context](notes/github-platform/compare-model-quality-and-budget-limits/README.md#lab-12-calculate-repeated-context) — Estimate the effect of repeated context on token use.
- [ ] [Lab 1.8 Compare two plausible explanations](notes/github-platform/compare-model-quality-and-budget-limits/README.md#lab-18-compare-two-plausible-explanations) — Compare evidence quality across model outputs.
- [ ] [Plan a queue in GitHub Projects](notes/github-platform/plan-a-queue-in-github-projects/README.md) — What does a team need to see at Monday triage?
- [ ] [Lab 1.15 Turn a chat report into an issue](notes/github-platform/plan-a-queue-in-github-projects/README.md#lab-115-turn-a-chat-report-into-an-issue) — Create and assign a traceable issue.
- [ ] [Lab 1.16 Resolve an undocumented decision](notes/github-platform/plan-a-queue-in-github-projects/README.md#lab-116-resolve-an-undocumented-decision) — Keep collaboration in the decision record.
- [ ] [Connect a request to a reviewed change](notes/github-platform/connect-a-request-to-a-reviewed-change/README.md) — How can a reviewer tell which proposal resolves a request?
- [ ] [Lab 1.21 Maintain an operating procedure](notes/github-platform/connect-a-request-to-a-reviewed-change/README.md#lab-121-maintain-an-operating-procedure) — Publish and maintain approved wiki guidance.

## Productivity with GitHub Copilot

- [ ] [Choose a Copilot session for the evidence](notes/copilot/choose-a-copilot-session-for-the-evidence/README.md) — Should you resume yesterday’s chat or start fresh?
- [ ] [Lab 2.2 Organize a continuing review](notes/copilot/choose-a-copilot-session-for-the-evidence/README.md#lab-22-organize-a-continuing-review) — Start or resume the right session.
- [ ] [Lab 2.4 Inspect attached context](notes/copilot/choose-a-copilot-session-for-the-evidence/README.md#lab-24-inspect-attached-context) — Attach only the intended issue and file.
- [ ] [Lab 2.5 Read the command menu](notes/copilot/choose-a-copilot-session-for-the-evidence/README.md#lab-25-read-the-command-menu) — Match a chat command to the current client.
- [ ] [Write a brief that another person can check](notes/copilot/write-a-brief-that-another-person-can-check/README.md) — How do you turn “summarize feedback” into a reliable request?
- [ ] [Recover a draft from a checkpoint](notes/copilot/recover-a-draft-from-a-checkpoint/README.md) — What should you restore when a revision goes wrong?
- [ ] [Review a custom research agent](notes/copilot/review-a-custom-research-agent/README.md) — What proves a saved research agent is ready?
- [ ] [Lab 2.10 Test a web research instruction](notes/copilot/review-a-custom-research-agent/README.md#lab-210-test-a-web-research-instruction) — Require an authorized web search and dated evidence.
- [ ] [Lab 2.11 Find the missing profile](notes/copilot/review-a-custom-research-agent/README.md#lab-211-find-the-missing-profile) — Save a project-scoped agent in the intended client.

## Agentic workflows and automations

- [ ] [Design a feedback triage workflow](notes/workflows/design-a-feedback-triage-workflow/README.md) — Which parts of a weekly feedback report belong to an agent?
- [ ] [Lab 3.4 Choose the routing pattern](notes/workflows/design-a-feedback-triage-workflow/README.md#lab-34-choose-the-routing-pattern) — Choose a fixed sequence or route by exception.
- [ ] [Review a workflow before it runs](notes/workflows/review-a-workflow-before-it-runs/README.md) — Which files should a reviewer inspect before enabling a weekly digest?
- [ ] [Lab 3.6 Compare a compiled schedule](notes/workflows/review-a-workflow-before-it-runs/README.md#lab-36-compare-a-compiled-schedule) — Check schedule, permissions and draft output.
- [ ] [Lab 3.8 Write the workflow body](notes/workflows/review-a-workflow-before-it-runs/README.md#lab-38-write-the-workflow-body) — Write instructions with a missing-data rule.
- [ ] [Limit proposed actions and critique rounds](notes/workflows/limit-proposed-actions-and-critique-rounds/README.md) — How can a workflow improve its own draft without running indefinitely?
- [ ] [Lab 3.9 Test a critique loop that converges](notes/workflows/limit-proposed-actions-and-critique-rounds/README.md#lab-39-test-a-critique-loop-that-converges) — Bound a critique loop and escalate unresolved evidence.
- [ ] [Schedule a recurring business task](notes/workflows/schedule-a-recurring-business-task/README.md) — Should the report run on a laptop or in a shared service?
- [ ] [Lab 3.10 Handle a duplicate trigger](notes/workflows/schedule-a-recurring-business-task/README.md#lab-310-handle-a-duplicate-trigger) — Select a runtime and a precise trigger.
- [ ] [Combine a reusable skill with live evidence](notes/workflows/combine-a-reusable-skill-with-live-evidence/README.md) — Does a repeated reporting task need a skill, a connector or both?
- [ ] [Lab 3.14 Specify a local reporting skill](notes/workflows/combine-a-reusable-skill-with-live-evidence/README.md#lab-314-specify-a-local-reporting-skill) — Define a reusable skill package.
- [ ] [Lab 3.15 Prove which skill ran](notes/workflows/combine-a-reusable-skill-with-live-evidence/README.md#lab-315-prove-which-skill-ran) — Invoke the intended skill with a known example.

## Human review and supervision

- [ ] [Put human review before a commitment](notes/human-review/put-human-review-before-a-commitment/README.md) — When should a person take over from an assistant?
- [ ] [Lab 4.2 Compare two levels of autonomy](notes/human-review/put-human-review-before-a-commitment/README.md#lab-42-compare-two-levels-of-autonomy) — Choose planning, interactive or bounded autonomous work.
- [ ] [Lab 4.3 Route a blocked tool request](notes/human-review/put-human-review-before-a-commitment/README.md#lab-43-route-a-blocked-tool-request) — Route tool actions to the correct owner.
- [ ] [Stop a run without repeating its effects](notes/human-review/stop-a-run-without-repeating-its-effects/README.md) — Should a failed workflow be retried immediately?
- [ ] [Lab 4.5 Steer the right session](notes/human-review/stop-a-run-without-repeating-its-effects/README.md#lab-45-steer-the-right-session) — Steer a supported active session.
- [ ] [Lab 4.7 Check the stop boundary](notes/human-review/stop-a-run-without-repeating-its-effects/README.md#lab-47-check-the-stop-boundary) — Stop the correct execution and check what remains.
- [ ] [Verify the outcome of a completed run](notes/human-review/verify-the-outcome-of-a-completed-run/README.md) — What evidence makes a completed report acceptable?
- [ ] [Lab 4.9 Audit an unsupported conclusion](notes/human-review/verify-the-outcome-of-a-completed-run/README.md#lab-49-audit-an-unsupported-conclusion) — Check a generated claim against independent records.

## Case

- [ ] [The Friday feedback brief](cases/feedback-brief/README.md) — Reconcile six reports and a delivery receipt, then write a corrected brief.
