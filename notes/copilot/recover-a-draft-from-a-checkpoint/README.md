# Recover a draft from a checkpoint

[GH-700](../../../README.md) / [Productivity with GitHub Copilot](../README.md) · Practice lesson · 8 min

**What should you restore when a revision goes wrong?** Decide whether you need earlier conversation context, workspace contents or a correction to an external record. Verify each separately.

## Core concepts

A conversation summary can preserve context while the edited file remains wrong. A supported file checkpoint may restore affected files and remove later turns. Inspect what the client says will change before committing to a rewind. Preserve unrelated human edits and any evidence needed for review.

For an effect outside the workspace, consult the service that owns the record. A correction may need a separate authorization even when the local draft is easy to repair.

## Worked example

At turn 3, the draft is accurate. Turn 4 adds a wrong deadline and turn 5 posts it as an issue comment. Restoring the file at turn 3 can recover the draft. The issue still requires a checked correction.

## Practice

Checkpoint C has a correct brief. Later an agent edits the brief and a colleague edits the same file. A tracker update already succeeded. The client offers chat-only rewind or chat-and-files rewind. Choose a recovery sequence that preserves the colleague’s work.

**Answer key**

Record the tracker receipt and preserve the current diff with the colleague’s changes. Inspect the checkpoint scope. Recover only the intended text by comparing C with the current draft, or use file recovery after preserving and reconciling edits. Verify the final diff with the colleague. Request an authorized tracker correction. Chat-only recovery leaves the file unchanged.

## References

- [GH-700: Recover Copilot Work with Checkpoints and Session History](https://learningpathx.com/guide/GH-700/gh-700-recover-copilot-work-with-checkpoints-and-session-history.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__recover-a-draft-from-a-checkpoint) *Guide*
