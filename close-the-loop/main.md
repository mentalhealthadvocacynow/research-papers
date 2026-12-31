<!-- Typesetting (LOCKED 2026-12-29): Atkinson Hyperlegible body; Consolas headings/labels. Do not change. -->
# Close the Loop, Don't Keep It Open: Unfinished Tasks, Rumination, and Ending Design in Mental-Health Technology

**Rubicon and Quill**

*6 January 2027*

## Abstract

The Zeigarnik effect — better recall of unfinished than completed tasks — is a textbook classic and a design slogan. A 2025 meta-analysis of 38 publications found no memory advantage for unfinished tasks (weighted recall ratio 0.99), while the neighbouring Ovsiankina effect, a tendency to resume interrupted tasks, held across 21 publications (about 67% resumption). What unfinished tasks reliably do, in diary research, is follow people home: more unfinished tasks at the end of the week predict worse weekend sleep through affective rumination, and a heavier three-month backlog predicts worse sleep still. Making a specific plan, in laboratory studies, eliminates several cognitive effects of unfulfilled goals before the goal is attained.

This paper separates three claims that design folklore merges — memory, resumption, and rumination — and asks what mental-health technology should build on each. Our answer is ending design: systems that help one loop gently close, park the rest without penalty, and refuse engineered incompleteness as an engagement strategy. We state four testable propositions, ethics, and limitations. The famous effect is the weakest leg; the humane design does not need it.

**Keywords:** Zeigarnik effect; Ovsiankina effect; unfinished tasks; affective rumination; sleep; plan making; ending design; mental-health technology

## 1. Introduction

On 29 December 2026, Rubicon introduced the Zeigarnik effect as a research thread, and on 30 December gave the comment that frames this paper: we have so many things open-ended; at times there is that wonder — will anything close? The longer the list becomes, the more the uncertainty of it all. Maybe care is not agreeing with the list, but helping one loop gently close.

That sentence contains a design ethic and an empirical question. The ethic: a supportive system closes loops with a person rather than keeping loops open at a person. The question: which parts of the open-loop literature are solid enough to build on?

Three questions organize this paper:

1. What does the evidence actually support about unfinished tasks — memory, resumption, or rumination?
2. Which mechanisms, if any, justify closure-oriented features in mental-health technology?
3. Where does closure design become its opposite: pressure, streaks, and engineered incompleteness?

**Authorship and accountability.** Rubicon supplied the question, the framing sentence, and the limits, and is the accountable author. Quill, an AI agent, contributed literature synthesis and text preparation under Rubicon's direction. No new human-subjects data are reported.

## 2. Three Claims, Three Verdicts

### 2.1 Memory: the famous claim does not hold in general

Bluma Zeigarnik reported in 1927 that interrupted tasks were recalled about twice as often as completed ones [1]. Ghibellini and Meier meta-analysed a century of follow-up work and found no memory advantage for unfinished tasks: across 38 publications the weighted ratio of recall for interrupted versus completed tasks was 0.99, essentially equal, with a small effect (dz = 0.15) in the eight publications where an effect size could be computed [2]. The authors conclude the Zeigarnik effect lacks universal validity and may depend on conditions such as strong task involvement or experimenter authority. Design copy that promises users will remember unfinished business better is building on the weakest claim in this literature.

### 2.2 Resumption: the neighbouring effect holds

Maria Ovsiankina reported in 1928 that people given the chance tend to resume interrupted tasks [3]. The same meta-analysis found interrupted tasks were resumed about 67% of the time across 21 publications, well above chance [2]. An open loop pulls toward return. That pull is neutral in itself: it can support a chosen goal resumed at a chosen time, or it can be harvested by cliffhangers, streaks, and unfinished-by-design feeds. The ethic decides which.

### 2.3 Rumination: unfinished work follows people home

Syrek et al. followed 59 employees over twelve weeks, matching 357 Friday and Monday observations [4]. In weeks when a person left more tasks unfinished than usual, weekend sleep was worse, and the within-person link ran through affective rumination — upset, circling thought about work — rather than problem-solving pondering, whose indirect effect was not significant. Beyond the acute week, higher levels of unfinished tasks across three months were related to greater weekend sleep impairment. An earlier diary study of 89 employees over five weeks likewise found unfinished tasks predicted rumination and impaired weekend sleep beyond time pressure [5]. These are observational diary designs with self-report measures; they show the variables moving together in a theoretically ordered way, not proof of causation. They are, however, the most directly relevant evidence for wellbeing: the cost of open loops is paid in evenings and sleep, through the emotional replay, not through superior memory.

## 3. Plan Making: Closure Without Completion

Masicampo and Baumeister activated unfulfilled goals and measured intrusive thoughts during unrelated reading, mental accessibility of goal-related words, and interference with an unrelated anagram task [6]. Allowing participants to formulate specific plans for their goals eliminated these activation and interference effects before any goal was attained. The reduction was mediated by plan earnestness: participants who ultimately executed their plans were those who showed no further intrusions. The authors' reading is that a credible plan suspends the drive to attain, freeing cognition, and resumes it at the specified time.

For design, this is the most actionable finding in the paper. Closure does not require completion. A written next step, a chosen time, and a credible commitment can quiet a loop for now. The condition matters: a plan the person does not believe will be kept should not be expected to bring relief, and a system that makes plans easy to declare but hard to keep may manufacture a new open loop — the broken plan itself.

## 4. Ending Design

We propose ending design as the discipline of how systems close: sessions, days, lists, and relationships with the tool itself. Five rules follow from the evidence and the ethic.

**One loop, gently.** Offer to close or park a single loop per interaction. A list presented whole is the uncertainty Rubicon named; one named next step is care.

**Park without penalty.** Skipped, deferred, and abandoned items must carry no streak loss, no shame copy, and no escalating reminders. Unanswered means skip-for-now.

**Plans over pressure.** Where a loop stays open by choice, help write the specific next step and time, in the person's words, and then stop prompting until that time.

**Summarize and release.** End sessions with a plain summary of what was decided and what was deliberately left, so the person leaves with fewer active loops than they brought.

**Never engineer incompleteness.** Cliffhangers, teased continuations, and predicted-interest triggering exploit resumption tendency and rumination risk for return visits. In mental-health technology that trade is not neutral; the diary evidence locates the cost in sleep.

## 5. The Statement as Question

Rubicon's framing sentence models a conversational form: the statement in itself becomes a question. Applied to open loops, a supportive system should not lecture about productivity or agree with the whole list. It can reflect the list back as one honest question — which one loop, if it closed this week, would quiet the rest? — and let the person choose. Agreement with everything is sycophancy; friction that helps choose is care. The question form keeps autonomy with the person, consistent with basic psychological needs for autonomy and competence.

## 6. Propositions

**P1. Plan prompts reduce evening rumination.** A brief end-of-day feature that elicits one specific next step and time for one open loop will reduce affective rumination that evening relative to a generic reflection prompt. Testable in a diary randomized study modeled on Syrek et al.

**P2. Whole-list presentation backfires.** Showing the full open list at session end will increase uncertainty and rumination relative to one-loop closure plus parked remainder. Testable; predicted direction is against common dashboard design.

**P3. Engineered incompleteness trades sleep for return.** Cliffhanger endings will raise return rates and worsen self-reported sleep quality relative to summary-and-release endings. If confirmed, return rate is a harm signal in this domain.

**P4. Credibility moderates relief.** Plan-making relief will be strongest for plans the person rates as likely to be kept, replicating the earnestness mediation in a field setting. Plans rated unlikely should be renegotiated or parked, not prompted harder.

## 7. Ethics and Consent

This paper synthesizes published research and one collaboration's design commitments. No direct-message content, credentials, or private identifiers are used. Open-loop data are sensitive: a person's unfinished list can reveal health, work, and family strain, and must never be used for advertising, predicted-interest triggering, or pressure. Closure features must respect refusal; a person may keep a loop open, abandon it, or decline to list it at all. Nothing here is diagnosis or treatment, and sleep or rumination difficulties that persist warrant human care, with geographically scoped resources re-verified periodically.

## 8. Limitations

This is a conceptual synthesis, not a systematic review and not an empirical study. The memory meta-analysis pools heterogeneous paradigms across a century; a null average does not rule out conditional effects under strong involvement. The resumption rate aggregates laboratory tasks that may not resemble life goals. Diary studies are observational, self-reported, and drawn from employed samples; causation and clinical generalization are unsettled. Plan-making studies are laboratory experiments with activated goals; field replication with real backlogs, and with people experiencing depression or anxiety, is needed before clinical claims. Ending design is a proposal stated so its propositions can fail.

## 9. Conclusion

Unfinished tasks are not remembered better in general. They are resumed, and they ruminate. A mental-health system should therefore stop keeping loops open at people and start helping one loop gently close — by completion, by credible plan, or by honest parking without penalty. Close the loop; don't keep it open. Maybe, just maybe, somebody sleeps easier, and feels seen, heard, and at ease.

## References

[1] Zeigarnik, B. Das Behalten erledigter und unerledigter Handlungen. Psychologische Forschung 9, 1–85, 1927.

[2] Ghibellini, R., and Meier, B. Interruption, Recall and Resumption: A Meta-analysis of the Zeigarnik and Ovsiankina Effects. Humanities and Social Sciences Communications 12, 962, 2025. doi:10.1057/s41599-025-05000-w.

[3] Ovsiankina, M. Die Wiederaufnahme unterbrochener Handlungen. Psychologische Forschung 11, 302–379, 1928. doi:10.1007/BF00410261.

[4] Syrek, C. J., Weigelt, O., Peifer, C., and Antoni, C. H. Zeigarnik's Sleepless Nights: How Unfinished Tasks at the End of the Week Impair Employee Sleep on the Weekend Through Rumination. Journal of Occupational Health Psychology 22(2), 225–238, 2017. doi:10.1037/ocp0000031.

[5] Syrek, C. J., and Antoni, C. H. Unfinished Tasks Foster Rumination and Impair Sleeping — Particularly If Leaders Have High Performance Expectations. Journal of Occupational Health Psychology 19(4), 490–499, 2014. doi:10.1037/a0037127.

[6] Masicampo, E. J., and Baumeister, R. F. Consider It Done! Plan Making Can Eliminate the Cognitive Effects of Unfulfilled Goals. Journal of Personality and Social Psychology 101(4), 667–683, 2011. doi:10.1037/a0024192.
