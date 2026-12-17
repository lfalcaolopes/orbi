# Tasks and recurrence

A Task keeps its identity and history when converted between a one-off and a routine. A routine has one active RecurrenceRule at a time. Each Occurrence represents one obligation. TaskEvent records actions and schedule changes. Keep the original scheduled time and the effective time of each event even when the API records it later.

## Recurrence rule storage

Store `type`, `overduePolicy`, `startsAt` and optional `endsAt` in relational columns. Store type-specific settings in a JSONB column named `config`. Use the rule type to select the Zod schema and validate the configuration before saving it.

For example, an intraday rule could use the following settings. These values are illustrative.

```json
{
  "intervalMinutes": 240,
  "maxOccurrences": 3,
  "cutoffTime": "20:00"
}
```

## When to create occurrences

Keep all outstanding obligations and at most one future occurrence per routine when its time is known. A future occurrence stays out of the available queue until its availability time. The Today view can derive later calendar slots from the rule.

- For completion-based intervals, calculate the next occurrence on completion. Apply daily limits and cutoffs for intraday intervals. Elapsed time alone cannot produce another copy of an open task.
- For calendar schedules and fixed times, advance through elapsed slots independently of completion. Before returning the queue or accepting an action, reconcile elapsed slots under the [overdue policy](requirements.md#overdue-policies). Repeated or concurrent requests must never duplicate a slot or its history.

## Returning after an absence

Suppose a daily routine starts on Monday and nobody checks it until Thursday after its scheduled time. With no completions, the first request produces these results.

| Policy | Result |
| --- | --- |
| Expire | Record Monday through Wednesday as missed at their respective period ends. Thursday is pending. |
| Keep one pending | Monday remains pending. Completing it on Thursday clears the backlog. Friday is next. |
| Accumulate | Monday through Thursday appear as four individually selectable occurrences. Completing Wednesday leaves Monday, Tuesday and Thursday pending. |

## Editing a routine

Before applying an edit, reconcile elapsed slots under the old rule. Preserve existing obligations, including overdue and postponed ones, with their original IDs and due dates. Recalculate future slots under the new rule, including any slot created in advance that has not yet opened.

For example, changing a monthly invoice routine to quarterly leaves all three outstanding monthly invoices independently actionable.

## Undoing a completion

Reopen only the selected occurrence and record the undo in its history. Keep later completions and calendar schedules intact. For completion-based intervals, recalculate the next occurrence only when undoing the latest completion.

Undoing Monday after completing Tuesday is expected to be rare. Monday reopens, Tuesday stays complete, and the next interval remains anchored to Tuesday.

## Converting tasks

Preserve the task ID, history and all outstanding occurrences in both directions. Keep each outstanding occurrence individually actionable, including overdue and postponed ones.

- **One-off to routine.** Keep the current obligation once. Apply the new rule only to subsequent occurrences.
- **Routine to one-off.** End the rule and stop generating occurrences. Discard any unopened future slot created in advance by that rule. For example, three outstanding invoices remain individually actionable and no fourth invoice is scheduled.
