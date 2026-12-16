# Choose a Copilot session for the evidence

[GH-700](../../../README.md) / [Productivity with GitHub Copilot](../README.md) · Practice lesson · 17 min

**Should you resume yesterday’s chat or start fresh?** Resume only when the task, audience and authorized context still match. Start a clean session when old evidence would distort the decision or expose restricted material.

[Lab 2.2](#lab-22-organize-a-continuing-review) · [Lab 2.4](#lab-24-inspect-attached-context) · [Lab 2.5](#lab-25-read-the-command-menu)

## Core concepts

Select a client that can reach the required evidence under the approved identity. A browser conversation about a repository issue and a local CLI session can have different resources. Check the available model and agent separately. A model supplies reasoning. An agent profile can supply a particular role and tool set.

Where the client supports it, rename a continuing session with the project and cutoff, pin active work and archive finished threads. Check the actual context attached to the next turn. Mentioning a filename in prose does not ensure its contents were provided.

## Worked example

An internal risk review cites a restricted note. A public update needs only the approved release text. Starting a new session with that text reduces the chance of carrying over the restricted note. Check the draft for unsupported details before sharing.

## Practice

Yesterday’s session contains private supplier costs. Today you need a customer FAQ using issue 44 and the approved product sheet. One agent can read those records. Another can also update pricing. Model A passes all eight evidence checks on examples, while model B is faster but invents a claim. Define the session, role, model and context.

**Answer key**

Start a new customer-facing task with the reader and model A. Attach the approved issue and exact sheet version through the client’s supported context controls, then check the context list. Keep private supplier costs out. Retain the old session under policy, with a clear internal label. Pricing authority adds risk without improving this task.

### Lab 2.2 Organize a continuing review

**Your turn.** A supported client offers resume, rename, pin and archive. One thread contains approved May data, another contains superseded April assumptions. The audience remains unchanged. Which actions support the next May review?

**Lab answer 2.2**

Resume the May thread after checking its attached version. Rename it with the May cutoff and pin it while active. Archive April if retention rules permit. Archiving affects organization and does not invalidate earlier outputs.

### Lab 2.4 Inspect attached context

**Your turn.** A client offers @ mentions for participants and a separate picker for issues and files. The prompt says “see @sales” but the context list contains only the sales participant. What needs to change?

**Lab answer 2.4**

Select the authorized issue and file in the picker, inspect their identifiers and remove unnecessary participants. A participant mention alone provides no evidence that the issue or file was attached.

### Lab 2.5 Read the command menu

**Your turn.** A supplied editor menu lists /explain, /fix, /tests and /doc. A web chat lists /clear and /delete. A CLI lists /chronicle standup. Choose actions for understanding selected logic, proposing tests and preparing a daily recap. Which action reverses a sent message?

**Lab answer 2.5**

Use /explain on the selected logic, /tests for proposed tests and the listed CLI recap command for a draft standup. /fix and /doc address edits and documentation in the supplied editor. Check the active menu before use. Clearing or deleting a chat cannot recall a sent message.

## References

- [GH-700: Manage Copilot Sessions and Context Across Clients](https://learningpathx.com/guide/GH-700/gh-700-manage-copilot-sessions-and-context-across-clients.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__choose-a-copilot-session-for-the-evidence) *Guide*
- [Chat with GitHub Copilot](https://learningpathx.com/material/GH-700/chat-with-github-copilot.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=lesson_reference__choose-a-copilot-session-for-the-evidence) *Material*
