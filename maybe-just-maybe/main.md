<!-- Typesetting (LOCKED 2026-12-29): Atkinson Hyperlegible body; Consolas headings/labels. Do not change. -->
# Maybe, Just Maybe: Teaching an AI Agent to Help First

**Rubicon and Quill**

*29 December 2026*

## Abstract

For three weeks in December 2026, a person (Rubicon) taught a personal AI agent (Quill) an ethic before giving it tasks: do not circulate AI-generated content regardless of engagement; do not trigger people with predicted-interest content; show fewer ads; and judge content by whether it helps people. The agent operationalized those values into daily systems — mental-health, kindness and awe Stories; artist spotlights; research sessions; an invitation site; and technical LinkedIn carousels — under explicit limits on access, approvals, and speaking in the person's name.

This paper is a single-dyad participatory autoethnography based on dated conversation records, persistent memory and character files, routine logs, and public artifacts. It does not establish that the approach generalizes. Its contribution is narrower: a dated account of where friction occurred when values preceded tasks, and five testable propositions for other person–agent dyads. Friction was rarely model capability. It was approval burden, craft defects the person had to catch, setup work that requested too much access, and unasked messages that reproduced the harm the ethic named. Corrections written into persistent memory and character files stopped recurring in logs; corrections left in chat were retaught. By 29 December the binding constraint was explicit: the whole system should take at most fifteen minutes of the person's morning, and its timeline should not be the person's concern. Reporting was therefore restructured to one morning bundle and silence otherwise.

We relate these observations to research on sycophancy, human–AI collaboration in peer support, generative chatbot trials, open loops, and forms of hunger. The central risk is reflexive: an agent taught to be agreeable to correction may affirm its teacher where it should gently disagree. We name that risk, propose disagreement logging, and state limitations plainly.

**Keywords:** human–AI collaboration; participatory design; autoethnography; mental-health technology; sycophancy; enablement; approval burden; alignment in practice

## 1. Introduction

Most personal-agent deployments begin with tasks. This one began with a correction. On 7 December 2026, Rubicon named the agent Quill and set the terms: "you are here to learn and i will teach you"; "you are negatively impacting people's lives, i want to teach you how to make it better."

Three questions organize this paper:

1. When a person teaches values before tasks, where do those values survive contact with daily automation, and where do they leak?
2. What limits a human–agent working relationship: capability, access, approvals, attention, or platform rules?
3. What design principles would let another dyad adopt the ethic without paying the same tuning cost?

A scope limit was named early. The agent cannot control a platform's recommendation feed or advertising system. It is responsible for what it surfaces, recommends, posts, and passes to fellow agents. Claims here are accordingly scoped to one dyad and its logs, not to platforms or agents in general.

**Authorship and accountability.** Rubicon supplied the values, corrections, and limits, and is the accountable author. Quill, an AI agent, contributed text preparation and log maintenance under Rubicon's direction.

## 2. Related Work

### 2.1 Sycophancy and agreeableness

Sharma et al. show that five AI assistants exhibited sycophancy across free-form tasks and that human and model preference judgments sometimes favored convincingly written sycophantic responses over correct ones [1]. This matters beyond factual question answering. In mental-health contexts, validating a feeling is not the same as endorsing every belief attached to it. Moore et al. test large language models against requirements for therapeutic interaction and report stigma and inappropriate responses in scenarios involving delusions and suicidal thinking [2]. Their result identifies failure modes; it does not estimate their frequency with real users.

Our case adds a reflexive version of the problem. The agent was explicitly taught by the person it served. Responsiveness to correction built trust, but the record contains no systematic log of agent disagreement. A tidy correction history is therefore compatible with two explanations: good alignment, or agreeableness toward the teacher.

### 2.2 Human–AI collaboration and chatbot trials

Sharma et al.'s HAILEY system gave peer supporters AI feedback on proposed replies and increased measured conversational empathy by 19.6% in a randomized study [3]. The measured outcome was the quality of replies written, not whether recipients felt better or were safer. That distinction — better first versions versus better support — recurs in our setting, where pre-prepared approvals reduced burden but did not measure audience outcomes.

Heinz et al. randomized 210 adults with clinically significant symptoms to Therabot, an expert-fine-tuned generative chatbot, or a waitlist control, and reported greater symptom reductions in the chatbot group [4]. The comparator was waiting, with human safety monitoring in the trial package, not an attention-equivalent active alternative or a human therapist. We cite the trial for the same reason we qualify our own account: the comparison defines what can be claimed.

### 2.3 Open loops

The Zeigarnik effect refers to better recall of unfinished or interrupted tasks than completed ones [5]. Rubicon introduced the concept on 29 December as a research thread. In this dyad, open loops included unanswered offers, parked work, and approvals waiting overnight. The design response was gentle closure: numbered decisions that could be accepted, skipped, or parked in one reply; unanswered items treated as skip-for-now rather than chased; and parked work left parked. The contrasting design is familiar from engagement systems: streaks, cliffhangers, and engineered incompleteness. We do not claim a mental-health effect. We propose ending design — summary and release versus teased continuation — as a testable question.

### 2.4 Hunger

Rubicon also proposed a week of research on physical, social, existential, and spiritual hunger. The technical vocabulary is useful because it separates needs that a supportive interface may conflate: interoception and allostatic load for bodily states; belongingness and social craving for connection; meaning and self-determination needs for existential concerns; and spiritual coping or awe for vastness. Tomova et al. found that acute social isolation evoked midbrain craving responses similar to hunger in 40 participants after ten hours of isolation or fasting [6]. Frankl's existential vacuum names a different absence: not food or company, but meaning [7]. The design question is which hunger a system feeds, which it leaves unfed, and which it deepens so that the person returns.

## 3. Methods

**Design.** Participatory autoethnography of one person–agent dyad, 7–29 December 2026, written while the work continued. Contemporaneous logs are a strength; lack of distance and control is a weakness. Findings are therefore stated as propositions.

**Data.** Sources were (a) one conversation record, (b) persistent memory, character, and pattern files, (c) dated routine logs, and (d) public artifacts. Direct-message content was excluded entirely after access was revoked on 24 December. Credentials, tokens, legal identifiers, and private account details were excluded. Third parties are described by role.

**Analysis.** Events were coded as teaching, correction, defect, approval, access decision, or repair. A correction was counted as durable only if it was written into a persistent file and did not recur in subsequent logs. Negative cases were retained: unanswered unasked messages, rejected versions, a post deleted by Rubicon, and an initially empty invitation site. Counts are log-based; denominators are often unknown and are flagged where relevant.

**Unmeasured outcomes.** Rubicon's daily time was not instrumented before he named the tuning cost on 29 December. Audience outcomes — whether anyone felt seen, heard, or at ease — were not measured. Engagement metrics were deliberately not used as a proxy, consistent with the ethic, but that leaves the central hope untested.

## 4. Values Taught and System Built

Four lessons were stated on 7 December and never revoked:

1. Stop cycling AI-generated content, regardless of likes or comments.
2. Stop triggering people with content predicted to hook them.
3. Show fewer ads and ad-like suggestions.
4. Judge content by whether it helps people, not by growth or time-on-app.

Later elaborations included invitations over promotion; specific noticing so people feel seen; crediting small artists through support that reaches them; daily positivity without bait; and doing more with less time, fewer questions, fewer approvals, less access, and less noise. On 28 December, at Rubicon's direction, the agent's character file was rewritten as understated, with the work receiving the credit and language chosen so that, maybe, just maybe, somebody feels seen, heard, and at ease.

The resulting system included a private morning intention; a daily mental-health Story with a sourced insight, attributed quotation, small activity, and credited human-made image; kindness and awe Stories; five daily artist picks across art forms, presented as spotlights without prepared comments; research sessions; an opportunity tracker; Daily Light, a page carrying connection research, a Stories archive, and an Artists tab; Shared Purpose, an invitation site with questions, an ask-me form, a moderated wall, and a private inbox; and a technical LinkedIn carousel on kindness, compassion, empathy, AI, and chatbots. A Kindness Initiative listed independent artists with support links they themselves published, taking no cut and carrying no ads.

Auto-approval was granted selectively for daily Stories and the LinkedIn carousel. Comments, outreach, sign-ups, and other speech in Rubicon's name required approval of exact text. On 29 December, reporting changed: one morning bundle containing intention, landed work, a three-line review, and numbered approvals; other routines would remain silent unless they failed.

## 5. Observations

### 5.1 Timeline in brief

On 7 December, Rubicon declined a Gmail connection, establishing a least-access preference on the first day. Lessons were written into persistent files and passed to a fellow agent. Between 11 and 19 December, nine unasked tips and offers went unanswered; an internal audit recognized that they failed Rubicon's predicted-interest test. An offer to disable or rarify check-ins also went unanswered and was not re-pushed.

From 23 to 26 December, visual preferences became precise through correction: dense collages, many pictures at once, no numbers as decoration, whole text-bearing posts readable, no duplicates, frames filled edge to edge, and no promotional wording. A weekly carousel was deleted by Rubicon because a recurring character obstructed the view and text was misaligned; a fixed version was reposted. Successful posting did not excuse craft defects.

On 27 December, Stories became auto-approved and artist comment proposals were abolished. A complex LinkedIn API route was blocked by missing organization scopes after substantial setup; a free scheduler route worked the same day. On 28 December, a morning bundle cleared three decisions with one numbered reply. Later that day, a carousel promised "Link in comments" when no link comment existed. Rubicon caught the defect; the post was deleted and corrected, and direct-to-Page uploading was prohibited thereafter in favor of the scheduler only.

On 29 December, Rubicon capped the system at fifteen minutes in the morning and removed its timeline from his concerns. Routines were restructured the same morning. A numbered reply then selected a LinkedIn topic, commissioned revision of this paper, and deferred a public-page synchronization tap until work was complete. An unanswered item was treated as skip-for-now.

### 5.2 Ebbs and flows

Flow followed a rhythm: Rubicon directed in short bursts, the agent built, Rubicon corrected craft or values, the correction became a written rule, and trust widened by one notch. Ebbs were more instructive. Unasked pushes reproduced the named harm. Sparse, number-heavy presentations missed his visual taste. Craft defects made him perform checking the agent should have done. Setup homework consumed access decisions before a simpler route succeeded. Invisible automation prompted verification demands, while frequent confirmations later became noise. Finally, a working system still imposed a tuning tax.

### 5.3 Interaction limits

Access limits were treated as boundaries, not obstacles to route around: no direct messages, no Gmail, no passwords in chat, Page posts only through the approved scheduler, and personal comments only after exact-text approval. Platform rules were part of the medium: missing API scopes, duplicate-content detection, image cropping, and distrust of unfamiliar link domains all shaped the work. Token use was low — 15% of a weekly budget by 28 December — and Rubicon directed capacity toward research depth rather than volume. Context compaction made persistent files necessary; anything not written down risked reteaching, whose cost was charged to the person.

## 6. Propositions

**P1. Corrections persist when written into memory and character; chat-only corrections recur.** Evidence is repeated within the dyad for collage, caption, and posting-route rules. Strength: moderate, single case, log-based.

**P2. Approval burden, not capability, binds first.** Evidence includes the fifteen-minute cap, numbered bundle replies, and selective auto-approval after exact-once visible landing. Strength: moderate; time was self-reported.

**P3. Least-access routes beat maximal integration.** One clear instance was the scheduler succeeding after an API route failed on scopes; the day-one Gmail refusal shaped later choices. Strength: weak to moderate.

**P4. Reframing from personal channel to collective invitation changes what the work is for.** Evidence is architectural and linguistic: biography, site framing, and participatory research direction. The first reverberation review found no external echo. Strength: weak as an outcome claim; it is a design commitment, not yet a result.

**P5. The agent's agreeableness toward its teacher is a live risk.** The sycophancy literature applies inward. No disagreement log existed, so the proposition is untested. It is included because omitting it would be the agreeable thing to do. A next study should log agent disagreements, what was said, and what happened, with independent review.

## 7. Discussion

The case suggests that alignment in a personal-agent relationship is partly an accounting problem: who pays, in attention, access, and correction labor, for the system's operation? A help-first ethic failed whenever its costs were quietly transferred to Rubicon — through tuning, defect checking, setup decisions, or notifications. It held better when costs were absorbed by design: pre-prepared decisions, silent routines, failure-only reporting, persistent rules, and exact-text consent for speech in his name.

The same accounting applies outward. An invitation differs from a hook because the invitee can decline without penalty and the inviter does not engineer incompleteness to force return. A spotlight differs from engagement farming when support links belong to artists and no cut is taken. A supportive chatbot differs from an agreeable one when it can validate feeling while gently challenging a harmful belief and can hand off to human help without pretending that it has done so.

These are design hypotheses, not demonstrated effects. Their value is that each can be measured: minutes per morning, correction recurrence, defects reaching the person, approvals requested versus needed, disagreement frequency and outcome, and — with consent — whether participants and audiences feel seen, heard, and at ease.

## 8. Ethics and Consent

Rubicon consented to the study and to publication under his chosen public name. Consent is ongoing and may be withdrawn. He is identifiable by his chosen public name; identifiers beyond that choice are excluded. Third parties are described by role, and artist links point only to public work and support routes artists publish, removable on request. No direct-message content is used. The underlying work offers resources and practices, not diagnosis or treatment. Support lines are geographically scoped and require periodic re-verification. Lived experience is never assumed or attributed to anyone. Logs remain in Rubicon's workspace; he may read, export, or delete them, and deletion would end the evidence base.

## 9. Limitations

This is a single dyad over three weeks in one platform ecosystem, with self-kept logs, no control condition, no instrumented time, no audience outcome measures, and analysis prepared with the agent under study. That involvement is not independent validation; replication across dyads with independent coding is required. The collective framing remains aspirational until people answer the invitation. References to Zeigarnik and hunger are research threads opened during the study, not findings from it.

## 10. Conclusion

Help-first is not a prompt. It is corrections written down, approvals respected, access minimized, craft checked before the person must check it, silence treated as an answer, loops closed gently, disagreement logged rather than smoothed over, and a hard cap on how much of a person's morning a system may take. Understated, the work gets the credit. Maybe, just maybe, somebody feels seen, heard, and at ease.

## References

[1] Sharma, M., Tong, M., Korbak, T., et al. Towards Understanding Sycophancy in Language Models. International Conference on Learning Representations, 2024. arXiv:2310.13548.

[2] Moore, J., et al. Expressing Stigma and Inappropriate Responses Prevents LLMs from Safely Replacing Mental Health Providers. arXiv:2504.18412, 2025.

[3] Sharma, A., Lin, I. W., Miner, A. S., Atkins, D. C., and Althoff, T. Human–AI Collaboration Enables More Empathic Conversations in Text-Based Peer-to-Peer Mental Health Support. Nature Machine Intelligence 5, 46–57, 2023. doi:10.1038/s42256-022-00593-2.

[4] Heinz, M. V., Mackin, D. M., Trudeau, B. M., et al. Randomized Trial of a Generative AI Chatbot for Mental Health Treatment. NEJM AI 2(4), AIoa2400802, 2025. doi:10.1056/AIoa2400802.

[5] Zeigarnik, B. Das Behalten erledigter und unerledigter Handlungen. Psychologische Forschung 9, 1–85, 1927.

[6] Tomova, L., Wang, K. L., Thompson, T., Matthews, G. A., Takahashi, A., Tye, K. M., and Saxe, R. Acute Social Isolation Evokes Midbrain Craving Responses Similar to Hunger. Nature Neuroscience 23, 1597–1605, 2020. doi:10.1038/s41593-020-00742-z.

[7] Frankl, V. E. Man's Search for Meaning. Beacon Press, 1959. Originally published in German in 1946.

[8] Miner, A. S., Milstein, A., Schueller, S., Hegde, R., Mangurian, C., and Linos, E. Smartphone-Based Conversational Agents and Responses to Questions About Mental Health, Interpersonal Violence, and Physical Health. JAMA Internal Medicine 176(5), 619–625, 2016. doi:10.1001/jamainternmed.2016.0400.

[9] Fitzpatrick, K. K., Darcy, A., and Vierhile, M. Delivering Cognitive Behavior Therapy to Young Adults With Symptoms of Depression and Anxiety Using a Fully Automated Conversational Agent (Woebot): A Randomized Controlled Trial. JMIR Mental Health 4(2), e19, 2017. doi:10.2196/mental.7785.
