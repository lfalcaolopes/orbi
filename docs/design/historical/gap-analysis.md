# Gap analysis

> Historical analysis. This document evaluated earlier proposals. Its decisions and instructions have been superseded. Links to earlier project documents refer to the revision reviewed at the time.

Discover 07, 19 December 2026. This is the last Discover activity before Define. It reviews the six research artifacts together, weighs their evidence, and judges what is still unknown and whether that matters for Define. It proposes no features, changes no requirements and schedules no further sessions.

The [task walkthrough](../01-discover/task-walkthrough.md) replaced the planned diary study entirely. No diary or follow-on research is planned. Questions that only longitudinal observation could answer are treated as unanswerable before first use. They are not treated as pending.

## Sources and how they were weighed

| Artifact | What it contributes | Who produced the underlying evidence | Main limits |
| --- | --- | --- | --- |
| [Knowledge audit](knowledge-audit.md) | Second-hand user statements from project documents, firmware code reading, decisions, tensions and gaps | Project documents written with the owner. Code written by the owner | No transcript, no dates and no frequencies. Code not run on the device ([limitations](knowledge-audit.md#limitations)) |
| [User interview](../01-discover/user-interview.md) | First-hand recollection, a few examples and two corrections | The participant | A synthesis, not a transcript. Interpretations not validated with the participant |
| [Task walkthrough](../01-discover/task-walkthrough.md) | One TickTick screenshot, one dated episode, recalled practice, three scenario predictions and two final corrections | The participant, with the interviewer counting screenshot entries | Translated English summary. One moment in time. Screenshot not stored in the repository |
| [Domain research](../01-discover/domain-research.md) | Academic findings on prospective memory, reminders, habituation, opportunity and resumption | Published studies | Group and laboratory evidence. Several papers read through abstracts only ([verification notes](../01-discover/domain-research.md#verification-notes)) |
| [Competitive research](../01-discover/competitive-research.md) | Documented behavior of six products | Vendor documentation, with a few community posts | Nothing was installed or tested ([method](../01-discover/competitive-research.md#method-and-scope)) |
| [Analogous research](../01-discover/analogous-research.md) | Mechanisms and failure modes in six systems outside task management | Ethnography, regulation, evaluations, vendor documents and press | Outcome evidence is thin. Mappings to Orbi are the author's inference ([limitations](../01-discover/analogous-research.md#limitations)) |

### Evidence classes

This analysis keeps six classes apart, because they fail in different ways.

1. **Participant recollection.** Statements about past behavior in the [interview](../01-discover/user-interview.md#reported-experience), the [walkthrough](../01-discover/task-walkthrough.md#participant-reports) and, second-hand, in [context.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md). They are prone to memory gaps, generalization and the wish to present a coherent routine.
2. **Scenario predictions.** The participant's [hypothetical responses](../01-discover/task-walkthrough.md#hypothetical-responses). These describe what the person expects to do, which often differs from what people do.
3. **Artifact and code evidence.** The screenshot as [read by the interviewer](../01-discover/task-walkthrough.md#screenshot-evidence), and the firmware at `eb96b96` as [read in the audit](knowledge-audit.md#observed-in-firmware-code). The firmware filter for due dates and the priority comparator in [sync.cpp](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L101-L112) were re-read for this analysis. The local checkout is still at `eb96b96`. Code shows what the device is built to do, not what it did on a given day.
4. **Academic findings.** The [domain research](../01-discover/domain-research.md). Strong on mechanisms in groups, weak on one person at a silent display.
5. **Vendor claims.** The [competitive research](../01-discover/competitive-research.md) and the vendor-hosted or vendor-written parts of the [analogous research](../01-discover/analogous-research.md#case-2-kitchen-display-and-ticket-flow). They describe what products are said to do. A missing feature in documentation is weak evidence that the feature is absent.
6. **Analogies.** The [analogous cases](../01-discover/analogous-research.md#cross-case-observations). Useful to suggest failure modes. They do not show that those failure modes occur at Orbi's scale.

### Same-person evidence

Every statement about the user's experience comes from one person. That person also owns the project and wrote the firmware. The table below records chains in which one statement reappears across artifacts. Each chain counts once.

| Claim | Appears in | Independent lines of evidence |
| --- | --- | --- |
| The desk display is the main way to remember and complete tasks | [context.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#what-makes-the-daily-workflow-effective), [requirements.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#daily-use), [audit](knowledge-audit.md#reported-behavior), [interview](../01-discover/user-interview.md#reported-experience), [analogous purpose](../01-discover/analogous-research.md#purpose-and-scope) | One participant account. The firmware shows investment in the device, not its share of use |
| TickTick needs one completion per missed day, so the firmware works around it | [context.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#scenarios-for-evaluating-proposals), [audit](knowledge-audit.md#observed-in-firmware-code), [interview correction](../01-discover/user-interview.md#participant-corrections-after-the-interview), [competitive Workflow 4](../01-discover/competitive-research.md#workflow-4-missed-recurring-items-after-travel) | One participant account plus the [workaround code](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L231-L280). The vendor documentation is silent, so it neither confirms nor contradicts |
| Setup complexity limited experimentation in TickTick | [context.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#scenarios-for-evaluating-proposals), [competitive tradeoffs](../01-discover/competitive-research.md#tradeoffs-observed) | One participant account |
| Undated tasks kept on the phone get forgotten | [context.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#what-makes-the-daily-workflow-effective), [competitive Workflow 1](../01-discover/competitive-research.md#workflow-1-capturing-something-when-unable-to-act), [interview message example](../01-discover/user-interview.md#reported-experience) | One participant account, and no specific undated episode was confirmed (see [live tensions](#live-tensions)) |
| About ten tasks on a typical day | [interview](../01-discover/user-interview.md#reported-experience), [walkthrough screenshot](../01-discover/task-walkthrough.md#screenshot-evidence) | One estimate plus one artifact. These are different methods from the same person, so they corroborate weakly |

The interview and walkthrough agree with context.md on most points. That shows the account is consistent. It is not independent confirmation.

## Corrections and discrepancies

### Resolved

| Discrepancy | Resolution | Basis |
| --- | --- | --- |
| The interview summary reversed the button controls | One press advances and two presses complete | [Participant correction](../01-discover/user-interview.md#participant-corrections-after-the-interview), matching the [code](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/esp32-oled.ino#L117-L128) |
| A firmware commit subject says "single-press recurring completion" | The subject refers to clearing a backlog with one action, not to the button | [Audit](knowledge-audit.md#observed-in-firmware-code) |
| Missed occurrences in TickTick versus on the device | The TickTick app still needs each missed daily occurrence cleared. Only the device works around it | [Participant clarification and code](../01-discover/user-interview.md#participant-corrections-after-the-interview). Neither client was tested |
| A walkthrough scenario assumed a different display order | The participant corrected the assumed order | [Hypothetical response 1](../01-discover/task-walkthrough.md#hypothetical-responses) |
| A walkthrough scenario assumed overdue dates are visible on the device | The device shows titles and a counter, with no dates. The participant recognizes age from repeated sightings | [Participant correction](../01-discover/task-walkthrough.md#screenshot-evidence), matching the [screen layout](knowledge-audit.md#observed-in-firmware-code) |
| The participant was unsure whether dates affect display order | The code breaks priority ties by due date, then by API order | [Comparator](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L108-L112) |
| "Take out the trash" is pending although the bins often need no emptying | Plausibly explained, not confirmed. Titles are shortened to fit the display, and the intended action may be "check the bins and empty them if needed". Checking would then fulfill the task | [Participant clarification](../01-discover/task-walkthrough.md#participant-clarification-after-the-walkthrough). The participant did not report how such checks are recorded |

The ordering item is resolved as a fact about the device. It also shows that the participant's model of display order is "by priority", with the date tie-break invisible to them. The trash item is resolved only as a plausible explanation. It does not show a separate kind of task or a different way of completing one, so this analysis draws neither conclusion from it.

### Live tensions

1. **The weekly update: dismissed or left pending.** The interview says a weekly writing reminder "is dismissed when nothing is expected that week" ([interview](../01-discover/user-interview.md#reported-experience)). In the walkthrough, nothing warranted an entry, yet the participant had left it pending and it showed as overdue ([walkthrough](../01-discover/task-walkthrough.md#participant-reports)). These probably describe the same item. Expecting no update and waiting to see whether one materializes could explain different choices. The screenshot alone cannot distinguish them. Whether the short-title explanation given for the trash also applies here is unknown ([clarification](../01-discover/task-walkthrough.md#participant-clarification-after-the-walkthrough)). This matters because the weekly update is now the only example of a pending item whose intended action may be "nothing this week", and it is unclear whether such items get cleared or left in the queue.
2. **Undated capture.** The [message](../01-discover/user-interview.md#reported-experience) was a one-off. Its due date was never established. Seeing it on the display is consistent with the [firmware filter](https://github.com/lfalcaolopes/task-display/blob/eb96b96/firmware/esp32-oled/sync.cpp#L101-L106) if it had a date. The [risk of forgetting undated items](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#what-makes-the-daily-workflow-effective) remains plausible but lacks a confirmed episode.
3. **Repeated exposure helps or wears off.** The participant reports that repeated sightings can increase willingness to act and are how they recognize age ([interview](../01-discover/user-interview.md#reported-experience), [walkthrough](../01-discover/task-walkthrough.md#screenshot-evidence)). Repeated identical warnings lose attention within a week ([Vance et al., domain theme 3](../01-discover/domain-research.md#3-repeated-exposure-and-habituation)). An Orb that stayed "blue all of the time" was ignored ([analogous case 4](../01-discover/analogous-research.md#case-4-energy-orb-for-electricity-peak-pricing)). No study covers a silent, always-on task display ([missing evidence](../01-discover/domain-research.md#missing-evidence)). Both sides rest on weak or indirect evidence.
4. **What priority means.** context.md says priority orders the queue and the user decides what fits ([scenarios](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#scenarios-for-evaluating-proposals)). The walkthrough says the main reason for assigning priorities was that it was the only way to control display order ([ordering](../01-discover/task-walkthrough.md#participant-reports)). The participant also weighs importance in the moment. The interview's "must-do items go early because only two tasks are visible" fits the walkthrough account. Controlling position is the main reported use. Importance may also influence that choice. That reframes [audit tension 2](knowledge-audit.md#tensions): ties may come from using four levels to encode a sequence.
5. **Where the cue is and where the action is.** The display is at the desk. Stretching happens with coffee, water and trash elsewhere, and hours need a computer that may be off by the time they surface ([walkthrough](../01-discover/task-walkthrough.md#participant-reports)). The literature finds cues work best where the action is possible ([Sellen et al., Rogers & Milkman](../01-discover/domain-research.md#4-opportunity-and-delayed-action)), and flags this transfer as untested ([applicability](../01-discover/domain-research.md#applicability-to-a-single-persons-passive-desk-display)). The Orb pilot recorded signals ignored when people could not act on them ([case 4](../01-discover/analogous-research.md#case-4-energy-orb-for-electricity-peak-pricing)). The participant reports no problem with seeing tasks they cannot do yet. That is consistent with deliberate waiting. It is not evidence that the cost is absent.
6. **Need for the accumulate policy.** The only accumulating example is the monthly invoice in the [requirements](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#overdue-policies), which is illustrative. The interview supplies cases for expire (water refills lose their purpose after travel) and for keeping one pending (weekly chores still need doing) ([interview](../01-discover/user-interview.md#reported-experience)). The [work-hours example](../01-discover/task-walkthrough.md#participant-reports) involves several days of outstanding records. Whether the participant needs separate reminders for each day or one reminder to catch up remains open. This is a gap in evidence for a decided rule, not a contradiction.

## What the evidence supports

Strength is judged for this one user. "Moderate" means consistent self-report with at least one concrete example. "Weak" means a single statement, a prediction or an indirect source. Nothing here reaches "strong", because there is no measurement of behavior.

1. **An overdue item alone cannot explain why it is pending. Moderate.** The [walkthrough](../01-discover/task-walkthrough.md#participant-reports) includes forgetting to log hours, competing tasks, a missed coffee routine and a week with nothing to record. These explanations can overlap. The screenshot cannot establish which is most common. [Marsh et al.](../01-discover/domain-research.md#4-opportunity-and-delayed-action) offer other explanations for unfulfilled intentions in a different group. The review relied on a secondary summary.
2. **The participant reports slippage when the cue disappears. Moderate.** When the screen goes dark or the user travels, less prominent tasks slip, and a familiar fix can wait hours or days ([interview](../01-discover/user-interview.md#reported-experience)). Forgetting also occurs during ordinary mornings with work hours. How often the screen goes dark, and why, is unknown.
3. **Opportunity depends on place, equipment, time and energy. Moderate.** The evidence is the invoice and computer access ([context.md](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/context.md#scenarios-for-evaluating-proposals)), hours and the computer, stretching anchored to coffee ([walkthrough](../01-discover/task-walkthrough.md#participant-reports)), and the choice of chores by available energy ([interview](../01-discover/user-interview.md#reported-experience)). A low-energy Saturday is a [prediction](../01-discover/task-walkthrough.md#hypothetical-responses) only. The finding that event-based cues tied to a routine build habit, unlike time-based reminders ([Stawarz et al.](../01-discover/domain-research.md#2-external-reminders-and-cognitive-offloading)), fits the coffee anchor. It does not show that the anchor drives the behavior.
4. **Pending items are not all obligations. Weak to moderate on existence, none on frequency.** The walkthrough suggests that some items are optional interests (home server) and that one may wait on an outcome (weekly update) ([participant reports](../01-discover/task-walkthrough.md#participant-reports)). The trash, first read as a check that often needs no action, is plausibly an obligation whose short title hides that checking is the task ([clarification](../01-discover/task-walkthrough.md#participant-clarification-after-the-walkthrough)). It is not counted here as a separate kind. That leaves one clear non-obligation and one uncertain case. Condition-driven activity such as meal planning stays off the list entirely ([interview](../01-discover/user-interview.md#reported-experience)). The analogies show that each kind clears differently, by completion, by someone else, or when the condition ends ([cross-case observation 5](../01-discover/analogous-research.md#cross-case-observations)). They give no evidence about Orbi.
5. **Focus is chosen deliberately and placed with priority. Moderate.** After a completion, the participant cycles to a plausible next task and leaves it there ([interview](../01-discover/user-interview.md#reported-experience)). Priority is the lever for position ([walkthrough](../01-discover/task-walkthrough.md#participant-reports)). Controllers placing their own strips is an analogy for self-placed signals. The analogy suggests self-placed signals are switched off less often than imposed ones ([cross-case observation 2](../01-discover/analogous-research.md#cross-case-observations)). That is the author's inference across six cases.
6. **Recovery after an absence differs by task. Weak to moderate.** Missed refills have no value, and weekly chores remain ([interview](../01-discover/user-interview.md#reported-experience)). After three missed mornings, the participant predicts a return to the usual morning sequence ([prediction 3](../01-discover/task-walkthrough.md#hypothetical-responses)). Products disagree on the same case ([worked comparison](../01-discover/competitive-research.md#worked-comparison)). Research on recovery after multi-day disruption is scarce ([missing evidence](../01-discover/domain-research.md#missing-evidence)).
7. **The typical overdue share is unknown. Weak.** Five of eight entries in the one screenshot were overdue, while the device shows no dates. A single app snapshot cannot establish the usual composition of the display queue.
8. **The typical queue fits the device. Weak.** Ten tasks a day by estimate and eight entries in the screenshot are both under the 16-item firmware limit ([audit](knowledge-audit.md#observed-in-firmware-code)). The peak after travel is unknown.

## Status of earlier open items

| Item | Status after the walkthrough |
| --- | --- |
| [Audit tension 1](knowledge-audit.md#tensions), period labels in two rows | Open. No new evidence. Needs device renders, which belong to design |
| Audit tension 2, ties | Reframed by [live tension 4](#live-tensions). Frequency still unknown |
| Audit tension 3, manual order versus due date | Open. The user does not see dates on the device and judges age by repeated sightings |
| Audit tension 4, undated tasks crowding the queue | Open, and no undated episode was confirmed ([live tension 2](#live-tensions)) |
| Audit tension 5, more than 16 items | Partly eased for a typical day. Peak unknown |
| Audit tension 6, approved API versus revisit | Open owner decision |
| Audit tension 7, start of intraday repeats | Slightly informed. Water comes first in the predicted morning sequence. Start time still unstated |
| Audit tension 8, language of device text | Open owner decision. Not a research question |
| Audit tension 9, device completion without undo | Open. No evidence about mistaken completions ([analogous question 8](../01-discover/analogous-research.md#open-questions)) |
| [Audit gap](knowledge-audit.md#gaps), usage data | Unchanged. All usage claims remain qualitative |
| Audit gap, routine inventory | Partial. Eight entries seen once, with no mapping to rule types or policies |
| Audit gap, missed opportunities | Partly defined. A missed opportunity is now distinguishable from deliberate delay in the examples, but not counted |
| Audit gap, success criteria for replacing TickTick | Unchanged |
| Audit gap, postponement and skipping in practice | Partly informed by the weekly update. The trash is plausibly a completed check, not a skip ([clarification](../01-discover/task-walkthrough.md#participant-clarification-after-the-walkthrough)). How either is recorded today is unknown |
| Audit gaps on device errors, provisioning, time zones and history analysis | Unchanged. Outage recovery time is reported to dominate disruption ([interview](interview-comparison.md)) |
| [Questions for the diary](../01-discover/user-interview.md#questions-for-the-diary) | Retired with the diary. The stretching episode partly answers the first question. Interruption recovery and late cues have no observed example |

## Blind spots

These are areas no artifact examined, or examined only by accident.

- **The phone as a cue.** Research focused on the desk. Whether the phone, widgets or anything else reminds the user away from the desk is unknown ([analogous question 9](../01-discover/analogous-research.md#open-questions)). Where completions are recorded today is also unknown.
- **Why and how often the screen goes dark.** The interview names the dark screen as a cause of slippage. Possible causes include the 22:00 to 06:00 schedule, holding the button, network failure and the TickTick token expiring after about 180 days ([audit](knowledge-audit.md#observed-in-firmware-code)). They were not separated. Token expiry is a predictable outage source in the current setup that no artifact discusses.
- **What clearing means for non-obligations.** Every artifact discusses completing, skipping or postponing. None asks what the user wants to happen to an interest they may never act on, or to an item whose outcome never arrives.
- **Titles shaped by the display.** The participant shortens titles to fit the screen ([clarification](../01-discover/task-walkthrough.md#participant-clarification-after-the-walkthrough)). A title may then stand for a longer intended action. Researchers reading titles, including in this analysis, can misread what a task asks. No artifact examined how often titles are abbreviated or whether the user ever misreads their own.
- **Weekday, weekend and season.** The evidence includes one Saturday prediction and a weekend project. All material was gathered within a few days in mid-December, which may not be typical.
- **Other people.** Trash, clothes and meals may involve a household. No artifact asks whether anyone else affects these tasks. The single-owner scope is a decision. Whether the problem is purely individual has not been checked.
- **Feelings about the backlog.** Avoidance of a larger organizing effort is reported for clothes ([walkthrough](../01-discover/task-walkthrough.md#participant-reports)). Whether a visible overdue backlog feels motivating, neutral or discouraging was not explored.
- **Confounded change at switch-over.** Moving to Orbi changes the app, the routines, the ordering and the device data at once. First-use observations will not isolate the effect of any single change ([analogous question 10](../01-discover/analogous-research.md#open-questions)).
- **Noticing.** No source can tell whether the user looked at the display. Orbi's planned history records acting, not noticing ([requirements](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#integration-and-history), [domain outcome measures](../01-discover/domain-research.md#applicability-to-a-single-persons-passive-desk-display)).

## Assumptions ranked

Impact is the effect on problem framing in Define if the assumption is wrong. Evidence quality uses the scale defined above. Items are ordered by impact, then by weakness of evidence.

| # | Assumption | Impact | Evidence | Blocks Define? |
| --- | --- | --- | --- | --- |
| 1 | The problem is mainly forgetting, so keeping tasks visible is the core job | High | Relative frequency unknown ([finding 1](#what-the-evidence-supports)). Moderate for it when the cue is lost ([finding 2](#what-the-evidence-supports)) | No. Keep both recall and competing opportunities in scope |
| 2 | Everything in the queue is an obligation to complete | High | Weak to moderate against: one optional interest and one uncertain case ([finding 4](#what-the-evidence-supports)). No counts | No. Treat the scope as an open question during Define |
| 3 | Seeing a task at the desk carries over to opportunities elsewhere | High | Weak, indirect ([live tension 5](#live-tensions)) | No. Define can state it as a hypothesis |
| 4 | Repeated exposure keeps working over weeks | High | Weak on both sides ([live tension 3](#live-tensions)) | No. Cannot be resolved before use |
| 5 | The desk display is where most remembering and completing happens | High | One consistent account. No behavioral data | No. It is a recorded decision, and the planned history records action sources |
| 6 | Priority expresses importance | Medium | Mixed ([live tension 4](#live-tensions)) | No. The ordering proposal is already marked for validation |
| 7 | The four rule types and three overdue policies fit real routines | Medium | Weak. Separate reminders for missed days remain unverified ([live tension 6](#live-tensions)) | No, but cheap to check together with assumption 2 |
| 8 | Undated tasks on the phone are forgotten, so they belong on the display | Medium | Weak. No confirmed example ([live tension 2](#live-tensions)) | No. It is a recorded decision |
| 9 | Dark-screen and outage periods are rare and short | Medium | None. Recovery time is reported to dominate disruption | No |
| 10 | A 15 to 30 minute sync delay causes no missed opportunities | Low | None new | No. Already set to be measured |
| 11 | Two rows and a counter stay legible with periods and more items | Low for framing | Code only | No. Design work |
| 12 | The typical queue stays within 16 items | Low | Weak, favorable ([finding 8](#what-the-evidence-supports)) | No |

## What blocks Define and what can wait

### Resolve before Define's problem statement is final

Start with the existing accounts of remembering, selecting and acting. Keep assumptions 1 and 2 open. If a distinction changes the problem statement, ask about that case directly. For instance, when three days of work hours are missing, what has to be done before the participant considers the task finished? An inventory is optional and cannot establish relative frequencies.

Use existing requirements and the API as the baseline. The [engineering workflow](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/engineering.md#next-review) already anticipates checking the API against mobile flows. Flag specific conflicts for owner review before changing approved decisions.

### Can be settled within Define or design

- Success criteria for replacing TickTick. Define should draft them with the owner. No further research would supply them.
- The language of device and PWA text ([audit tension 8](knowledge-audit.md#tensions)). An owner decision needed before interface copy.
- Period labels and worst-case titles on the device ([audit tension 1](knowledge-audit.md#tensions)). Resolved by renders during design.
- The start time of the first intraday occurrence ([audit tension 7](knowledge-audit.md#tensions)). A parameter choice.

### Measurable only after first use

The planned event history ([requirements](https://github.com/lfalcaolopes/orbi/blob/1be2e7e23d7cc3f8b2f6ec59a88ad5266b78db91/docs/requirements.md#integration-and-history)) records availability, completion, skip, postponement and source. It can identify where completions were recorded. It cannot by itself show what prompted recall, missed opportunities, peak queue size, ties or reorders. Undo is an imperfect proxy for errors. Define should name these as measures to watch. It should not wait for them.

### Not resolvable with the planned methods

Whether the display is noticed (assumption 4), and whether noticing at the desk transfers to opportunities elsewhere (assumption 3), cannot be observed through completion logs. Effects of individual changes will be confounded at switch-over. Define should keep these as stated risks. Pretending the history will answer them would be a mistake.

## Readiness judgment

**Ready for Define with two open hypotheses.**

The evidence describes one person's practice consistently across three accounts and two corrections, and the firmware confirms the device behavior those accounts rely on. That is enough to frame the problem qualitatively. Pending work sits in view while the user waits for a fitting opportunity, chooses by energy and access, and loses track when the cue disappears. The queue appears to hold at least some items that are not obligations, such as an optional interest. How many is unknown, and one apparent example turned out to have a simpler explanation. The external research adds mechanisms and failure modes. It does not supply direct evidence for a single user at a silent display, and nothing in the plan could supply it before use.

The evidence is not enough to make claims about frequency or size. No artifact can say how often ties, dark screens, missed opportunities or undated tasks occur, and no further Discover activity would change that efficiently. Holding Define for it would trade progress for little gain, since the first release's own history is the better instrument.

An optional inventory could clarify intent and recurrence for individual items. No additional study or blanket approval is needed to start Define.

## Limitations of this analysis

- The initial analysis used the written artifacts. The subsequent review also drew on interview and walkthrough responses. The original screenshot was not re-examined. The walkthrough is an English summary of a session held in another language.
- The interpretation of the overdue examples in [finding 1](#what-the-evidence-supports) is this analysis' reading of the participant's reasons. The participant has not confirmed it.
- Task titles are shortened for the display, so readings of what an item asks may be wrong, as the trash example showed.
- Firmware claims rest on code reading at `eb96b96`, re-checked here only for the undated filter and the comparator. Nothing was run on the device.
- Academic and vendor sources were not re-verified. Their stated reading limits carry over, such as abstracts only for some papers and documentation only for products.
- All artifacts date from the same week, so the evidence base reflects one period of the user's life.
