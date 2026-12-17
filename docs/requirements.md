# Orbi

Initial scope for personal use. See the [usage context](context.md) for the reasoning behind these choices and open decisions.

Orbi will replace TickTick. The user will recreate tasks manually. Import, migration, and synchronization between the two services are out of scope.

## Daily use

The desk-mounted ESP32 is the primary way to remember and complete tasks. The user cycles through the options, keeps the next action in focus, and completes it when an opportunity arises. The PWA must work in a browser and be installable on a phone. Design for mobile first when creating tasks, configuring routines, and recording completions away from the desk.

- Quick entry requires only a title. By default, a task is a one-off with no priority or due date. It enters the queue immediately and stays until completed, postponed, or deleted. An undated task never becomes overdue.
- The Today view separates available tasks from those scheduled for later. The display receives only available tasks, including overdue ones.
- The day starts at a configurable local time, defaulting to 05:00 in the user's time zone. With that default, 04:59 still belongs to the previous cycle. At 05:00, daily limits reset and new occurrences without a specific time become available. The display's power schedule is independent of this boundary.
- Both the PWA and the API prevent completion before an occurrence becomes available, including while it is postponed.

The PWA supports creating, editing, completing, and deleting one-off tasks. Users can view and manage routines even when no occurrence is available.

## Routines and occurrences

Users can convert a one-off task to a routine and back without losing history or outstanding occurrences. Editing a recurrence rule preserves outstanding obligations and applies the new schedule only to future occurrences. A routine defines the rule. Each scheduled instance is a distinct occurrence. Completing, skipping, or postponing an occurrence preserves the rule. Editing, pausing, resuming, or ending a routine preserves its history. The PWA must support undoing a completion.

| Rule | Example | Expected behavior |
| --- | --- | --- |
| Calendar | Every Monday, keeping one occurrence pending | After two missed weeks, completing on Friday makes the next occurrence available the following Monday. |
| Interval after completion | Every seven days | Completing on Friday makes the next occurrence available the following Friday. |
| Fixed times | 08:00 and 20:00 | Each occurrence has its own availability time. |
| Interval within a day | Four hours after completion, up to three times a day, with a 20:00 cutoff | Completing at 09:00 makes the next occurrence available at 13:00. Completing at 16:30 produces no further occurrence that cycle. |

Offer shortcuts for daily, weekly, and monthly schedules. Times and limits are optional. For intervals within a day, the clock starts at completion. Elapsed time alone never creates copies while the task remains open.

### Overdue policies

- **Expire** closes the occurrence at the end of its period and records that it was missed.
- **Keep one pending** keeps a single occurrence available across missed cycles. One completion clears the backlog. The routine determines the next date.
- **Accumulate** keeps each obligation separate. Show each occurrence separately on the ESP32 with its original period visible. Selecting and completing February's invoice leaves January and March open.

## Queue and physical controls

Preserve the two visible tasks, fonts, counter, circular navigation, and current button controls. A single press advances, a double press completes, and holding the button toggles the display. A refresh keeps the selected occurrence in focus if it remains available. After completion, the next task takes the current position. Navigation wraps to the beginning at the end of the list.

### Proposal to validate during initial use

Keep four priority levels (high, medium, low, and none). Let the user drag tasks within each level in the PWA. Save the order on the routine and apply it on the ESP32. An unavailable task leaves the queue and regains its relative position when it returns, preserving the current selection. New tasks go to the end of their priority group.

For example, the user can arrange medication, water bottle, and invoice once within the high-priority group. After the first two are completed, the invoice is in focus. When the bottle returns, it appears before the invoice in the queue while the invoice stays selected.

Validate whether manual order should take precedence over due dates even when a task is overdue. Observe how often the user needs to reorder the same routine before adding priority levels or automating the order.

## Integration and history

- Keep the firmware in the separate task-display repository. Both projects can evolve together.
- The authenticated API provides the ordered queue and accepts actions on individual occurrences. Retrying a completion request must never complete the next occurrence.
- Refresh the active queue over HTTPS every 15 to 30 minutes. Refresh on wake, reconnect and after local actions. The display must work with the PWA closed. Use known schedule changes to refresh earlier when appropriate.
- Record availability, completion, undo, postponement, skipping, expiration, and routine changes with timestamps and sources. Preserve the history for future analysis without requiring a statistics screen.

## Later experiments

Consider adaptive task visibility, quick postponement on the device, a second button, notifications, full offline support, and AI analysis through MCP. The first release must work with the current hardware and operate independently of TickTick.
