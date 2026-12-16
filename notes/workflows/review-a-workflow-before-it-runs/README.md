# Review a workflow before it runs

[GH-700](../../../README.md) / [Agentic workflows and automations](../README.md) · Practice lesson · 14 min

**Which files should a reviewer inspect before enabling a weekly digest?** Compare the Markdown definition with its generated GitHub Actions workflow. Verify both express the intended trigger, permissions and outputs.

[Lab 3.6](#lab-36-compare-a-compiled-schedule) · [Lab 3.8](#lab-38-write-the-workflow-body)

## Core concepts

GitHub Agentic Workflows use a Markdown source in `.github/workflows/`. Its YAML frontmatter holds configuration and the body supplies task instructions. Compilation produces a matching `.lock.yml` workflow. Review and version the pair together.

Translate “prepare Friday’s update” into a timezone, a data cutoff, permitted tools and a result someone can inspect. State what must happen when required evidence is missing. A successful compilation only establishes that generation completed.

## Worked example

The reviewed source requests a draft each Friday. The generated file still has the previous daily trigger. A reviewer should request regeneration from the approved source and compare the resulting changes before enabling the schedule.

## Practice

A proposal stores digest.md under notes/ and keeps an old digest.lock.yml under .github/workflows/. The task needs read access to issues, a Friday 16:00 UTC schedule and one draft without publication. Identify the correct pair and provide a review checklist.

**Answer key**

Place digest.md in .github/workflows/ and regenerate digest.lock.yml from that source in the same directory. Review both files for Friday 16:00 UTC, the correct issue scope, minimal effective access and draft-only output. Use an authorized trial to check the schedule and observed effects. A matching filename alone cannot establish freshness.

### Lab 3.6 Compare a compiled schedule

**Your turn.** The reviewed plan requires Friday 16:00 UTC, issue reads and one internal draft. The compiled artifact says daily 16:00 UTC and allows three public comments. Decide what to change and how to verify it.

**Lab answer 3.6**

Hold the change. Correct the source schedule and restrict the allowed result to the approved internal draft mechanism. Remove the public comment path, compile again and inspect the effective trigger and writer permissions. Test a Friday event and an out-of-window event with fictional input.

### Lab 3.8 Write the workflow body

**Your turn.** A Monday digest may use only approved issues from project North. Every claim needs an issue ID. The export may be incomplete. Write the instructions and define a failure output.

**Lab answer 3.8**

Use “Read the authorized North export for the requested week. Group confirmed items by theme and cite an issue ID for each claim. Produce one internal draft. If the export is incomplete, return the missing scope and stop before publishing totals.” Test with a truncated export.

## References

- [GH-700: Author and Compile GitHub Agentic Workflows](https://learningpathx.com/guide/GH-700/gh-700-author-and-compile-github-agentic-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__review-a-workflow-before-it-runs) *Guide*
- [Implement agentic workflows](https://learningpathx.com/material/GH-700/implement-agentic-workflows.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__review-a-workflow-before-it-runs) *Material*
