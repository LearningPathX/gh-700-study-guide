# Write a brief that another person can check

[GH-700](../../../README.md) / [Productivity with GitHub Copilot](../README.md) · Practice lesson · 8 min

**How do you turn “summarize feedback” into a reliable request?** Specify the audience, authorized data, time boundary, counting unit, output format and treatment of uncertainty. Include a small example with a known answer.

## Core concepts

Use durable instructions for recurring expectations such as evidence citations. Pass the reporting week and file version as explicit variables. Define whether sentiment is reported, inferred or excluded. A polite tone can coexist with an unresolved problem.

A length limit helps a busy reviewer only when the required evidence still fits. Test the prompt on a duplicate and a missing value. Give the model an explicit way to report an unknown rather than guessing.

## Worked example

Two comments read “Thanks, it is still broken” and “Fixed after refresh.” A prompt asking for positive words would count thanks as success. A resolution report should mark the first unresolved and treat the second as a reported fix, with its source.

## Practice

Export W6 contains A1 “still broken”, A2 “fixed” and A3 with no response. Draft a prompt for a neutral two-column report with one row per ID, no invented causes and a 25-word summary. Supply the expected classifications.

**Answer key**

Ask for “Use only W6. Return ID and reported state, one row per record. Mark missing evidence unknown. Add a neutral summary of at most 25 words. Omit causes and predictions.” Expected rows are A1 unresolved, A2 reported fixed and A3 unknown. A suitable summary is “One reported fix, one unresolved case and one unknown.”

## References

- [GH-700: Write Prompts and Instructions for Testable Business Outputs](https://learningpathx.com/guide/GH-700/gh-700-write-prompts-and-instructions-for-testable-business-outputs.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__write-a-brief-that-another-person-can-check) *Guide*
- [Write instructions and prompts that produce reliable outputs](https://learningpathx.com/material/GH-700/write-instructions-and-prompts-that-produce-reliable-outputs.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__write-a-brief-that-another-person-can-check) *Material*
