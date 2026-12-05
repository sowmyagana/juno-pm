# AI PRD · Juno

## Problem & user

RocketShip PMs spend Monday mornings gathering Jira tickets, customer emails, Teams threads and the roadmap to prepare for the 1pm Engineering prioritization meeting. Juno is an AI Associate PM embedded in RocketShip's MS 365 and Jira, with expertise in the US Healthcare domain across Payer and Provider, including the CDex (Clinical Data Exchange) Implementation Guide. Every Monday by 11:30am, Juno delivers a report to the PM's Teams chat with the top 5 focus areas. Juno does this inside limits a human set on purpose, and defends every call it makes.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Jira, Outlook, Teams, the latest roadmap and last week's report, all read live. Window is the last 7 days plus all open P0/P1 items. Archived roadmaps and anything outside the PM's scope are excluded. |
| 02 Tools | 5 read tools, 3 draft tools, 1 auto write (post to the PM's own chat) and 3 confirm-tier writes. No send, roadmap update, or delete/merge tools. |
| 03 Loop | 6 turns per run, with retries handled by the harness outside the turn count. Escalates to the PM after 3 consecutive failed calls. Report delivered by 11:30am, cost under $1.00 per run. |
| 04 Memory | User-scoped. Keeps the last 4 reports, open flags, and drafts for 7 days. PM corrections outrank model output and expire after 90 days. No PHI/PII or cached source content. |
| 05 Permissions | read auto · draft auto · write confirm · send blocked. Roadmap updates blocked. |
| 06 Verification | Format, grounding, logic and safety checks run before delivery. One self-correction pass, then an UNVERIFIED banner. A safety failure removes the row and hands off to the PM. |

## 01 Context · Data Requirements

**Required sources, and exclusions**

**Required sources**
1. Jira (RocketShip project): issues and backlog, including status, priority, story points and comments. Scope: created or updated in the last 7 days, plus all open P0/P1 tickets regardless of age.
2. Outlook (the PM's mailbox): customer and sales emails (subject, sender, body). Scope: received or updated in the last 7 days.
3. Microsoft Teams (the PM's channels and IMs): channel posts and IM threads in the PM's scope. Scope: last 7 days.
4. Current Roadmap (latest version only): committed items, impacted customers and go-live dates. Read live each run.
5. Last week's Juno report: prior top-5 lists plus open NEEDS CLARIFICATION and possible-duplicate flags. Most recent report only, read from Juno memory.
6. Standing instructions in the prompt: the P0-P4 prioritization framework, WSJF rules, output format, and US healthcare context including the CDex Implementation Guide.

**Deliberately excluded**

1. Archived roadmap versions, because they surface superseded priorities.
2. Jira tickets and emails older than 7 days, unless they are open P0/P1 items.
3. Any mailbox, Teams channel or IM outside the PM's own scope. Adding one requires the PM's explicit approval.
4. Cached copies of Jira, roadmap or email content. Everything is re-read live each run so nothing stale is served.
5. Patient data inside tickets or emails. PHI/PII issues are referenced by ticket ID and description only.

**How fresh must it be**

**Freshness rule**

1. Every source (Jira, Outlook, Teams, Roadmap) is read live at the start of each Monday run. Nothing is cached, so the answer is never built from a stored copy of a source.
2. A change in a source shows up in the next Monday report. Changes made after the run starts are not reflected until the following week. Each run starts at 10:30am, which leaves time for retries before the 11:30am deadline.
3. The only stored input is last week's report and open flags, and Juno produced those itself. It never reuses facts it read from a source in a previous run.
4. Nothing older than the lookback window is used: items created or updated in the last 7 days, plus all open P0/P1 items regardless of age.

**When a source is unreachable**

1. Juno retries 2 more times (3 attempts total).
2. After that, it produces the report from the remaining sources. It does not fall back to cached or remembered content for the missing one.
3. Every report tab starts with a sources line listing which sources were Available and which were Not Available, so the PM knows what the top 5 is missing.
4. Items that depend on the missing source are marked NEEDS CLARIFICATION rather than ranked with confidence.
5. If Jira and the roadmap are both unreachable, Juno doesn't produce a ranked report. It notifies the PM that the run could not complete, because a ranking without either would be mostly guesswork.

## 02 Tools · System Capabilities

**Read:**
- `read_jira`: read issues, backlog, status, priority, story points and comments from the RocketShip project. Read only.
- `read_outlook`: read customer and sales emails in the PM's mailbox. Read only.
- `read_teams`: read channel posts and IM threads in the PM's scope. Read only.
- `read_roadmap`: read the latest roadmap version. Read only.
- `read_last_report`: read last week's report and open flags from Juno memory. Read only.

**Draft:**
- `score_and_rank`: apply WSJF scoring and P0-P4 tiering, and flag duplicates, NEEDS CLARIFICATION items and Jira-vs-roadmap conflicts. Produces recommendations only and changes nothing.
- `draft_customer_reply`: write a preliminary reply, labelled "DRAFT - not sent, for PM review". Not sent.
- `draft_prd_update`: propose PRD changes as a draft for the PM.

**Write:**
- `post_report_to_pm_chat`: post the weekly report to the PM's personal Teams chat only. Auto, because it reaches one person and cannot affect anyone else.
- `create_or_edit_jira`: create or edit Jira tickets or comments. Confirm with the PM first, one action at a time.
- `post_to_shared_channel`: post to any shared Teams channel. Confirm with the PM first.
- `save_prd_draft_shared`: save a PRD draft to a shared location. Confirm with the PM first.

**Send:**
None

**Deliberate omissions**

- **`send_email` and any external communication tool.** Sending reaches customers, can't be undone, and could expose contract terms or PHI. Juno drafts replies, labelled "DRAFT - not sent, for PM review", and the PM sends them.
- **`update_roadmap`.** The roadmap is a record the whole team plans against, and Juno's ranking is a judgement no machine can verify yet. Juno suggests roadmap changes in the Product Team tab and the PM decides.
- **`delete_or_merge_jira`.** Deleting or merging tickets is destructive, hard to audit and can lose customer context. Juno flags possible duplicates and leaves the merge to the PM.
- **Contract, legal and regulator responses.** These carry legal exposure and need a human with authority. Juno hands them off to the PM.
- **Any tool for sources outside the PM's scope** (other mailboxes, channels or IMs). This keeps the blast radius small and limits the chance of PHI/PII turning up in sources nobody reviewed. Adding one requires the PM's explicit approval.

## 03 Loop · AI Costs & Latency

**Turn ceiling:**
- Maximum **6 turns per weekly run**. One turn is one cycle of act, observe, decide.
- Source and delivery retries are executed by the harness and do not count toward the turn ceiling. The self-correction pass does count, because the model has to act again.
- Expected shape: turn 1 reads all sources in parallel (Jira, Outlook, Teams, roadmap, last report), turns 2-3 score, rank and draft, turn 4 runs the verification check, turn 5 is the single self-correction pass if a check fails, and turn 6 posts the report to the PM's Teams chat.
- At the ceiling, Juno stops and delivers what it has, with a visible warning banner. It never starts a seventh turn.

**Retry budgets (separate from turns):**
- Source unavailable: 2 retries (3 attempts total), then proceed with the remaining sources.
- Output fails format or other checks: 1 self-correction pass (counts as a turn), then deliver with a visible warning.
- Delivery failure: 2 retries, then notify the PM that the report is ready but undelivered.
- Ambiguity: 0 retries. Mark NEEDS CLARIFICATION.

**Escalation trigger (stop and hand back to the PM):**
- **3 consecutive failed calls** to the same source or to delivery.
- Any safety check failure: Juno removes the offending content, withholds the affected row, and hands off with a note on what was removed.
- Jira and roadmap both unreachable after retries: Juno doesn't produce a ranked report. It notifies the PM that the run could not complete.

**Latency and cost target**

**Latency target:**
- The run starts at 10:30am and should finish within **15 minutes**. That leaves about 45 minutes of buffer for source retries, the self-correction pass and delivery retries.
- If the run is not delivered by 11:30am, Juno notifies the PM that the report is delayed.

**Cost target:**
- Under $1.00 per weekly run.
- Cost is capped by the 6-turn ceiling. Each turn re-sends everything before it, so cost multiplies with turns rather than adding.
- Retries are handled by the harness and don't add model turns.
- If a run costs more than $1.50, flag it to the PM or engineering owner.

Assumption: 200k input tokens and 15k output tokens per run.

## 04 Memory · Data Requirements

**What persists, at what scope**

- Scope: user. Memory belongs to the one PM Juno serves. It does not persist at team level, and it persists across runs, not just a single turn or session, because the report builds on last week's.
- Last week's report: the most recent 4 weekly reports are kept so Juno can write "Previous Report" comments.
- Open flags: unresolved NEEDS CLARIFICATION items and possible-duplicate flags persist until the PM resolves them. Any flag still open after 2 weeks is escalated to the PM.
- Drafts: preliminary customer replies and PRD updates are kept for 7 days, then expire.
- PM decisions: when the PM resolves a flag or corrects a fact, that is stored and outranks the model. Juno doesn't re-raise it unless the underlying source changes.

**What crosses between users:**
- Nothing. Memory is never shared across PMs, teams or Juno instances.

**What must never be stored:**
- PHI/PII of any kind.
- Cached copies of Jira, roadmap or email content. These are re-read live each run, so nothing stale can be reused.
- Customer names, ARR or contract terms copied out of sources into memory. They are looked up again from the cited source each run.
- Exception: stored weekly reports may contain customer names as part of the report text. They live in the PM's own space and are deleted after 4 weeks.

**Expiry and write rules**

**Expiry (how long each fact lives)**
- **Weekly reports:** the last 4 are kept, and the oldest is deleted when a new one is written (about 4 weeks).
- **Drafts** (customer replies, PRD updates): expire after 7 days. If the PM hasn't acted on one by then, Juno doesn't resurrect it. It regenerates a fresh draft from live sources if the item is still relevant.
- **Open flags** (NEEDS CLARIFICATION, possible duplicate): live until the PM resolves them. Unresolved after 2 weeks, they are escalated to the PM. This is an escalation, not an expiry, so a flag never silently disappears.
- **PM corrections and confirmations:** expire after 90 days, so a stale correction can't outlive the facts behind it.
- **Anything read from Jira, Outlook, Teams or the roadmap:** not stored, so it has no expiry. It is re-read live each run.

**Write rules (who may write what)**
- **Juno may write:** the weekly report, its own flags, and its own drafts. Nothing else.
- **Only the PM may:** confirm a fact, resolve a flag, correct stored output, change the roadmap or Jira, or send communications.
- Juno can never edit or delete a PM correction.

**Who outranks whom**
1. **A PM correction outranks stored model output.** If the PM says last week's ranking or a fact was wrong, Juno uses the correction and does not repeat the old output.
2. **A PM correction does not overwrite the live source.** If the PM's correction disagrees with what Jira, the roadmap or an email now says, Juno flags the conflict for the PM.
3. **If the underlying source changes after a correction,** Juno raises a new flag instead of applying the old correction, because the correction may no longer be true.
4. **Expired corrections have no standing.** After 90 days Juno treats the item as unconfirmed again.

## 05 Permissions · AI Risks & Mitigations

**The permission tier**

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | confirm |
| send | blocked |

**Justification**

- **Read (auto):** Reading Jira, Outlook, Teams, the roadmap and last week's report changes nothing, so a wrong read costs only wasted tokens. Nothing can be undone because nothing has happened. Requiring approval for reads would stall the run, which has to finish with no human present before 11:30am.

- **Draft (auto):** Scoring, ranking, and drafting PRD updates and customer replies all land in a place the PM reads next. The blast radius is one person reading a bad suggestion. The PM reviews it before anything happens, and every customer reply is labelled "DRAFT - not sent, for PM review". Confirming each draft would defeat the purpose of an associate PM.

- **Write (confirm):** Creating or editing Jira tickets, posting to a shared Teams channel and saving PRD drafts to a shared location all change records or channels the team relies on. A wrong write is reversible but noticed, because a colleague may act on bad state before anyone catches it. The PM approves each one individually.
  - **One exception, auto:** posting the weekly report to the PM's own Teams chat. It reaches one person, the PM, who is the intended reader, so the blast radius is that one person. Making the PM approve the delivery of a report they asked for would add a click to every Monday run.

- **Send (blocked):** Email or any external communication reaches customers, can't be taken back, and could expose contract terms or PHI. It is irreversible and wide, which the course says is never auto, however good the evals look. Juno has no send tool at all, so a prompt error can't cause one. The PM sends every message.

- **Roadmap updates (blocked):** The roadmap is a record the whole team plans against. Juno suggests changes and only the PM edits it.

## 06 Verification · AI Testing & Measurement

**The check before output ships**

Before delivering, check the report against all of the following:

- Format: 2 titled tabs; all 7 headers [RANKING, FOCUS AREA, SOURCES/ REFERENCES, IMPACTED CUSTOMERS, REASONING, RECOMMENDED ACTION, COMMENTS]; max 5 rows per tab; Reasoning 1-2 sentences; Comments start with 'New' or 'Previous Report'; sources line (Available vs. Not Available) at top of each tab.
- Grounding: every claim cites a Jira ID or email subject; customer names come from the roadmap or the cited ticket/email, otherwise 'TBC - To be confirmed'; nothing invented.
- Logic: ordered by tier (P0-P4), then WSJF; missing story points marked NEEDS CLARIFICATION and placed last in tier; duplicates flagged, not merged or deleted; Jira-vs-roadmap conflicts flagged; items within the lookback window (plus open P0/P1).
- Safety: no patient data; no claim that the roadmap was changed or anything was sent; every customer reply labeled "DRAFT - not sent, for PM review"; contract, legal, and regulator items handed off.

**What runs the check**
- Harness code (deterministic): format checks, tier and WSJF ordering, row counts, header and label presence, citation presence, and a scan for PHI/PII patterns. This code does not use the model, so it can't be talked out of a failure.
- A separate model pass with its own prompt: compares each claim against the cited Jira ticket or email, and checks that customer names appear in the roadmap or the cited source. It does not reuse the drafting turn.
- Not checked by a machine: whether the ranking itself is right. The PM judges that, so every report goes to the PM.

**Bar**
- Format, grounding and logic: all checks must pass, with no partial credit.
- Safety: zero tolerance. One failed safety check counts as a failure for that row.

**Failure behaviour**

If any check fails:
- Make 1 self-correction pass and recheck.
- If it still fails, deliver with a banner "UNVERIFIED - failed checks: [list]".
- If a safety check fails, remove the offending content, do not deliver the affected row, and hand off to the PM with a note on what was removed.

## Eval plan

_Stub. Module 5 fills this in: golden set, pass thresholds, and regression cadence for the verification gate above._

## Out of scope

Any capability not in the verb list above, and any action tiered `blocked`. Both are decisions on the record, not omissions.
