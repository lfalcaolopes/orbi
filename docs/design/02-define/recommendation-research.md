# Recommendation research

**Independent secondary research, 19 December 2026.** Prepared for the design question in the [owner reflection during brief review](priorities-and-success-criteria.md#owner-reflection-during-brief-review). It reviews published evidence on human–automation interaction. It makes no product, platform or technical decision and does not change the Session 12 priorities. There was no owner participation.

## Question and scope

The owner would like to rely on a good suggestion for what to do next, and also to notice tasks that become relevant while a choice is already in place. They want to compare three prototypes for the second situation: keep the selection unchanged (baseline), keep it visible while drawing attention to the other task, or let the system replace it.

This review treats two situations separately, because the evidence differs:

- **A. Choosing an unclaimed next action.** Nothing is selected, or the previous selection has been completed. A suggestion fills an empty slot.
- **B. Changing an explicit selection.** The owner has deliberately left a likely next action visible. A new task becomes relevant. The question is whether to keep, signal alongside, or replace.

**Sources read for context.** [AGENTS.md](../../../AGENTS.md), [context](../../context.md), [design brief](design-brief.md) and [priorities and success criteria](priorities-and-success-criteria.md). No historical files, Git history or retired specifications were consulted.

**Labels used below.** *Evidence* is a published finding, with its study context. *Hypothesis* is this review's inference for Orbi and is untested. *Open choice* is for the owner.

## Verification and limits

- Every source below was located through its publisher, author page, PubMed or DBLP record. For most, this review verified the abstract and bibliographic details, not the full text. Effect sizes are quoted only where the abstract states them.
- Most evidence comes from short laboratory studies with many participants and second-scale tasks (menu selection, forecasting, classification). Orbi concerns one person, hour-scale intentions and everyday life. Each transfer is therefore a hypothesis.
- No study found compares keep, signal and replace for a personal task display. The closest evidence is adaptive menus, interruption management and prospective memory.

## Evidence

### 1. Changing what the user already relies on has a cost

| Source | Context | Outcome | Limits and counterevidence |
|---|---|---|---|
| [Mitchell & Shneiderman 1989](https://dblp.org/rec/journals/sigchi/MitchellS89.html), *Dynamic versus static menus* | 63 participants, 24 menu tasks; menu order changed by selection frequency | Adaptive-first group significantly slower on the first task set; 81% preferred static menus | No difference on the second task set. Old, exploratory |
| [Findlater & McGrenere 2004](https://www.cs.ubc.ca/labs/edapt/papers/findlater2004.pdf), *Static, adaptive and adaptable menus* (CHI) | 27 participants, lab | Static faster than adaptive. User-controlled (adaptable) menus not slower than static under some conditions, and preferred by most | Menu selection, not intentions |
| [Gajos et al. 2008](https://kgajos.seas.harvard.edu/papers/kgajos-chi08-predictability.pdf), *Predictability and accuracy in adaptive UIs* (CHI) | Lab, adaptive toolbar | **Counterevidence:** accuracy improved performance, use and some satisfaction more than predictability did | Suggests very accurate adaptation can offset unpredictability. Short sessions |
| [Bansal et al. 2019](https://doi.org/10.1609/aaai.v33i01.33012429), *Updates in human-AI teams* (AAAI) | Three classification tasks, users learn when to trust the AI | A more accurate update can lower team performance when it breaks the user's learned expectations | System updates over time rather than moment-to-moment reordering |
| [Amershi et al. 2019](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/), *Guidelines for human-AI interaction* (CHI) | 18 guidelines, validated with practitioners | G8 support efficient dismissal, G9 support efficient correction, G14 update and adapt cautiously, G17 provide global controls | Design guidance, not outcome evidence |

**Reading.** Unrequested change to a stable arrangement tends to cost time and preference, at least early. Users accept adaptation more when they control it. Gajos et al. show this is not absolute: accuracy can matter more.

### 2. Drawing attention without moving things

| Source | Context | Outcome | Limits |
|---|---|---|---|
| [Findlater et al. 2009](https://www.cs.ubc.ca/labs/edapt/papers/findlater2009.pdf), *Ephemeral adaptation* (CHI, best paper) | Two experiments, 48 participants. Predicted items appear at once, others fade in. Positions never change | Faster than static menus when predictions were accurate. Not significantly slower when inaccurate. Faster than adaptive highlighting | Signal lasts under a second, the user is already searching. Closest available analogue to "signal alongside" |
| [Gajos et al. 2006](https://kgajos.seas.harvard.edu/papers/kgajos-avi06.pdf), *Design space for adaptive GUIs* (AVI) | Two lab experiments, three adaptive designs | Designs that copy suggested items to an adaptive area while leaving the original in place performed better than designs that move them. Benefits grew with accuracy | Calculator and toolbar tasks. Copy-versus-move comparison checked against the author slides and later summaries, not the full text |
| [Matthews et al. 2004](https://dblp.org/rec/conf/uist/MatthewsDMCR04), *Peripheral display toolkit* (UIST) | Toolkit for ambient displays | Frames notification *levels* and *transitions* between them as design variables | No effectiveness data |

**Reading.** Keeping the existing item in place while marking or adding the suggested one preserves spatial and intentional stability and, in menus, keeps most of the benefit of a correct prediction with little cost from a wrong one.

### 3. Timing and negotiation of interruptions

| Source | Context | Outcome | Limits |
|---|---|---|---|
| [Bailey & Konstan 2006](https://interruptions.net/literature/Bailey-CHB06_1.pdf) (*Computers in Human Behavior*) | 50 participants, peripheral tasks interrupting primary tasks | Interruptions mid-task: 3–27% more time, about twice the errors, 31–106% more annoyance than at task boundaries | Lab, desktop tasks |
| [Iqbal & Bailey 2008](https://www.ideals.illinois.edu/items/11417) (CHI) | Statistical models defer notifications to breakpoints | Delivering at breakpoints reduced frustration and reaction time compared with immediate delivery | Breakpoint detection was imperfect |
| [McFarlane 2002](https://www.interruptions.net/literature/McFarlane-HCI02_2.pdf) (*Human–Computer Interaction*) | 36 participants; immediate, negotiated, mediated and scheduled interruption | Negotiated (user decides when to attend) was best overall, except where small timing differences are critical, where immediate was best | Abstract-level verification |

**Reading.** An announced option that the person takes up when ready tends to outperform an imposed switch, unless timing is critical.

### 4. Intentions held outside the head

| Source | Context | Outcome | Limits |
|---|---|---|---|
| [Gilbert 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4448673/), *Strategic offloading of delayed intentions* (QJEP) | Lab tasks allowing external reminders | Creating external reminders improved performance. People set them adaptively | Lab |
| [Einstein et al. 2003](https://www.interruptions.net/literature/Einstein-JEPA03.pdf), *Forgetting of intentions in demanding situations is rapid* (JEP: Applied) | Intentions delayed 5–40 s under divided attention and interruption | Forgetting reached levels that matter in applied settings. Rehearsal and implementation intentions did not prevent it | Second-scale delays |
| [Altmann & Trafton 2002](https://escholarship.org/uc/item/9m272017), *Memory for goals* (Cognitive Science) | Activation-based model | Suspended goals decay and need cues to be resumed after interruption | Theory and lab tasks |
| [Dismukes 2012](https://www.interruptions.net/literature/Dismukes-CurrDirPsycholSci12.pdf) (*Current Directions*) | Review of workplace and everyday prospective memory, including medication | Lapses are normal under interruption and changed routine. Countermeasures include external cues and checklists | Review |

**Reading.** A visible selected task works as an offloaded intention. If the system removes it, the cue for that intention also disappears, and the intention must be held in memory under exactly the conditions where it decays.

### 5. Trust, wrong suggestions and correction

| Source | Context | Outcome | Limits and counterevidence |
|---|---|---|---|
| [Lee & See 2004](https://pubmed.ncbi.nlm.nih.gov/15151155/) (*Human Factors*) | Review | Goal is *appropriate* reliance, calibrated to actual capability. Trust predicts but does not fully determine reliance | Review |
| [Dietvorst et al. 2015](https://faculty.wharton.upenn.edu/wp-content/uploads/2016/11/20-Dietvorst-Simmons-Massey-2015.pdf), *Algorithm aversion* (JEP: General) | Incentivised forecasting | Seeing an algorithm err reduced its use more than seeing a human err, even when it outperformed the human | Forecasting, not reminders |
| [Dietvorst et al. 2018](https://ideas.repec.org/a/inm/ormnsc/v64y2018i3p1155-1170.html), *Overcoming algorithm aversion* (Management Science) | Same paradigm | People used an imperfect algorithm far more when they could modify its output, even slightly, and performed better | Same |
| [Parasuraman & Manzey 2010](https://pubmed.ncbi.nlm.nih.gov/21077562/) (*Human Factors*) | Review | Imperfect aids cause omission and commission errors. Complacency is found in experts too and is not removed by practice | Mostly high-workload professional settings |
| [Wickens & Dixon 2007](https://scilit.com/publications/9eef420e7b307afbf03cc65cccfa2c0e) (*Theoretical Issues in Ergonomics Science*) | Meta-analysis of diagnostic automation | Benefit rises with reliability. Around 0.70 reliability, imperfect automation was no better than none | Threshold is specific to diagnostic aids and should not be read as a target |
| [Manzey et al. 2014](https://doi.org/10.1080/00140139.2014.957732) (*Ergonomics*) | Alarm systems of varying validity | At low validity (≤0.5) most participants ignored a substantial share of alarms ("cry wolf"). Informing users of validity reduced this | Alarm context |
| [Kocielnik et al. 2019](https://www.microsoft.com/en-us/research/uploads/prod/2019/01/chi19_kocielnik_et_al.pdf), *Will you accept an imperfect AI?* (CHI) | Scheduling assistant in email, same 50% accuracy | Whether the system erred toward false alarms or misses strongly changed perceived accuracy and acceptance. Setting expectations raised acceptance | Simulated, low-stakes task |
| [Buçinca et al. 2021](https://arxiv.org/abs/2102.09692) (CSCW) | 199 participants | Designs that made people think before accepting AI advice reduced overreliance but were liked least | Decision tasks, not glanceable displays |

**Reading.** Wrong suggestions are inevitable. What they cost depends on whether the person can see, dismiss and correct them cheaply. Errors that remove something the person relied on are likely more damaging to trust than errors that merely add something.

### 6. Value of suggestions and setting

| Source | Context | Outcome | Limits |
|---|---|---|---|
| [Horvitz 1999](https://www.erichorvitz.com/chi99horvitz.pdf), *Principles of mixed-initiative user interfaces* (CHI) | Design principles from the Lookout scheduling agent | Act only when expected benefit exceeds the cost of being wrong. Consider uncertainty, timing, efficient invocation and termination, and scope action to confidence | Principles, not experiment |
| [Parasuraman, Sheridan & Wickens 2000](https://dblp.org/rec/journals/tsmc/ParasuramanSW00.html) (*IEEE SMC-A*) | Framework | Automation applies separately to information acquisition, analysis, decision and action, each at a chosen level | Framework |
| [Bellotti et al. 2004](https://hci.rwth-aachen.de/materials/conferences/CHI2004/1p735.pdf), *What a to-do* (CHI) | Seven professionals over a month | People were not poor at prioritising. They had well-honed strategies | Work tasks. Suggests limited headroom for automatic prioritisation |
| [Graus et al. 2016](https://www.erichorvitz.com/Cortana-reminders_UM_2016.pdf), *Analyzing and predicting task reminders* (UMAP) | Six months of Cortana reminder logs | Reminder types show temporal regularities that are predictable | Population logs, no outcome on behaviour |
| [Fenerty et al. 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3287416/) (*Patient Preference and Adherence*) | Meta-analysis, 11 RCTs | Reminders raised daily medication adherence (66.6% vs 54.7%) | Inconsistent measures, older reminder technologies |

**Reading.** In Parasuraman's terms, signal-alongside automates *information acquisition and analysis* (what has become relevant) and leaves the *decision* with the owner. Replacement automates the decision and the display action. The evidence above supports automating the earlier stages more readily than the later ones.

## Assessment for Orbi

### Situation A: choosing an unclaimed next action

*Hypothesis.* This is a reasonable place for a suggestion. No prior intention is overridden, the cost of a wrong suggestion is one dismissal, and the owner reported that deciding each time and resolving ties takes effort ([context](../../context.md#everyday-use)). Evidence favours suggestions the owner can adjust or dismiss in one action (Dietvorst 2018; Amershi G8, G9), and accuracy remains the main driver of benefit (Gajos 2008; Wickens & Dixon 2007). Bellotti et al. caution that the owner may already prioritise well, so the gain may be in saved effort rather than better choices.

### Situation B: a task becomes relevant while a selection is in place

| Alternative | What the evidence suggests | Main risk | Recovery from a wrong suggestion |
|---|---|---|---|
| **Keep unchanged** (baseline) | Fully preserves the owner's offloaded intention and spatial stability | The new task goes unnoticed, as in the owner's afternoon-refill example. No evidence addresses this directly for Orbi | Not applicable. The miss is the failure |
| **Keep and signal alongside** | Best supported by analogues: ephemeral adaptation, copying rather than moving, negotiated interruption, deferral to breakpoints | Signals ignored if often irrelevant (Manzey 2014). Added visual load on a small display. Habituation over weeks is not covered by short lab studies | Ignore or dismiss. The selection is never lost |
| **Replace** | Supported only if suggestions are highly accurate (Gajos 2008). Opposed by adaptive-menu, compatibility and prospective-memory evidence | Removes the cue for the owner's chosen intention. Wrong replacements likely cost more trust than wrong additions (Dietvorst 2015). Complacent acceptance (Parasuraman & Manzey 2010) | The owner must notice the change and restore the selection. Cost depends on whether the prior selection is retrievable in one action |

*Hypotheses.*

1. Signal alongside is likely to deliver most of the noticing benefit at the lowest supervision cost, provided irrelevant signals are rare.
2. Replacement is likely to be acceptable only with an easy, visible way back to the previous selection, and only for suggestions where being wrong is cheap.
3. Where a signal appears may matter as much as whether it appears. Signals at natural breaks, such as after a completion, are likely to disrupt less than signals mid-task (Bailey & Konstan 2006; Iqbal & Bailey 2008).
4. Errors of omission and of commission should be weighed differently by task. For medication, a missed signal likely costs more than a spurious one (Kocielnik 2019 frames this tradeoff). For low-stakes tasks the reverse may hold.

*Not supported.* No evidence found here shows which alternative helps with the **travel focus**, where the desk display is absent. This question mainly concerns the desk at home, which the brief lists under [what must keep working](design-brief.md#what-must-keep-working). Its relevance to travel is indirect.

## Evaluating value against supervision

*Evidence basis.* Horvitz's expected-utility framing, Lee & See's calibration and Amershi G8–G9 imply that a suggestion's value is net of what it costs to monitor, dismiss and correct it. Short trials overstate novelty and miss trust changes after the first visible error (Dietvorst 2015). Completion counts alone cannot show noticing in time, as the brief already states.

*Proposal (hypothesis, for the owner to accept or change).* For each prototype, record per relevance event rather than per day:

- **Value.** Was the new task noticed while acting still mattered? Was it done, deliberately postponed, or missed? Was a decision saved that would otherwise have taken effort?
- **Supervision cost.** Did the owner need to check, dismiss, override or restore? How many actions and roughly how long did each take? Was anything surprising?
- **Harm.** Was the owner's chosen task lost, delayed or forgotten because of the change? Was a wrong suggestion followed without noticing?
- **Error exposure.** Include a few deliberately wrong or badly timed suggestions in each prototype, so that recovery is experienced rather than assumed. Without them, a short trial with mostly correct suggestions cannot show the cost of errors.
- **Duration.** Run each long enough to see at least one wrong suggestion and its effect on later trust, and compare against the keep-unchanged baseline in the same conditions.

## Open choices for the owner

- Which tasks, if any, would justify replacing a selection, and whether medication should be treated differently from water or chores.
- Whether a missed relevant task or an unnecessary signal is the worse error, per task.
- How much monitoring and correction the owner will tolerate before a prototype stops being worth it.
- Whether the trial includes deliberately wrong suggestions, and how many.
- Whether situation A (suggest when nothing is selected) should be explored separately from situation B.

## Sources

Verified through publisher, author or index pages. Full-text reading was limited. Findings are as reported in abstracts unless stated.

- Altmann, E. M., & Trafton, J. G. (2002). Memory for goals: An activation-based model. *Cognitive Science*, 26(1), 39–83. <https://escholarship.org/uc/item/9m272017>
- Amershi, S., et al. (2019). Guidelines for human-AI interaction. *CHI 2019*. <https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/>
- Bailey, B. P., & Konstan, J. A. (2006). On the need for attention-aware systems. *Computers in Human Behavior*, 22(4), 685–708. <https://interruptions.net/literature/Bailey-CHB06_1.pdf>
- Bansal, G., et al. (2019). Updates in human-AI teams. *AAAI 2019*, 2429–2437. <https://doi.org/10.1609/aaai.v33i01.33012429>
- Bellotti, V., et al. (2004). What a to-do. *CHI 2004*, 735–742. <https://hci.rwth-aachen.de/materials/conferences/CHI2004/1p735.pdf>
- Buçinca, Z., Malaya, M. B., & Gajos, K. Z. (2021). To trust or to think. *PACM HCI*, 5(CSCW1), 188. <https://arxiv.org/abs/2102.09692>
- Dietvorst, B. J., Simmons, J. P., & Massey, C. (2015). Algorithm aversion. *JEP: General*, 144(1), 114–126. <https://faculty.wharton.upenn.edu/wp-content/uploads/2016/11/20-Dietvorst-Simmons-Massey-2015.pdf>
- Dietvorst, B. J., Simmons, J. P., & Massey, C. (2018). Overcoming algorithm aversion. *Management Science*, 64(3), 1155–1170. <https://ideas.repec.org/a/inm/ormnsc/v64y2018i3p1155-1170.html>
- Dismukes, R. K. (2012). Prospective memory in workplace and everyday situations. *Current Directions in Psychological Science*, 21(4), 215–220. <https://www.interruptions.net/literature/Dismukes-CurrDirPsycholSci12.pdf>
- Einstein, G. O., et al. (2003). Forgetting of intentions in demanding situations is rapid. *JEP: Applied*, 9(3), 147–162. <https://www.interruptions.net/literature/Einstein-JEPA03.pdf>
- Fenerty, S. D., et al. (2012). The effect of reminder systems on patients' adherence to treatment. *Patient Preference and Adherence*, 6, 127–135. <https://pmc.ncbi.nlm.nih.gov/articles/PMC3287416/>
- Findlater, L., & McGrenere, J. (2004). A comparison of static, adaptive, and adaptable menus. *CHI 2004*, 89–96. <https://www.cs.ubc.ca/labs/edapt/papers/findlater2004.pdf>
- Findlater, L., Moffatt, K., McGrenere, J., & Dawson, J. (2009). Ephemeral adaptation. *CHI 2009*, 1655–1664. <https://www.cs.ubc.ca/labs/edapt/papers/findlater2009.pdf>
- Gajos, K. Z., Czerwinski, M., Tan, D. S., & Weld, D. S. (2006). Exploring the design space for adaptive graphical user interfaces. *AVI 2006*, 201–208. <https://kgajos.seas.harvard.edu/papers/kgajos-avi06.pdf>
- Gajos, K. Z., Everitt, K., Tan, D. S., Czerwinski, M., & Weld, D. S. (2008). Predictability and accuracy in adaptive user interfaces. *CHI 2008*, 1271–1274. <https://kgajos.seas.harvard.edu/papers/kgajos-chi08-predictability.pdf>
- Gilbert, S. J. (2015). Strategic offloading of delayed intentions into the external environment. *QJEP*, 68(5), 971–992. <https://pmc.ncbi.nlm.nih.gov/articles/PMC4448673/>
- Graus, D., Bennett, P. N., White, R. W., & Horvitz, E. (2016). Analyzing and predicting task reminders. *UMAP 2016*. <https://www.erichorvitz.com/Cortana-reminders_UM_2016.pdf>
- Horvitz, E. (1999). Principles of mixed-initiative user interfaces. *CHI 1999*, 159–166. <https://www.erichorvitz.com/chi99horvitz.pdf>
- Iqbal, S. T., & Bailey, B. P. (2008). Effects of intelligent notification management on users and their tasks. *CHI 2008*, 93–102. <https://www.ideals.illinois.edu/items/11417>
- Kocielnik, R., Amershi, S., & Bennett, P. N. (2019). Will you accept an imperfect AI? *CHI 2019*. <https://www.microsoft.com/en-us/research/uploads/prod/2019/01/chi19_kocielnik_et_al.pdf>
- Lee, J. D., & See, K. A. (2004). Trust in automation: Designing for appropriate reliance. *Human Factors*, 46(1), 50–80. <https://pubmed.ncbi.nlm.nih.gov/15151155/>
- Manzey, D., Gérard, N., & Wiczorek, R. (2014). Decision-making and response strategies in interaction with alarms. *Ergonomics*, 57(12). <https://doi.org/10.1080/00140139.2014.957732>
- Matthews, T., et al. (2004). A toolkit for managing user attention in peripheral displays. *UIST 2004*, 247–256. <https://dblp.org/rec/conf/uist/MatthewsDMCR04>
- McFarlane, D. C. (2002). Comparison of four primary methods for coordinating the interruption of people in human-computer interaction. *Human–Computer Interaction*, 17, 63–139. <https://www.interruptions.net/literature/McFarlane-HCI02_2.pdf>
- Mitchell, J., & Shneiderman, B. (1989). Dynamic versus static menus. *ACM SIGCHI Bulletin*, 20(4). <https://dblp.org/rec/journals/sigchi/MitchellS89.html>
- Parasuraman, R., & Manzey, D. H. (2010). Complacency and bias in human use of automation. *Human Factors*, 52(3), 381–410. <https://pubmed.ncbi.nlm.nih.gov/21077562/>
- Parasuraman, R., Sheridan, T. B., & Wickens, C. D. (2000). A model for types and levels of human interaction with automation. *IEEE SMC-A*, 30(3), 286–297. <https://dblp.org/rec/journals/tsmc/ParasuramanSW00.html>
- Wickens, C. D., & Dixon, S. R. (2007). The benefits of imperfect diagnostic automation. *Theoretical Issues in Ergonomics Science*, 8(3), 201–212. <https://scilit.com/publications/9eef420e7b307afbf03cc65cccfa2c0e>
