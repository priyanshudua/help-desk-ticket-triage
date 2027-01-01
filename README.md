# IT service desk | Ticket triage and incident resolution

[Open queue](https://github.com/priyanshudua/help-desk-ticket-triage/issues) · [Resolved incident](https://github.com/priyanshudua/help-desk-ticket-triage/issues/1) · [Jira import file](jira-tickets.csv)

Four fictional incidents are tracked in GitHub Issues. The exercise covers intake, priority, escalation, user communication and closure. Jira Cloud import materials are included for a separate practice space. No customer data or live outage is involved.

## Queue at a glance

| Ticket | Impact and urgency | Decision |
| --- | --- | --- |
| [P1 · Portal outage](https://github.com/priyanshudua/help-desk-ticket-triage/issues/1) | Two departments blocked | Escalated, verified and closed |
| [P2 · Locked account](https://github.com/priyanshudua/help-desk-ticket-triage/issues/2) | One user blocked | Verify identity before recovery |
| [P3 · Slow network drive](https://github.com/priyanshudua/help-desk-ticket-triage/issues/3) | A team can still work | Compare two workstations |
| [P4 · Printer offline](https://github.com/priyanshudua/help-desk-ticket-triage/issues/4) | One user has an alternative | Check the queue and test locally |

## Follow the P1 incident

1. Read the [initial report and two updates](https://github.com/priyanshudua/help-desk-ticket-triage/issues/1). Two independent failures justify escalation beyond one workstation.
2. Compare the technical handoff with the staff update. Staff need the impact, action and next update time. The application team needs reproduction details.
3. Check the closure evidence. A successful sign-in alone would miss failures later in the transaction. Both departments need to complete a task.

## Practice the workflow

Use the [intake form](https://github.com/priyanshudua/help-desk-ticket-triage/issues/new/choose) with fictional data. Record evidence and the next owner in a comment, then use the [handoff and closure checklist](runbook.md). Keep training cases separate from real support requests.

## Jira Cloud

The [CSV](jira-tickets.csv) contains the four initial requests. Use a dedicated practice space with [CSV import enabled](https://support.atlassian.com/jira-software-cloud/docs/create-issues-using-the-csv-importer/). Map Summary, Description and Priority, match the four priority values to your configuration and preview all rows before importing once. The file does not recreate comments or statuses.

To repeat the P1 exercise, assign the incident, move it into progress, add the escalation as an internal note if available, and record a user-facing update. After the two simulated checks pass, add a resolution and close the ticket. Review the activity history for the handoff.

[IT portfolio](https://github.com/priyanshudua)
