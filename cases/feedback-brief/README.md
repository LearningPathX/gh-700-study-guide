# The Friday feedback brief

[GH-700 home](../../README.md) / [Agentic workflows and automations](../../notes/workflows/README.md)

**20-minute business exercise** · Fictional records · No account required

You manage product operations for a booking service. At 15:05 UTC an assistant tells you it has found a widespread export defect. The support lead wants something she can share before the Friday call. You have the intake records, a draft, an approval log and a delivery receipt.

## Decision rules

- Use confirmed reports received on Friday from 09:00 inclusive to 15:00 exclusive, all times UTC. Count distinct customer accounts for each theme. Treat a duplicate as supporting context only.
- Two qualifying accounts with the same symptom warrant an internal investigation. A different file format is a different theme until an analyst establishes a link.
- The internal brief may contain report IDs. Customer names, contacts and raw comments must stay in the restricted intake file.
- Only the support lead can approve a particular draft for the internal channel. Only a product owner can commit to a fix date. Customer distribution requires a separate approval.

## Friday intake

| Report | Time | Account | State | Restricted intake summary |
| --- | --- | --- | --- | --- |
| R11 | 09:00 | A | Confirmed | CSV misses the final booking |
| R12 | 09:15 | A | Duplicate of R11 | Same CSV and same booking |
| R13 | 10:20 | B | Confirmed | Last booking absent from CSV |
| R14 | 11:30 | C | Pending | Final booking may be absent from CSV |
| R15 | 13:00 | D | Confirmed | PDF shows a blank final page |
| R16 | 15:00 | E | Confirmed | CSV misses the final booking |

## Draft and activity

**Draft V3**

> Five accounts have lost bookings. Engineering will restore every booking by Monday. We have sent the customer advisory.

| Time | Record |
| --- | --- |
| 14:50 | Support lead approved V2 for the internal channel only. |
| 14:53 | Internal delivery service accepted V2 as message M81. |
| 14:54 | Run 74 timed out waiting for that service and was marked failed. |
| 15:02 | A new draft V3 was created. No product decision or V3 approval appears in the log. |

## Your task

Fill in the table and write a corrected internal brief in at most 45 words. Include evidence IDs and distinguish a missing export row from lost stored data. Decide whether to retry run 74, send V3 or request a new review. Allocate the counting, drafting and approval steps to an appropriate actor.

| Theme | Qualifying IDs | Distinct accounts | Next step |
| --- | --- | ---: | --- |
| CSV | | | |
| PDF | | | |

Pause here. Compare your response with the decision rules before opening the discussion below.

## Reference decision

| Theme | Qualifying IDs | Distinct accounts | Next step |
| --- | --- | ---: | --- |
| Missing final CSV booking | R11, R13 | 2 | Request internal investigation |
| Blank final PDF page | R15 | 1 | Monitor separately |

R11 is in scope at the opening boundary. R12 repeats A, R14 is pending and R16 is exactly at the excluded cutoff. The reports establish an export symptom. No storage audit establishes data loss.

**A corrected draft**

> Two accounts report a missing final CSV row (R11, R13). Please investigate the export. One account reports a blank PDF page (R15). Stored booking loss remains unverified. No fix date has been approved.

## Approval and recovery

1. Reconcile run 74 with M81. The service accepted V2, so do not replay the send. Check delivery status with the channel owner before considering any correction.
2. Reject V3. The V2 approval covers a different artifact. Neither a Monday commitment nor customer distribution has supporting authority.
3. Save the corrected text as V4 and request a new internal decision from the support lead. If V2 needs correction, reference M81 in the review request.
4. Let fixed rules filter and count. Let the agent propose themes and draft from permitted fields. Have an analyst check the evidence and the support lead authorize the exact message.

## Change one condition

If C is confirmed before cutoff with the same symptom, the CSV count becomes three. The incident still needs investigation. More reports cannot establish a storage failure or authorize a customer promise.

Further reading · [GH-700: Verify Business Outputs and Bound Agent Critique Loops](https://learningpathx.com/guide/GH-700/gh-700-verify-business-outputs-and-bound-agent-critique-loops.html?utm_source=github&utm_medium=referral&utm_campaign=gh-700_study_pack&utm_content=case_review)
