# Problem framing

Define session 10, 19 December 2026. The owner and a facilitator walked through a few contrasting situations from the Discover accounts. In each one, the owner said whether anything was difficult or worth changing. The owner worded each difficulty they recognized in the first person, then reviewed and approved the statements below. This is a research record. It contains no priorities, scope, design or solution decisions.

## Method and limits

- **Sources.** [Insight synthesis](insight-synthesis.md) (SYN), including the owner clarifications; [interview](../01-discover/user-interview.md) (INT); [task walkthrough](../01-discover/task-walkthrough.md) (WT); [affinity map](affinity-map.md) (AFF). [AGENTS.md](../../../AGENTS.md) and [context](../../context.md) were read for orientation only.
- **New input.** Anything the owner said for the first time in this session is labelled **S10**. It is the owner's own report, given in conversation. It was not observed.
- **One participant, no frequencies.** Nothing here measures how often something happens.
- **Causes are tentative.** Each statement describes a situation, an intended outcome, an obstacle and a consequence. Explanations the owner offered are kept separate from the statements.

## Candidate problem statements

All statements were approved by the owner in this wording.

### P1. Month-end hours

> "I need all my work hours logged by the end of the month. Usually, logging the next morning or a bit later is fine. But if it slips in the last days of the month, the hours are still open at the deadline and I have to contact the finance team to sort them out."

- **Prompted by.** The hours sequence in WT (Work hours, final clarification): hours left visible for a break, a more important task taking the break, the computer off by the time hours surface. This is illustrative, not a dated event. See also SYN I1 and the C14 discrepancy.
- **New input (S10).** Day-to-day delay is not a problem. The difficulty is the month-end deadline and the alignment with the finance team that follows when it is missed.
- **Tentative.** Why logging slips near month-end, and how often. The WT sequence offers possible causes (competing task, computer off), but none was confirmed for month-end.
- **Owner idea, set aside (S10).** The owner wondered whether a task setting could address this rather than the application, for example making hours a weekly task so they would get more attention when seen. This is recorded as a hypothesis and was not evaluated. It assumes that seeing a task less often would draw more attention to it.

### P2. Dark display

> "Sometimes my display goes dark. A reset sometimes fixes it. Other times the ESP32 socket seems to stop working, and I don't know where the fault is. Investigating takes energy, so I postpone it, sometimes for hours or days. Meanwhile, the less prominent tasks the display would have shown me slip from memory, and I'd rather they didn't."

- **Prompted by.** INT line 10 (Report): the fix involving a hard-to-reach socket can wait hours or days, and less prominent tasks slip. See the C05 and C27 discrepancies in SYN.
- **New input (S10).** The fault is intermittent and its location unknown. A reset sometimes works. Investigation is the step postponed most. This addresses SYN question 3 in part: both the uncertain fault and the effort of investigating contribute to the delay. The owner kept the fault and the slipping tasks together in one statement.
- **Tentative.** Where the fault is. Which tasks slip, and how often.

### P3. Keeping up with personal routines while traveling (new)

> "Seeing my tasks all the time works at my desk, where I spend most of my day. But I travel a fair amount. While traveling, home tasks like the bins, the bathroom or cooking don't apply, but I still want to keep up with stretching, refilling water and taking my medication. Away from my space and my routine, I often forget them. Some days I miss my medication or don't drink enough water."

- **Source.** S10, raised by the owner when asked about anything overlooked. It is consistent with INT line 10 ("Travel also removes the cue"), but the specific tasks and consequences are new.
- **Tentative explanation (owner, S10).** Having a place where the tasks are visible while traveling would make doing them more likely. This is a belief about the cause and is kept out of the statement.
- **Relation to earlier evidence.** INT line 11 says missed water refills "have lost their purpose" after travel. That refers to catching up on refills after returning. P3 is about keeping up during the trip. The two do not conflict.
- **Tentative.** How often these are missed while traveling, and whether forgetting, the lack of the usual moment, or something else is the main factor.

### P4. Weekly check taking up space (minor)

> "When I cycle through tasks at the desk, a weekly check that rarely needs anything is one more item to pass over. I think it's because I set it to repeat more often than needed."

- **Prompted by.** The weekly update: INT line 12, WT (Weekly update), AFF S08-1 and S08-3, SYN I2 and the clarification that C26 and C11 are the same task.
- **New input (S10).** The owner calls it mostly harmless, an inconvenience. The cost is one more task to cycle past. The owner plans to adjust the recurrence and chose to keep this as a minor candidate.
- **Still open.** What leads to dismissing it or leaving it pending (SYN question 1) was not discussed.

## What already works

- **Ordinary delay in logging hours.** Logging the next morning or later is acceptable when it isn't near month-end (S10).
- **Settling after a gap.** Before the firmware workaround, settling each past occurrence up to today was an inconvenience. Now one completion settles all past occurrences, and the owner considers this solved (S10; C19 and C20 in SYN I3). This addresses the "already solved" rival explanation in SYN I3.
- **Desk display while at home.** Keeping tasks in view works at the desk, where the owner spends most of the day (S10, stated as context for P3).

## Open questions

- **Missed invoice plus a new one.** This is the owner's illustration in the SYN clarifications. The owner said it does not happen in practice because the invoice is needed each month to get paid, but it could happen (S10). It is recorded as a hypothetical, not as a difficulty.
- What causes hours to slip near month-end, and how often (P1).
- Where the display fault is (P2).
- How often personal routines lapse while traveling, and what mainly drives it (P3).
- What leads to dismissing the weekly update or leaving it pending (P4, SYN question 1).
- Situations not covered this session: the morning routine and coffee anchor, the bins check, the night-time message and undated items kept only on the phone.

## Owner reflection after Session 10

The owner added this account during coordination after approving P1–P4. It does not change those statements or establish a ranking.

**Motivation.** The current setup already does most of what the owner needs. The owner wants to improve the parts that fall short, especially setting up recurring routines, and is open to trying different approaches. The immediate test is whether the experience works better for the owner personally. Possible future use by others is outside the current definition exercise.

**Reported experience.** The owner finds setup in TickTick unintuitive. This concerns configuring routines. The owner previously described ongoing upkeep once configured as satisfactory ([affinity map, C21](affinity-map.md#works-well)).

- **Water.** The owner has one refill task and thinks two or three refills at different times of day might fit better. The desired timing remains open.
- **Medication.** The owner describes a morning routine and another near bedtime. Only the morning one is represented in the task setup. This account describes a gap in task coverage. It does not establish whether the evening routine is missed at home.

**Limits.** The owner is unsure what the current app supports. The account does not establish a missing capability in TickTick or a gap across competing products. The reasons for configuring only one task in each example have not been established separately.

**Ideas for later exploration.** The owner mentioned a tailored app, a refined physical device and possible agent interaction with tasks and displayed content through MCP. These are possibilities with no commitment to a platform, hardware design or integration.

**Interpretation to check before prioritization.** Some parts of a routine may never enter the task setup. A review limited to tasks already on the list could miss this difficulty. Explore what led the owner to leave each part out, what happens as a result and what already works without a reminder.
