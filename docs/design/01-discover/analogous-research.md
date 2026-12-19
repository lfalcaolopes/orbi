# Analogous research

Discover activity 06. Research date: 2026-12-19.

## Purpose and scope

The participant reports noticing tasks on a desk display and choosing one to keep visible until an opportunity arises. After travel, some missed responsibilities still matter and others no longer apply. See the [current workflow](../../context.md). Comparisons with Orbi below refer to this existing setup.

This report looks outside personal task managers and routine apps. It examines six documented systems in which people:

- notice pending work without actively checking;
- keep a chosen action visible across interruptions;
- recognize a condition instead of a date;
- recover after absence or a handover.

Each case covers the context, the cue, the human action, how the signal clears or persists, any evidence of outcomes, failure modes, and where the analogy to one person at a desk breaks down. The report ends with open questions. It makes no feature recommendations and proposes no design concepts.

### Evidence labels

Claims are tagged as follows:

- **[Measured]**: a quantitative result from a study, evaluation, or dataset, with its method and size where available.
- **[Documented]**: mechanics described in a primary source, such as a procedure, product documentation, or field observation, without outcome measurement.
- **[Reported]**: an outcome claimed in a press, vendor, or practitioner account that I could not trace to a published evaluation.
- **[Inference]**: my own reading or extrapolation. Treat these as hypotheses.

## Case selection

| # | Case | Setting | Tech level | Main theme | Strongest evidence |
| --- | --- | --- | --- | --- | --- |
| 1 | Two-bin kanban | Hospital supply rooms (from manufacturing) | Low: bins and cards | Condition instead of date | Single-site satisfaction survey |
| 2 | Kitchen display and ticket flow | Restaurant kitchens | Medium: screens, formerly paper rails | Notice pending work, signal ageing, clearing | Vendor documentation only |
| 3 | Paper flight strips and position relief | Air traffic control | Low: paper strips, written checklists | Chosen action across interruptions, recovery after handover | Ethnographic study, regulation |
| 4 | Energy Orb | Homes and small businesses | Medium: glowing ambient object | Notice without checking, external condition | Small pilot evaluation and a larger pricing pilot |
| 5 | Reminder packaging | Patients taking long-term medication | Low: calendar blister packs, pill organizers | State visible in the object | Cochrane systematic review of randomized trials |
| 6 | Clinical alarm fatigue | Hospital monitoring | High: networked monitors | Failure mode of persistent and repeated signals | Observational study and safety alert |

I chose these cases for diverse settings, a mix of low-tech and high-tech signals, and the availability of primary sources. Case 6 is deliberately a failure case.

## Case 1: Two-bin kanban in hospital supply rooms

**Context.** Kanban comes from the Toyota Production System's Just-in-Time pillar. Toyota describes it as making "only what is needed, when it is needed, and in the amount needed". The preceding process restocks what the next process has picked up ([Toyota, Toyota Production System](https://global.toyota/en/company/vision-and-philosophy/production-system/)). **[Documented]** Hospitals adopted a two-bin, or "no-count", form for medical supplies in the late 1980s ([Aguilar-Escobar, Bourque and Godino-Gallego 2015, §1](https://www.elsevier.es/es-revista-investigaciones-europeas-direccion-economia-empresa-345-articulo-hospital-kanban-system-implementation-evaluating-S1135252315000039); [DOI](https://doi.org/10.1016/j.iedee.2014.12.001)). **[Documented]**

**Cue.** Each item's stock is split into two compartments. When one compartment empties, the nurse starts using the backup and flags the empty bin with a kanban card. The card triggers replenishment of a predetermined quantity. Staff no longer need to estimate stock "by eye" ([Aguilar-Escobar et al. 2015, §1](https://www.elsevier.es/es-revista-investigaciones-europeas-direccion-economia-empresa-345-articulo-hospital-kanban-system-implementation-evaluating-S1135252315000039)). **[Documented]** The cue is a physical condition: an empty compartment. It is not a date or a schedule.

**Human action.** The person who empties the bin only moves the card. A different person, the material handler, scans cards on scheduled rounds and fills the empty bins. In some hospitals, RFID card readers replace the scanning rounds (same source). **[Documented]** At the University of Chicago Medical Center, a clinician places a "Low Stock" card in an RFID holder by the door. A "Stock out" card marks the last item used. Cards placed by 11:00 are restocked that afternoon ([NC State Supply Chain Resource Cooperative, practitioner case account](https://scm.ncsu.edu/scm-articles/article/using-rfid-two-bin-kanban-at-the-university-of-chicago-medical-center-healthcare-analytics-innovation)). **[Documented, practitioner account]**

**Clearing and persistence.** The signal persists as long as the bin stays empty and the card stays in the holder. It clears only when the restocker refills the bin and returns the card. Nobody has to remember that it is pending, because the empty compartment stays visible. **[Documented]** The backup bin also buys time: noticing a need and running out are separated by a full bin's worth of use. **[Inference]**

**Evidence of outcomes.**
- At Hospital Universitario Virgen Macarena (Seville), 208 of 1,123 nursing staff answered a survey (18.52%). They rated 12 statements on a 10-point scale. Mean overall satisfaction was 6.94. "Fewer expired items" scored highest (about 7.9). "Fewer stock-outs" scored lowest at 5.30 ([Aguilar-Escobar et al. 2015, §3](https://www.elsevier.es/es-revista-investigaciones-europeas-direccion-economia-empresa-345-articulo-hospital-kanban-system-implementation-evaluating-S1135252315000039)). **[Measured: perception, not stock data]** The authors flag a bias risk: two of them held logistics or administrative leadership roles at that hospital group. They also note the single-site design (§6).
- Hospitals and vendors claim large reductions in stockouts and nurse search time. I did not find these claims in peer-reviewed field studies with stock or time measurements. **[Reported]**

**Failure modes.** At the University of Chicago, most stockouts came from clinicians who took supplies without pulling the card. The supply lead tracked stockouts per nurse and coached each one: "If you pull the material, pull the card" ([NC State SCRC account](https://scm.ncsu.edu/scm-articles/article/using-rfid-two-bin-kanban-at-the-university-of-chicago-medical-center-healthcare-analytics-innovation)). **[Documented, practitioner account]** The physical condition (an empty bin) and the signal (the card) can diverge. The system fails when the signal depends on one extra human step at the moment of use. **[Inference]**

**Where the analogy breaks.**
- Kanban splits noticing and doing across two people and a schedule. At Orbi's desk, the same person notices, decides, and acts. **[Inference]**
- The condition lives in a physical object that the person handles anyway. Most Orbi tasks have no such object, but some do: an empty water bottle is a visible condition. **[Inference]**
- Hospital replenishment quantities are fixed and consumption is steady. Personal routines are irregular, and an opportunity to act may never come. **[Inference]**

## Case 2: Kitchen display and ticket flow

**Context.** Restaurant kitchens turn orders into a visible queue at each station. Paper tickets on a rail were the traditional form. Kitchen display systems (KDS) replace them with screens fed by the point-of-sale system. I use Toast's platform documentation as a primary source for KDS mechanics. It describes one vendor's product, not the whole industry ([Toast, Kitchen display system overview](https://doc.toasttab.com/doc/platformguide/platformKDSOverview.html)).

**Cue.** New tickets appear on the station screen with a sound and a flash. Changed or voided items trigger further sounds. Ticket header colors change with the ticket's age (same source). **[Documented]** The queue itself is the cue: cooks see pending work without asking for it. **[Inference]**

**Human action.** A prep station marks items as fulfilled. When all items on a ticket are done at prep stations, the ticket turns green on the expediter screen. The expediter confirms fulfillment once the food is physically at the pass. Two-level expediting can require confirmation at a first and then a second expediter. A yellow dot marks an item that at least one station is working on (same source). **[Documented]**

**Clearing and persistence.** A ticket disappears from a station when all its items are marked fulfilled. The screen offers a view of recently fulfilled tickets and a command to recall the last one (same source). **[Documented]** The clearing action is explicit, but a mistaken clear can be undone. The header color changes as the ticket ages. **[Documented]** Whether this makes old tickets more noticeable in practice is not documented. **[Inference]**

**Evidence of outcomes.** I found no peer-reviewed or independent evaluation of KDS effects on ticket times or errors. Web results were vendor and consultant blogs with conflicting, unsourced percentages. **[Reported]** This case therefore supports mechanics only.

**Failure modes.** The documentation shows the system's assumptions. Physical readiness and screen state are kept separate: green on the expediter screen means "items marked done", not "food at the pass". The recall command exists because tickets can be cleared by mistake. **[Inference from documented mechanics]** Vendor sources also argue that paper rails break down when orders arrive through several channels at once. That claim is **[Reported]**.

**Where the analogy breaks.**
- Kitchen work arrives from customers and must be finished within minutes. Orbi tasks unfold over hours or days, and the user decides whether to act now. **[Inference]**
- Kitchen screens show many tickets in arrival order across a team. The participant’s display shows two tasks at a time for one person. **[Inference]**
- A kitchen ticket is never meant to wait for a better moment. Waiting for an opportunity is central to Orbi's use. **[Inference]**

## Case 3: Paper flight strips and position relief in air traffic control

**Context.** En-route controllers keep a paper strip for each flight in holders next to the radar. Wendy Mackay observed a team of Paris en-route controllers for four months. She then compared eight control rooms in France and the Netherlands ([Mackay 1999, ACM TOCHI 6(4):311–340](https://doi.org/10.1145/331490.331491); [author's copy, archived](http://web.archive.org/web/20240828132847/https://www.lri.fr/~mackay/pdffiles/TOCHI2000.SaferPaper.pdf)). In the United States, handover between controllers follows a regulated procedure ([FAA Order JO 7110.65, Appendix A](https://www.faa.gov/air_traffic/publications/atpubs/atc_html/appendix_a.html)).

**Cue.** In Mackay's observations, the strips work as external memory. **[Documented, ethnographic]**
- Controllers "insert" future actions into the cycle, such as calling a pilot in three minutes.
- They "often take strips in their hands as a concrete reminder to deal with that strip next".
- Offsetting a strip left or right in its holder is "a very fast method of indicating conflicts or setting reminders".
- Mackay describes strips as "a concrete component of their mental representation, helping them handle more information and successfully deal with interruptions".
- A planning controller can move a strip into a colleague's peripheral view when it "should be dealt with soon, but not immediately". The strip goes into the colleague's focal view when the matter is urgent.

**Human action.** Controllers physically pick up, place, reorder, and annotate strips. Mackay reports that "it is the act of rearranging the strips, more than the final layout, that is important". Rearranging helps controllers register the traffic situation mentally. Most controllers taking over a position touch each strip and rearrange some. **[Documented, ethnographic]** One Maastricht controller said she did not always reread her handwritten notes, but writing them helped her remember what she had decided (same source). **[Documented, single informant]**

**Recovery after a handover.** The FAA procedure begins from the observation that "major problems occur whenever there is a heavy reliance upon memory, unsupported by routines or systematic reminders" ([JO 7110.65 Appendix A, Discussion](https://www.faa.gov/air_traffic/publications/atpubs/atc_html/appendix_a.html)). **[Documented]**
- The method is a "self-briefing". The relieving specialist first reads the Status Information Areas and follows a facility checklist.
- Next comes a verbal briefing, limited to abnormal items not shown in the status areas and items needing discussion.
- The relieving specialist then states that they have assumed responsibility.
- Finally, the departing specialist reviews the position for omissions and stays available if help is needed.

Status items "should be recorded as soon as it is operationally feasible so that it will not be forgotten" (Appendix A, Precautions). Facility checklists are tailored to each position and reviewed every year ([FAA Order JO 7210.3, 2-2-4](https://www.faa.gov/air_traffic/publications/atpubs/foa_html/chap2_section_2.html)). **[Documented]** Mackay observed the same pattern informally. Relieving radar controllers "rarely take more than a minute" before taking over. They survey the strips and the radar, ask a question or two, and build their picture over time. The outgoing controller stays nearby for about five minutes ([Mackay 1999](https://doi.org/10.1145/331490.331491)). **[Documented, ethnographic]**

**Clearing and persistence.** A strip stays on the board while its flight remains in the sector. Its position and annotations change, and it leaves when control passes on. Reminders made by offsetting a strip persist until the controller moves it back. **[Documented]**

**Evidence of outcomes.** Neither source measures outcomes. Mackay says plainly that the safety benefits of these practices are "difficult to quantify". The study is qualitative. **[Documented]**

**Failure modes.**
- Where centres tried to remove paper strips, paper came back informally. At the Amsterdam approach centre, a host said controllers "never write on strips anymore". Yet 80% of about 50 used strips that Mackay collected there were annotated. Removing strips led to "a proliferation of paper, with hand-written notes on the desk and post-it notes attached to the RADAR" ([Mackay 1999](https://doi.org/10.1145/331490.331491)). **[Measured: one small sample; otherwise Documented]**
- Controllers feared that tools taking over the routine strip check would make low-traffic periods "too easy to stop paying attention" (same source). **[Documented]**
- The FAA procedure warns against rushed reliefs and says simultaneous reliefs "should be approached with caution" ([JO 7110.65 Appendix A, Precautions](https://www.faa.gov/air_traffic/publications/atpubs/atc_html/appendix_a.html)). **[Documented]**

**Where the analogy breaks.**
- Air traffic control is team work with very high stakes and timescales of minutes. Orbi has one user with low stakes and timescales of hours or days. **[Inference]**
- Strips are handled freely with both hands. Orbi's display has one button and shows two lines. **[Inference]**
- In a handover, the outgoing controller is present and accountable for the briefing. When the Orbi user returns from travel, only the system's state is there to "brief" them. **[Inference]**

## Case 4: Energy Orb for electricity peak pricing

**Context.** Ambient Devices' Orb is a frosted globe that changes color according to a radio signal. California's 2004 Information Display Pilot gave Orbs to customers of Southern California Edison (SCE) and San Diego Gas & Electric who were already on a critical-peak-pricing rate. The pilot tested whether extra information increased their response to price ([Nexus Energy Software, Opinion Dynamics and Primen, *Information Display Pilot: California Statewide Pricing Pilot, Final Report*, 5 January 2005](http://web.archive.org/web/20250820061038/http://www.ambientdevices.com/images/pdf/IDP_California_Final-Report1.pdf)).

**Cue.** **[Documented]** The pilot's Orbs showed:
- blue for off-peak;
- green for on-peak;
- red for critical peak;
- flashing red during the four hours before a critical peak.

The team avoided yellow because "Orb yellow is pale and difficult to distinguish from green" (IDP report, pp. 18 and 5). Customers did not have to check anything; the object changed in their kitchen or on a manager's desk (IDP report, p. 60–61). **[Documented]**

**Human action.** Customers reduced use as they saw fit, by turning off lights, lowering air conditioning, or delaying the washer and dryer. No completion or acknowledgement was recorded (IDP report, pp. 8–9). **[Documented]**

**Clearing and persistence.** The signal is driven by an external condition, the price period. It clears by itself when the period ends, whatever the person did. It persists as long as the condition lasts, and nobody can dismiss it except by unplugging the device. **[Documented, with inference about dismissal]**

**Evidence of outcomes.**
- **[Measured]** In the IDP, only 32 residential and 29 commercial customers were analysed for load. Residential customers "appear to be responding", including during the four-hour warning. Commercial customers showed little or no effect. However, "none of the load savings were statistically significant" (IDP report, p. 10). A later section describes the savings during the warning period as "significant" (p. 60 ff.). This contradicts the executive summary, and the report does not reconcile the two statements.
- **[Measured: self-report]** Of 23 residential participants reached, 16 (70%) said the Orb led to changes. Six (26%) no longer had it installed. Of 26 commercial participants reached, 17 (65%) said it led to changes, and seven kept it installed without changing anything (IDP report, Tables 12 and 13).
- **[Measured]** The 2008 Smart Energy Pricing Pilot of Baltimore Gas and Electric was larger, with roughly 110–140 customers per Orb cell ([Faruqui and Sergici, The Brattle Group, *BGE's Smart Energy Pricing Pilot: Summer 2008 Impact Evaluation*, 2009](http://www.ambientdevices.com/images/pdf/BGESEPSummer2008Report-05_05_09.pdf)). Critical-peak reductions were 18–21% with prices alone and 23–27% with the Orb. With the Orb plus an air-conditioner cycling switch, they reached 29–33%. All were significant at the 5% level (Executive Summary). The Orb was always tested together with dynamic prices, never on its own.
- **[Reported]** A widely cited 2007 Wired column says SCE handed out 120 Orbs and that "within weeks, Orb users reduced their peak-period energy use by 40 percent". The utility manager quoted in it said the Orb worked because it was "less annoying and more persistent than a text alert". He had first tried automated calls, texts, and emails with "no dice" ([Clive Thompson, author's archived copy of the Wired column, 2007](http://www.collisiondetection.net/mt/archives/2007/08/a_couple_of_mon.php); [original Wired page, archived](http://web.archive.org/web/20130615164727/http://www.wired.com/techbiz/people/magazine/15-08/st_thompson)). I could not match the 40% figure to any published evaluation. It does not match the IDP report.

**Failure modes.** **[Documented]**
- Some participants unplugged the device. One said, "We are adults and can figure it out".
- Some Orbs broke or never arrived.
- Radio coverage sometimes required several installation attempts.
- Some commercial customers saw an Orb that stayed blue all the time.
- Many commercial customers said they could not change their use, whatever the signal.
- One commercial customer wanted more warning than the Orb gave.

(IDP report, pp. 18, 60–61.) A signal that rarely changes, or that points to an action the person cannot take, gets ignored or removed. **[Inference]**

**Where the analogy breaks.**
- The Orb shows one shared, external variable. Orbi shows specific personal obligations that the person must clear explicitly. **[Inference]**
- The desired response is diffuse ("use less"), with no completion. Orbi tasks are discrete, and completions are recorded. **[Inference]**
- The Orb's effect is bundled with a financial incentive. Orbi tasks have no price signal. **[Inference]**

## Case 5: Reminder packaging for long-term medication

**Context.** Calendar blister packs and similar packaging print a day or time next to each dose. They are used to help people take self-administered medication. A Cochrane review defines reminder packaging as packaging that "incorporates a date or time for a medication to be taken" ([Mahtani, Heneghan, Glasziou and Perera 2011, Cochrane CD005025](https://www.cochrane.org/evidence/CD005025_reminder-packaging-help-people-take-long-term-medications); [DOI](https://doi.org/10.1002/14651858.CD005025.pub3)). **[Documented]**

**Cue.** The cue is the package itself, at the point of use. A filled slot for today means the dose is still pending. An empty slot means it was taken. **[Inference: the review defines the packaging but does not analyse this mechanism.]**

**Human action.** Taking the dose clears the slot. No separate record is needed. **[Inference]**

**Clearing and persistence.** The slot can only be cleared by doing the task. A missed dose stays visible as a full slot for a past day, so after a gap the person sees one full slot per missed occurrence. **[Inference]**

**Evidence of outcomes.** **[Measured]** The review covered 12 randomized trials with 2,196 participants. ([Cochrane CD005025](https://www.cochrane.org/evidence/CD005025_reminder-packaging-help-people-take-long-term-medications)):
- Reminder packaging increased the percentage of pills taken by 11 points (95% CI 6 to 17). Heterogeneity was very high (I² = 96.3%).
- Self-reported adherence showed a non-significant reduction (OR 0.89, 95% CI 0.56 to 1.40).
- Diastolic blood pressure fell by 5.89 mmHg in two trials.
- Glycated haemoglobin fell by 0.72 in two trials, with considerable heterogeneity.

The authors conclude that the packaging "may represent a simple method for improving adherence for patients with selected conditions". The effect "was not large".

**Failure modes.** The review shows that results vary greatly between trials and that self-report and pill count disagree. It does not identify the conditions under which packaging fails. **[Measured: heterogeneity only]** Because slots are indexed by date, the package is a poor fit for tasks with no date or that depend on a condition. **[Inference]**

**Where the analogy breaks.**
- The package sits where the action happens, and taking the pill is the completion. Orbi's display sits at the desk, but many tasks happen elsewhere and are recorded on the phone. **[Inference]**
- Each slot is tied to a date. An afternoon water refill can depend on how quickly the bottle empties. **[Inference]**
- The package preserves visible evidence of each missed dose. The participant considers missed water refills irrelevant after travel. **[Inference]**

## Case 6: Clinical alarm fatigue

**Context.** Hospital physiologic monitors, infusion pumps, and ventilators alert clinicians to conditions that need attention. The Joint Commission's 2013 Sentinel Event Alert addresses failures in this system ([The Joint Commission, *Sentinel Event Alert* 50, 8 April 2013](https://digitalassets.jointcommission.org/api/public/content/f65e5c9df2b94000a99445e0a7877007)).

**Cue.** The cue is an audible and visual alarm, triggered when a monitored value crosses a configured limit. Clinicians do not have to check each monitor themselves. **[Documented]**

**Human action.** Clinicians assess the patient and either intervene, silence the alarm, or adjust its limits. **[Documented]**

**Clearing and persistence.** An alarm repeats or persists until the condition resolves or someone silences it. The thresholds, often left at default settings, decide what counts as a condition (SEA 50, p. 1). **[Documented]**

**Evidence of outcomes.** **[Measured]**
- SEA 50 states that an estimated 85–99% of alarm signals "do not require clinical intervention". Causes include limits set too tight, unadjusted defaults, dried-out electrodes, and misplaced sensors. Clinicians become "desensitized". They may "turn down the volume of the alarm, turn it off, or adjust the alarm settings outside the limits that are safe" (SEA 50, p. 1).
- The Joint Commission received 98 voluntary reports of alarm-related events between January 2009 and June 2012. Eighty involved a death. Alarms "inappropriately turned off" were a factor in 36 events. The Commission warns that these reports are not an epidemiological dataset (SEA 50, pp. 1–2).
- In an observational study of 461 adult ICU patients over 31 days, monitors produced 2,558,760 alarms, an audible burden of 187 per bed per day. Of 12,671 annotated arrhythmia alarms, 88.8% were false positives ([Drew et al. 2014, *PLOS ONE* 9(10):e110274](https://doi.org/10.1371/journal.pone.0110274), via PubMed 25338067).

**Failure modes.** This case is a failure mode. When most signals are not actionable, people stop responding and switch off the channel. Real conditions then go unnoticed. **[Documented]**

**Where the analogy breaks.**
- Clinical alarms are loud, interrupt people, are life-critical, and cover many patients. Orbi's display is silent and covers one person's low-stakes tasks. **[Inference]**
- A clinical alarm is generated by the system, not chosen by the person. In Orbi, the user decides which task stays in focus. **[Inference]**
- The shared mechanism, signals that are not actionable now teaching people to ignore the channel, also appears in case 4. It may still apply at Orbi's scale. **[Inference]**

## Cross-case observations

These are patterns across the cases, not recommendations.

| Case | Who produces the signal | What clears it | Behaviour when no one acts | Evidence strength |
| --- | --- | --- | --- | --- |
| Two-bin kanban | Physical condition plus a card that a person moves | Another person restocks | Persists, with a buffer before harm | Survey only |
| Kitchen display | Incoming orders | Explicit "fulfilled", with recall | Persists; header color changes with age | Documentation only |
| Flight strips | Controller's own placement and annotation | Controller moves the strip | Persists where placed | Ethnography |
| Energy Orb | External price condition | The condition ends, whatever the person did | Clears on its own | Small evaluation, plus a larger bundled one |
| Reminder packaging | Date printed on the slot | Doing the task | Persists and accumulates | Systematic review |
| Clinical alarms | Automatic threshold | Condition resolves or alarm silenced | Repeats until silenced | Large observational study |

1. **Physical state as the record.** In kanban, reminder packaging, and flight strips, the cue and the work state are the same object. Signal and reality diverge only when a person skips a step, as when nurses do not pull the card. **[Documented in case 1; inference elsewhere]**
2. **Self-placed versus imposed signals.** Controllers place and offset their own strips and adjust how much to externalize. Mackay reports that "the act of rearranging" matters more than the layout. Alarms and the Orb are imposed by the system. The worst failure mode, people switching the signal off, appears in the imposed cases (4, 6). **[Inference]**
3. **Signals that never change, or that the person cannot act on, get ignored.** Examples are Orbs that stayed "blue all of the time", customers who could not reduce use, and 85–99% of clinical alarms. **[Documented]**
4. **Recovery relies on state that is already written down.** The FAA procedure is built on "self-briefing" from status areas, plus a short verbal briefing for exceptions only. Mackay's relieving controllers rebuilt their picture from the strips in about a minute. **[Documented]**
5. **Clearing comes in different forms.** Clearing can be explicit and reversible (kitchen recall), done by someone else (kanban), done by completing the task itself (packaging), or automatic when the condition ends (Orb). **[Documented]**
6. **Outcome evidence is thin and often bundled.** The best quantitative result for a non-clinical ambient cue (BGE) cannot separate the Orb from the price. The most cited figure (40%) does not match its own pilot's evaluation. **[Documented]**

## Open questions

These questions are for later discovery and definition work. They are not proposals.

1. Which of the user's recurring tasks already have a physical condition that signals them, such as an empty water bottle or a medication box? How does the user currently notice those conditions?
2. When a task stays in focus on the display for hours, does it remain noticeable? Or does it become background, like an Orb that is "blue all of the time"?
3. How much of what the display shows at a given moment can the user act on right then? Is there a point at which unactionable items lead the user to ignore the display or switch it off?
4. Is the act of cycling through the queue part of how the user registers what is pending, as rearranging strips is for controllers? Or is it just a way to reach a task?
5. When the user leaves an item in focus deliberately, does it mean "next" or "do not forget"? Do those intentions need to look different to the user?
6. After travel or a long absence, what does the user need to understand at a glance before acting again? What would they currently have to reconstruct from memory?
7. Which conditions should end a task's pending state without a completion, if any, as the Orb's price period does? Which must always need an explicit completion?
8. How often do mistaken completions on the device happen? How does the user notice and recover from one today?
9. When the user is away from the desk, how do they recognize pending work? Is the desk display their only ambient cue?
10. Can any observed effect of the display be separated from other changes made at the same time, such as switching from TickTick, new routines, or new ordering? The Orb pilots show how easily these become bundled.

## Sources and link check

I checked all links on 2026-12-19 with HTTP requests from the research environment.

| Source | Type | Status |
| --- | --- | --- |
| [Toyota, Toyota Production System](https://global.toyota/en/company/vision-and-philosophy/production-system/) | Company primary | 200, read |
| [Aguilar-Escobar et al. 2015, open-access full text](https://www.elsevier.es/es-revista-investigaciones-europeas-direccion-economia-empresa-345-articulo-hospital-kanban-system-implementation-evaluating-S1135252315000039) ([DOI](https://doi.org/10.1016/j.iedee.2014.12.001)) | Peer-reviewed | 200, read; DOI metadata confirmed through Crossref |
| [NC State SCRC, University of Chicago two-bin account](https://scm.ncsu.edu/scm-articles/article/using-rfid-two-bin-kanban-at-the-university-of-chicago-medical-center-healthcare-analytics-innovation) | Practitioner account | 200, read |
| [Toast, KDS overview](https://doc.toasttab.com/doc/platformguide/platformKDSOverview.html) | Vendor documentation | 200, read |
| [Mackay 1999, DOI](https://doi.org/10.1145/331490.331491) | Peer-reviewed | Publisher page returned 403 to automated requests; metadata confirmed through Crossref |
| [Mackay, author's copy (archived)](http://web.archive.org/web/20240828132847/https://www.lri.fr/~mackay/pdffiles/TOCHI2000.SaferPaper.pdf) | Author copy | Read; the live author URL now returns 404 |
| [FAA JO 7110.65, Appendix A](https://www.faa.gov/air_traffic/publications/atpubs/atc_html/appendix_a.html) | Regulation | 200, read |
| [FAA JO 7210.3, 2-2-4](https://www.faa.gov/air_traffic/publications/atpubs/foa_html/chap2_section_2.html) | Regulation | 200, read |
| [IDP Final Report, 2005 (archived)](http://web.archive.org/web/20250820061038/http://www.ambientdevices.com/images/pdf/IDP_California_Final-Report1.pdf) | Evaluation report, hosted by the vendor | Read from the live vendor URL; archived copy linked |
| [BGE SEP Summer 2008 Impact Evaluation](http://www.ambientdevices.com/images/pdf/BGESEPSummer2008Report-05_05_09.pdf) | Evaluation report, hosted by the vendor | 200, read |
| [Thompson, Wired column, author's archived copy](http://www.collisiondetection.net/mt/archives/2007/08/a_couple_of_mon.php) | Press | 200, read; the [original Wired URL](http://web.archive.org/web/20130615164727/http://www.wired.com/techbiz/people/magazine/15-08/st_thompson) now returns 404, archived copy linked |
| [Cochrane CD005025 summary](https://www.cochrane.org/evidence/CD005025_reminder-packaging-help-people-take-long-term-medications) ([DOI](https://doi.org/10.1002/14651858.CD005025.pub3)) | Systematic review | Summary page 200, read (abstract and summary); the DOI resolver returned 403 to automated requests |
| [Joint Commission SEA 50](https://digitalassets.jointcommission.org/api/public/content/f65e5c9df2b94000a99445e0a7877007) | Safety alert | 200, read |
| [Drew et al. 2014](https://doi.org/10.1371/journal.pone.0110274) | Peer-reviewed | Abstract read through PubMed (PMID 25338067) |

## Limitations

- **Thin outcome evidence.** Only cases 5 and 6 rest on large quantitative studies. Cases 2 and 3 are mechanics only. Case 1 has a single-site perception survey whose authors flag a bias risk. Case 4's evaluations are small, or bundle the Orb with price incentives.
- **Vendor hosting.** Both Orb evaluation reports were retrieved from the vendor's website. They name independent authors (Nexus, Opinion Dynamics, Primen, and The Brattle Group), but I did not find copies on a utility or regulator website.
- **Unverified historical material.** I did not read primary sources on paper restaurant ticket rails, such as Whyte's 1949 *The Social Structure of the Restaurant*. Case 2 relies on modern KDS documentation from a single vendor.
- **Partial reading.** I read the Cochrane review through its abstract and plain-language summary, not the full text. I read the Drew et al. study through its PubMed abstract. I read Mackay's paper from an archived author copy, whose pagination may differ from the journal version.
- **Scope of jurisdiction.** The air traffic procedures are US FAA rules. Mackay's observations are from France and the Netherlands in the 1990s. Current practice in electronic-strip environments may differ.
- **Language and region.** All sources are in English and mostly from the US and Europe. I did not search for Brazilian sources.
- **Independent work.** As instructed, I did not consult any other Orbi discovery report. Overlaps or contradictions with them have not been checked.
