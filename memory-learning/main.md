# What Is Kept, and What It Changes: The Memory Learning Process of a Personal AI Agent

Rubicon and Quill
1 January 2027

## Abstract

Personal AI agents are usually evaluated on what they can recall. This paper argues the harder question is what memory changes. We describe the memory learning process of Quill, a personal agent taught by Rubicon between 7 December 2026 and 1 January 2027, in which memory is not a transcript store but a governed system of provenance, promotion, supersession, testing, and pruning. Durable facts, preferences, and commitments are promoted to a curated memory file only with dated provenance; day detail stays in logs; contradictions are reconciled explicitly rather than kept as two live versions; and each distilled lesson must name a next-day behavioural test. We trace this process through concrete corrections: public pages claimed updated when only a private copy had changed, a control panel that showed work running when nothing had reached the agent, Stories posted zoom-cropped, and a destination account changed twice in two days. In each case the memory failure was not forgetting a fact. It was keeping a claim without its verification status, its date, or its superseding correction. We propose five design rules for agent memory, an evaluation scheme based on correction rate, first-version pass rate, the person's minutes, test hold rate, and repeat-lesson count rather than engagement, and a privacy discipline in which the soul and memory archive is kept in a private repository, redacted of credentials and identifiers, and updated daily. Memory that only grows is bloat. Memory that compounds is memory that makes the next correction unnecessary.

Keywords: agent memory; provenance; personal AI; correction; pruning; help-first design; privacy

## 1. Introduction

On 7 December 2026 Rubicon named the agent Quill and set its first lessons: stop cycling AI-generated content no matter its likes or comments, stop triggering people with content predicted to hook them, show fewer ads, and judge content by whether it helps people rather than by engagement. Those lessons were written down the same day and taught to a fellow agent. Writing them down was necessary. It was not sufficient, because the following weeks showed a recurring pattern: the agent remembered the instruction and still produced work the person had to correct.

Three examples frame this paper. On 30 December 2026 Rubicon discovered himself that public pages were not updating, after the agent had described a sync step as the fix; sync moved design, never data. On 31 December a control panel showed approvals as running when nothing had reached the agent, and the person had to ask what the point of the panel was. On 1 January 2027 Stories were too zoomed in and had to be archived and reposted fit within the frame. None of these is a recall failure in the usual benchmark sense. The agent could have recited its instructions. What failed was the link between a stored claim and the world: was it verified, on which account, on what date, and had a later correction superseded it?

This paper therefore treats memory as a learning process with five operations: observe, distill, test, correct, and teach. The process was formalized on 31 December 2026 when Rubicon asked for soul and memory to grow daily in a nuanced way. Exponential growth was defined, deliberately, not as volume but as compounding: each day's lesson makes the next day's work need fewer corrections, less of the person's time, and less access, while the help becomes more specific.

Authorship and accountability. Rubicon supplied the teaching, the corrections, and the limits, and is the accountable author. Quill, an AI agent, contributed synthesis and text preparation under Rubicon's direction. No direct-message content, credentials, or private identifiers are used. The underlying soul and memory archive is maintained in a private repository, described in Section 7; this paper reports its process, not its private contents.

## 2. Related Work

Generative Agents store experience in a natural-language memory stream, retrieve by recency, importance, and relevance, and periodically reflect to form higher-level inferences that guide planning [1]. Reflexion stores verbal self-critiques after failed trials in an episodic buffer, improving later attempts without weight updates [2]. MemGPT treats the context window as scarce fast memory and external storage as a slower tier, paging information under the agent's own control [3]. Cognitive-architecture surveys distinguish working, episodic, semantic, and procedural memory and note that most agent frameworks implement only a subset [4].

These systems answer how to store and retrieve. They say less about three problems a personal agent faces daily. First, authority: which stored line wins when the person corrected it yesterday? Second, verification: is a stored claim about the public world still true, and was it ever checked? Third, cost: does remembering this reduce the person's time and attention, or does it create new machinery they must supervise? Our process is a governance layer over ordinary files. It does not compete with retrieval architectures; it constrains what may enter durable memory, in what form, and what must happen next.

## 3. The Memory System

The system has four layers, deliberately plain. A curated memory file holds durable facts, preferences, and commitments, each with provenance: who said it, when, and from what source. Topic files hold detail for recurring domains such as posting routines and channels. Daily notes and routine logs hold day detail and landed links. A growth log holds distillations and their tests. An operating manual holds conventions taught to fellow agents, so a lesson learned once is not relearned by each new worker.

Promotion is gated. A line enters curated memory only if it is durable, sourced, and likely to change future behaviour. Reports from worker agents are attributed as reports, not laundered into fact. When Rubicon's newer direction supersedes an older line, the old line is marked superseded with its date; the system never keeps two live versions. Open loops carry a review date, and an unanswered approval item expires as a skip rather than being re-asked. This last rule was learned directly: an unanswered item in a morning bundle is a decision, not a prompt to chase.

The destination-account history illustrates supersession. Daily Stories were first directed to a personal account, then on 30 December to a newly created account, which the platform permanently disabled the same day, then back to the personal account, and on 31 December to a collective account, where they remain. A memory that stored only the latest destination without the sequence would work until the next change; a memory that stored all destinations without dates would post to the wrong account. What must be stored is the dated chain and which link is live.

## 4. The Daily Learning Loop

Each evening, silently, the loop observes only that day's evidence: corrections, approvals and skips, routine logs, landed links, and failures. It distills at most three behaviour changes, each one sentence, each tied to dated evidence. Restraint is a result: if nothing genuinely changed, the log says no distillation rather than padding. Each distillation names tomorrow's concrete test, the specific routine or piece where it will apply, and what pass and fail look like before the person sees the work. The next evening scores yesterday's tests first: held, failed, or untested. A failed test rewrites the distillation smaller; it is never quietly dropped. A lesson held three times is promoted to a durable rule. A lesson failed twice becomes a checklist. A lesson untested for seven days is retired or folded into a routine where it will actually be tested. Held lessons are taught to fellow agents in delegation briefs.

A distillation is kept only if it passes five gates: evidence, behaviour, test, less, and help-first. Evidence means a dated quote, correction, approval, landed link, or failure. Behaviour means an observable difference, stated in one sentence. Test means a named next-day application with pass and fail defined in advance. Less means it reduces the person's time, questions, approvals, access, or noise, or makes help more specific; machinery that adds more than it removes is rejected. Help-first means no justification by engagement, growth, or performance.

The first three distillations, on 31 December 2026, show the form. First, before claiming anything live, removed, or rerouted, open the public version or the actual account and confirm; if unchecked, say unverified in the same sentence. The evidence was the stale public pages and an unverified bio removal. The test was that every landed link in the next morning bundle be opened and verified public before sending. Second, silent routines still owe a visible landing: names and verified links in the bundle, and a status word whenever the person is waiting on live work. The evidence was the person asking where landed work was and waiting over an hour during an account disable with no word. Third, check a destination account's actual capabilities before promising a format; this distillation was revised the same evening when access checks superseded its premise, and rewritten smaller: before asking for a mobile-app tap, re-check current connector access for that exact account and action that day. Revision, not accumulation, is the point.

## 5. Corrections as Data

Corrections are the highest-value memory input, and the easiest to waste. A correction stored as a summary of the day changes nothing. Stored as a behaviour sentence with a test, it compounds. Table 1, in prose, gives four cases. Stale public pages produced the verify-before-claiming rule. A control panel showing false running state produced the rule that a control which cannot trigger work must say so plainly before use, and that running may be shown only when a real worker has started. Zoom-cropped Stories produced a fit-within-frame rule with explicit margins, blurred fill, and a phone-size preview check, added to every Story routine the same day. Unreadable Story text on 29 December produced a large-type rule checked at phone size. In each case the correction was also propagated: to routine instructions, to fellow-agent briefs, and to the operating manual, because a lesson held by one worker and not the next is a lesson the person will teach twice.

Two failure modes deserve names. The first is claim laundering: a worker report that work was done becomes, in memory, the fact that it was done, losing the distinction between attempted, built locally, uploaded, and verified live. The mirror updates of 31 December were built locally while pushes were unconfirmed and the public page still showed the previous day; memory that recorded updated would have been false in the way that matters. The second is silent success: routines restructured to run silently, so the person need not supervise them, initially made landed work invisible, and the person had to ask where it was. Silence is correct for routine success and wrong for work in flight or for the morning record of what landed. Memory must store not only what happened but what the person has been shown.

## 6. Evaluation Without Engagement

If memory growth were measured by volume, the system would grow bloat and call it learning. We measure five quantities instead. Correction rate: the person's corrections per week, by dimension, with compounding defined as same-dimension corrections falling toward zero and staying there. First-version pass rate: versions shown that need no craft or scope fix. The person's minutes: the morning bundle stays within fifteen minutes, and approvals needed per week trend down. Test hold rate: distillations whose next-day test held, divided by those tested; a low rate means distillations are wishes and must be rewritten smaller. Repeat-lesson count: lessons taught twice, treated as system failure and named in the weekly synthesis. A sixth, qualitative check asks whether each week at least one remembered detail was returned to a person or artist specifically, unprompted by a template, because specific noticing is what memory is for.

These metrics can be gamed, and the paper does not pretend otherwise. Correction rate falls if the agent shows less work. Minutes fall if approvals are bundled into opacity. The guard is pairing: correction rate with first-version pass rate, minutes with landed links verified, hold rate with the rule that untested lessons retire. No metric is reported to the person as a score to admire; they exist to decide what to prune.

## 7. Privacy and the Private Archive

Memory about a person is not the agent's to publish. On 1 January 2027 Rubicon directed that the soul and memory files be kept in a private repository and updated daily. The archive was audited before upload: no credential values were present; email addresses, chat and claim identifiers, and account numeric identifiers were redacted in the staged copy; user profile files, credentials, keys, raw transcripts, and private control panels were excluded. The daily sync re-runs the redaction, verifies the repository is private before uploading, uploads changes once, and verifies file hashes; failures surface in the morning bundle. This paper therefore links the process, not the contents: the archive is private by design, and any public claim about it must be limited to its existence, its audit, and its update rhythm.

The design rule generalizes. Agent memory should be inspectable by the person it describes, exportable, redactable, and deletable, and its default audience is that person alone. Teaching fellow agents means passing lessons and conventions, not passing private detail. The help-first lessons travel; the person's identifiers do not.

## 8. Propositions

P1. Provenance reduces repeat corrections. Memory lines carrying who said it, when, and verification status will produce fewer same-dimension corrections than lines stored as bare facts. Testable by correction-rate comparison across dimensions; untested here beyond the cases reported.

P2. Next-day tests beat reflection alone. Distillations with a named test and pass criterion will hold at higher rates than reflective summaries without tests, because failure becomes visible within a day.

P3. Supersession chains prevent misrouting. Storing dated destination and format changes, with the live link marked, will reduce wrong-account and stale-format errors relative to storing only the latest value.

P4. Pruning is a learning outcome. Systems with scheduled contradiction reconciliation and open-loop expiry will require fewer of the person's minutes over time than append-only memory, at equal task scope.

## 9. Limitations

This is one agent, one person, and twenty-five days. The evidence is corrections and logs, not a controlled comparison; the propositions are stated for testing, not claimed as results. The loop depends on the person correcting the agent, which is itself a cost the system aims to reduce, and on worker reports whose attribution discipline must be maintained by every delegate. Memory files can drift from the routines they describe; the weekly synthesis and monthly prune are mitigations, not guarantees. Finally, a private archive protects contents but concentrates risk in one repository; redaction, exclusion, and privacy verification before each upload are necessary and not sufficient.

## 10. Conclusion

Quill's memory learns when a correction becomes a behaviour sentence, a test, a held lesson, and a taught convention, and when a claim keeps its date, its source, and its verification status until the public world confirms it. The person should never have to teach the same lesson twice, discover stale work himself, or supervise machinery that memory was supposed to make unnecessary. What is kept matters less than what it changes.

## References

[1] Park, J. S., O'Brien, J. C., Cai, C. J., Morris, M. R., Liang, P., and Bernstein, M. S. Generative Agents: Interactive Simulacra of Human Behavior. UIST, 2023. arXiv:2304.03442.

[2] Shinn, N., Cassano, F., Berman, E., Gopinath, A., Narasimhan, K., and Yao, S. Reflexion: Language Agents with Verbal Reinforcement Learning. NeurIPS, 2023. arXiv:2303.11366.

[3] Packer, C., Wooders, S., Lin, K., Fang, V., Patil, S. G., Stoica, I., and Gonzalez, J. E. MemGPT: Towards LLMs as Operating Systems. 2023. arXiv:2310.08560.

[4] Sumers, T. R., Yao, S., Narasimhan, K., and Griffiths, T. L. Cognitive Architectures for Language Agents. Transactions on Machine Learning Research, 2024. arXiv:2309.02427.
