# Compare model quality and budget limits

[GH-700](../../../README.md) / [GitHub platform features](../README.md) · Practice lesson · 14 min

**Which model should run a weekly report?** Apply the accuracy requirements first. Compare the cost of acceptable outputs on the same records, including any retries and review work.

[Lab 1.2](#lab-12-calculate-repeated-context) · [Lab 1.8](#lab-18-compare-two-plausible-explanations)

## Core concepts

Tokens describe model inputs and outputs. A longer history, attached files and tool results can add input. Credits measure billed consumption under the applicable plan. Compare actual usage reports for the billed account. A count of prompts alone is a weak cost estimate.

Use the same evaluation set, expected facts and failure criteria for each approved model. Ask for evidence IDs that an analyst can check. Fluent explanations can still cite the wrong record. Check whether a budget sends notifications or actually stops the applicable consumption.

## Worked example

Two models each process ten samples. A uses 20 credits with eight acceptable briefs. B uses 24 credits with ten acceptable briefs. A costs 2.5 credits per accepted brief and B costs 2.4. If every brief needs evidence, B also avoids two rework decisions.

## Practice

Four reports remain. The approved spending limit has 28 credits left. Model P costs 5 per run but missed a mandatory citation on two test cases. Q costs 7 and passed all cases. The existing budget only alerts. Select a model, calculate headroom and decide what to do if one run needs a retry. All prices are fictional.

**Answer key**

Choose Q for the supplied benchmark. Four runs use 28 credits with zero headroom. Pause before any retry and ask the budget owner for a revised plan. An alert does not enforce this limit. Set a supported blocking control where available and track actual usage after each run.

### Lab 1.2 Calculate repeated context

**Your turn.** Each of five requests includes 2,000 input tokens of unchanged history, 400 new input tokens and 100 output tokens. A reviewed digest reduces the repeated history to 500 tokens. Ignore caching. Compare total input tokens and say what you cannot infer.

**Lab answer 1.2**

Original input totals 5 × 2,400 = 12,000 tokens. The digest version totals 5 × 900 = 4,500, saving 7,500 input tokens. Output remains 500 tokens. Exact credit savings require the applicable model rates and billing rules. Check that the digest preserved the evidence.

### Lab 1.8 Compare two plausible explanations

**Your turn.** A says “courier fault” with no reference. B says “late scan in record T8, cause unknown.” T8 shows a delayed scan only. Which model output is more defensible and how would you compare future runs?

**Lab answer 1.8**

B limits its conclusion to the observation and gives a checkable record. Score both models on the same unseen cases for reference accuracy, unsupported causes and appropriate uncertainty. A confident causal story can be wrong even when it is easier to read.

## References

- [GH-700: Control Copilot Consumption with AI Credits and Budgets](https://learningpathx.com/guide/GH-700/gh-700-control-copilot-consumption-with-ai-credits-and-budgets.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__compare-model-quality-and-budget-limits) *Guide*
- [GH-700: Choose Copilot Models for Business Tasks](https://learningpathx.com/guide/GH-700/gh-700-choose-copilot-models-for-business-tasks.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__compare-model-quality-and-budget-limits) *Guide*
