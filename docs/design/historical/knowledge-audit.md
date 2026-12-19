# Knowledge audit

> Historical analysis. This document evaluated earlier proposals. Its decisions and instructions have been superseded. Links to earlier project documents refer to the revision reviewed at the time.

Discover phase, session 1. This audit records what the project already knows about how the user works with Orbi, how strong that knowledge is, and what remains open. It was written without interviewing the user, so it can be compared later with an independent interview. It recommends no solutions and changes no requirements.

## Sources and method

| Source | Status stated in the source | Read |
| --- | --- | --- |
| [AGENTS.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/AGENTS.md) | Working instructions | Full |
| [context.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md) | Reasoning and open decisions | Full |
| [requirements.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md) | First release scope | Full |
| [engineering.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/engineering.md) | Workflow agreed, most other sections under review | Full |
| [domain.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/domain.md), [api.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md), [architecture.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/architecture.md) | API "approved for the first release", architecture and Terraform approved | Full |
| Active firmware, [task-display `firmware/esp32-oled` at `eb96b96`](https://github.com/lfalcaolopes/task-display/tree/eb96b96/firmware/esp32-oled) | Current device behavior | `README.md`, `esp32-oled.ino`, `sync.cpp`, `tasks.*`, `button.cpp`, `screen.cpp`, `timesync.h`, start of `schedule.cpp` |

The local checkout at `~/dev/task-display` was at `eb96b96` with a clean working tree. Line references below point to that revision.

Evidence labels used in this audit:

- **Reported.** What the user said, as recorded second-hand in the project documents. No transcript exists, so wording and emphasis may have shifted.
- **Observed in code.** Behavior read from firmware source. Not verified on the physical device during this session.
- **Decision.** Recorded as agreed or approved.
- **Constraint.** Imposed by hardware, budget, scope or an external service.
- **Proposal.** Described as something to validate or still under review.
- **Hypothesis.** An untested belief that a proposal or decision depends on.

## Reported behavior

1. The user can go a whole workday without opening an app. The display stays in sight on the desk. The user cycles the queue, leaves the expected next task in focus and acts when an opportunity arises ([context.md:7](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L7)).
2. A refresh that changes the selection removes that reminder. Undated tasks kept only on the phone carry the same risk ([context.md:7](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L7)).
3. Tasks are created, routines adjusted and completions recorded on the phone, away from the desk. Most tasks repeat. Routines are configured occasionally, while checking and completing happen several times a day ([context.md:9](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L9)).
4. Quick morning tasks, such as medication and the water bottle, should appear early. Issuing an invoice can be equally important but needs the personal computer, which is often off while the work laptop is on ([context.md:13](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L13)).
5. Frequent priority ties already take mental effort to resolve ([context.md:13](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L13)).
6. The user has one morning water bottle reminder and sometimes forgets the afternoon refill. Bringing the task back a few hours after completion was "the most appealing option". The values 4 h, 3 completions and 20:00 are examples with no fixed preference ([context.md:14](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L14)).
7. In TickTick, tasks become available at the start of the day. The user rarely uses notifications and has never set individual task times. Setup complexity limited experimentation ([context.md:16](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L16)).
8. The user does not review statistics but wants records kept for possible future analysis, including with AI ([context.md:17](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L17)).
9. The user does not use lists, tags or categories ([context.md:34](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L34)).
10. Changes from another client are infrequent and a 15 to 30 minute delay is acceptable ([context.md:32](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L32)).
11. Fonts, task counts and counter placement were tested on the device. Showing two tasks is a deliberate choice ([context.md:23](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L23), [context.md:25](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L25)).

None of these items include frequencies, counts or dated examples. They describe habits and preferences, not measured usage.

## Observed in firmware code

| Behavior | Source |
| --- | --- |
| Reads only the TickTick Inbox project | [sync.cpp:13](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L13) |
| Excludes tasks without a parseable due date, so undated tasks never reach the display | [sync.cpp:101-106](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L101-L106), [sync.cpp:172-173](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L172-L173) |
| "Today" is the local calendar day from midnight, with a fixed UTC−3 offset | [sync.cpp:95-99](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L95-L99), [timesync.h:7-9](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/timesync.h#L7-L9) |
| Orders by priority, then due date, then API order | [sync.cpp:108-112](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L108-L112) |
| Keeps the first 16 tasks and silently drops the rest. The counter shows the kept count, so the display cannot signal that more tasks exist | [sync.cpp:174-179](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L174-L179), [tasks.h:7](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/tasks.h#L7), [screen.cpp:140-148](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/screen.cpp#L140-L148) |
| Rejects any response over 16 KB, which includes non-due Inbox tasks | [sync.cpp:18](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L18), [sync.cpp:215-220](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L215-L220) |
| Before completing any late recurring task, moves it to today so one completion clears every missed occurrence. This applies to every recurring task without distinction | [sync.cpp:231-280](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L231-L280) |
| Completion has no retry or idempotency. A confirmed task is removed and a background refresh follows | [sync.cpp:282-320](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L282-L320) |
| Focus follows the task ID. If it disappears, the position is kept, so the next task takes it | [esp32-oled.ino:28-49](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/esp32-oled.ino#L28-L49) |
| Circular navigation and completion by double press | [esp32-oled.ino:117-128](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/esp32-oled.ino#L117-L128) |
| Button timing: 50 ms debounce, 350 ms double-press window that delays every single press, 800 ms hold | [button.cpp:7-10](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/button.cpp#L7-L10), [button.cpp:66-69](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/button.cpp#L66-L69) |
| Layout: focus title in proportional Helvetica Bold 14, next title in fixed 8×13 (16 characters), counter at bottom right. Status labels share the bottom row on the left. Titles are cut at the screen edge without an ellipsis | [screen.cpp:14-22](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/screen.cpp#L14-L22), [screen.cpp:34-70](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/screen.cpp#L34-L70), [screen.cpp:75-96](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/screen.cpp#L75-L96), [screen.cpp:128-152](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/screen.cpp#L128-L152) |
| Refreshes every 30 min while the screen is on, fetches when it turns on, fetches nothing while it is off, and keeps the current list after a failed background refresh | [sync.cpp:24-25](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L24-L25), [sync.cpp:114-126](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L114-L126), [sync.cpp:355-362](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L355-L362) |
| Screen power schedule 22:00 to 06:00 by default | [schedule.cpp:10-11](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/schedule.cpp#L10-L11) |
| Device text is Portuguese (`buscando`, `sem rede`) except "No tasks" | [screen.cpp:79-86](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/screen.cpp#L79-L86), [screen.cpp:118](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/screen.cpp#L118) |
| The TickTick token lasts about 180 days without refresh and is provisioned over USB serial | [firmware README](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/README.md#replace-an-expired-token) |

These observations match the context document's summary at `eb96b96` ([context.md:25](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L25)). The commit subject says "single-press recurring completion", but the code and README use a double press. The subject refers to clearing the backlog with one action.

## Decisions and constraints

**Decisions.**

- Orbi replaces TickTick. Manual recreation, with no import or sync ([requirements.md:5](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L5)).
- The desk ESP32 is the primary way to remember and complete tasks. The PWA is mobile-first ([requirements.md:9](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L9)).
- Title-only quick entry and undated tasks that never become overdue ([requirements.md:11](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L11)).
- The day starts at a configurable time, 05:00 by default, independent of the display's power schedule ([requirements.md:13](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L13)).
- Four rule types, three overdue policies and undo of completion ([requirements.md:20-35](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L20-L35)).
- Preserve the two visible tasks, fonts, counter, circular navigation and button controls ([requirements.md:39](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L39)).
- Server owns ordering and eligibility, clients own focus. Device token limited to `queue:read` and `occurrences:complete` ([api.md:7](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L7), [api.md:15](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L15)).
- HTTPS polling, 30 min initially, brought forward by `nextChangeAt` ([architecture.md:25](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/architecture.md#L25), [api.md:139](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L139)).
- Stack, Lambda deployment, Terraform and modular monolith ([architecture.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/architecture.md), [engineering.md:3](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/engineering.md#L3)).

**Constraints.**

- 128 × 64 OLED, one button and a breadboard that allows more controls ([context.md:23](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L23)).
- Near-zero monthly cost without credits, São Paulo region and suspension of Neon between requests ([architecture.md:27](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/architecture.md#L27)).
- Single owner. No registration or collaboration ([context.md:31](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L31), [api.md:13](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L13)).
- The first release must work with current hardware ([requirements.md:58](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L58)).

## Proposals and hypotheses

| Item | Label | Source |
| --- | --- | --- |
| Manual order within four priority levels, saved on the routine and applied on the device | Proposal | [requirements.md:41-47](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L41-L47) |
| Manual order takes precedence over due dates even when overdue | Hypothesis | [requirements.md:47](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L47), [api.md:94](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L94) |
| Intraday repeats solve the afternoon refill | Hypothesis, values are examples | [context.md:14](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L14) |
| Hiding or reordering tasks by time helps without missed opportunities | Hypothesis | [context.md:16](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L16), [requirements.md:58](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L58) |
| A 30-minute delay causes no missed opportunities | Hypothesis, to measure | [context.md:32](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L32) |
| Lambda and Neon with polling stay near zero cost | Hypothesis, to measure | [engineering.md:51](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/engineering.md#L51), [architecture.md:34-35](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/architecture.md#L34-L35) |
| Workspace, CI, testing and operations | Proposal under review | [engineering.md:3](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/engineering.md#L3) |
| Second button, device postponement, notifications, offline and MCP | Later experiments | [requirements.md:58](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L58) |

## Tensions

1. **Period labels on a full two-row layout.** Accumulated occurrences must show their original period on the device ([requirements.md:35](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L35), [api.md:94](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L94)). Fonts and layout must also stay as they are ([requirements.md:39](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L39)). The next row holds 16 fixed-width characters and titles are already cut ([screen.cpp:14-22](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/screen.cpp#L14-L22)). *Resolve with:* real accumulating titles and periods rendered on the device and read at desk distance.
2. **Priority versus effort to resolve ties.** Priority orders the queue and the user decides what fits the moment, yet ties already take effort (reported 4 and 5). Manual ordering is a response to that tension, not evidence that it resolves it. *Resolve with:* how many tasks share a priority level on a typical day and how often the user skips past the same task.
3. **Manual order versus due date.** The device currently orders by due date after priority. The proposal places manual position before scheduled time, with overdue precedence unvalidated ([api.md:94](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L94)). *Resolve with:* cases where an overdue task was buried below a manually ordered one and whether the user noticed.
4. **Undated tasks crowding the queue.** Undated tasks will join the display queue for the first time. They have no due date, default to no priority and stay until done ([requirements.md:11](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L11)). The reported risk is forgetting them on the phone. The opposite risk, a longer queue to cycle, is not discussed. *Resolve with:* the number of undated tasks the user keeps today and how long they stay open.
5. **More than 16 items.** Requirements forbid hiding pending tasks ([context.md:25](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L25)). Today the device silently drops extras and the counter does not reveal them. How often this happens is unknown. *Resolve with:* the peak count of available tasks, especially after travel with accumulating routines.
6. **"Approved" API versus planned revisit.** The API is marked approved ([api.md:3](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L3)), but the agreed sequence puts mobile design before implementation and plans to revisit the API against those flows ([context.md:29](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L29), [engineering.md:102](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/engineering.md#L102)). *Resolve with:* the owner's confirmation of whether design findings may reopen API decisions.
7. **Starting point of intraday repeats.** The contract starts intraday rules at the cycle boundary ([api.md:72](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L72)), but its water bottle example uses `startsAt` 08:00 ([api.md:57](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L57)), while the device is off until 06:00 and the day starts at 05:00. When the first refill should appear is unstated. *Resolve with:* when the user actually first refills the bottle and expects to see it.
8. **Language of device text.** AGENTS.md requires English for user-facing text in this repository ([AGENTS.md:3](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/AGENTS.md#L3)). The current device speaks Portuguese and the user writes in Portuguese. Whether the PWA and future device text should follow the repository rule or the user's language is not recorded. *Resolve with:* an explicit owner decision.
9. **Device completion without undo.** A double press completes immediately and undo exists only from the PWA history ([api.md:111](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L111)). The single-press delay and accidental double presses are not discussed. *Resolve with:* how often the user completes the wrong task on the device today.

## Gaps

- **No usage data.** No counts of daily tasks, routines, completions per day, ties, queue length, reorder frequency or missed tasks. Every usage claim is qualitative.
- **No inventory of current routines.** It is unknown how the user's TickTick routines map to the four rule types and three policies, or which actually need accumulation or expiry.
- **No account of missed opportunities.** "Missed opportunities" is the main risk for timing and sync choices ([context.md:16](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L16), [context.md:32](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L32)), but no signal or method defines how one would be noticed or counted.
- **No success criteria for replacing TickTick.** What would make the user say the switch worked is not stated.
- **No mobile flows or layout.** The UI is deliberately open ([engineering.md:27](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/engineering.md#L27)). Capture, routine setup, postpone, skip, undo and history access have no flow-level description.
- **Device error states for Orbi.** Current labels cover TickTick failures. How the device presents 409 conflicts, revoked tokens or stale items in Orbi is not specified.
- **Device provisioning.** The token is shown once in the PWA ([api.md:15](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/api.md#L15)). The device currently takes credentials over USB serial. The intended setup path is not described.
- **Travel and time zones.** "Travel" in the docs concerns missed days. The device uses a fixed UTC−3 offset. The server uses the owner's IANA zone. Behavior when the user travels across zones is not discussed.
- **Postponement and skipping in practice.** Both exist in the API but have no reported usage scenario.
- **Where history will be analyzed.** The goal is future AI analysis ([context.md:17](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#L17)), but which questions it should answer, and so which event fields matter, is open.

## Consequential assumptions

| Assumption | If wrong | Evidence that would resolve it |
| --- | --- | --- |
| The display, not the phone, is where most remembering and completing happens | Mobile design effort and device constraints are misweighted | A few days of logging where each completion happened |
| Other-client changes are rare enough for 30-minute polling | Stale focus, conflicts and missed returns of intraday tasks | Count of phone actions per day and time until the display reflects them |
| A manual order, once set, stays useful | Ordering becomes a repeated chore | Reorder frequency during initial use, already planned ([requirements.md:47](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#L47)) |
| Four rule types and three policies cover real routines | Missing rule types or unused complexity | Mapping each current TickTick routine to a rule |
| Two rows and a counter stay legible with more task kinds, periods and undated items | Device misreads or hidden tasks | Device renders of worst-case titles and queue lengths |
| Showing undated tasks on the display reduces forgetting more than it adds noise | Queue fatigue and more skipping | Current count and age of undated tasks |
| Usage stays within near-zero cost | Platform choice revisited | Cost measurement already required before accepting deployment ([engineering.md:51](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/engineering.md#L51)) |
| Manual recreation is acceptable | Adoption stalls at migration | Number of tasks and routines to recreate |

## Points to compare with the interview

- Whether reported items 1 to 11 still hold, in the user's own words, and with concrete recent examples.
- Which of tensions 1 to 9 the user recognizes, and which they consider already settled.
- Whether the user describes needs that none of the current sources mention.

## Limitations

- User statements are second-hand summaries in the documents, with no transcript or dates.
- Firmware behavior comes from code reading at `eb96b96`. Nothing was tested on the device. `api.cpp`, `net.cpp`, `provision.cpp`, `store.cpp`, most of `schedule.cpp` and the legacy Arduino prototype were not reviewed in detail. Local credential files were not opened.
- Git history of this repository has two commits, so the evolution of decisions cannot be traced.
- No external benchmarking, interview or other session material was used.
