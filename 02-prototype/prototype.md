# Prototype · Juno

## Prototype link
https://monday-signal-brief.lovable.app 

## What it demonstrates
The Monday brief is a boring-killer workflow (augmentation + insight): by 11:30am on Monday, a PM can
open one Teams-style page and walk into the 1pm Engineering meeting with a ranked top 5 for
Engineering and a separate top 5 for Product, without re-reading Jira and Outlook by hand.

Testable assumption: a PM will trust and act on the ranking if every row shows its tier (P0-P4),
WSJF, and a Jira ID or email subject. A stranger should be able to say what to work on first
and why within a minute or two. The brief also keeps the rule that Juno drafts and flags but never
sends, edits the roadmap, or decides contract matters. It shows this with "DRAFT - not sent" labels,
a flagged Jira-vs-roadmap conflict, a flagged possible duplicate, and a contract email handed to the PM.

## Debrief
- **What worked:**
  - Tab 1 (Engineering) and Tab 2 (Product) toggle cleanly, and the P0 PHI/PII item lands first in both, so the priority logic reads at a glance.
  - Every row cites a source (JIRA-xxx or an email subject), and Comments start with New or Previous Report as the skill file requires.
  - The guardrails are visible: a draft reply labeled "DRAFT - not sent, for PM review", a contract email handed off with no draft, a Customer 6 status conflict flagged rather than resolved, and an unsized ticket marked NEEDS CLARIFICATION.
  - The scoring worksheet makes each ranking checkable.

- **What broke / felt like a toy:**
  - The ranking order in Tab 2 breaks the tier rule. The unsized P2 item (JIRA-108) sits at rank 5, below a P4 email, but the skill file says unsized items go last within their own tier.
  - JIRA-105 and JIRA-115 are combined in one row. The duplicate flag is correct, but the Engineering table shows only 4 distinct problems plus the combined row.
  - Some detail looks invented rather than sourced: "TLS cert rotation", "mg/dL vs mmol/L", "60% done" and "no sandbox credentials". It is labeled sample data, but it risks reading as Juno guessing root causes.
  - The scoring worksheet appears under each tab instead of as brief pre-work before the tables, and it is identical in both tabs.
  - It is static, with no real Jira or Outlook connection, so it proves the output format and not the data pipeline.

- **What I'd change next pass:**
  - Enforce tier-then-WSJF ordering in both tabs, or state explicitly in Tab 2 when action-type items override it.
  - Remove or label the invented specifics, or mark them "TBC" until they come from a real ticket.
  - Move the scoring worksheet into a single collapsible "pre-work" block.
  - Test with real Jira exports to see how many items end up NEEDS CLARIFICATION.

