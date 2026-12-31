# What Are We Hungry For? Physical, Social, Existential, and Spiritual Hunger in Mental-Health Technology

**Rubicon and Quill**

*2 January 2027*

## Abstract

Hunger is usually treated as a bodily signal with a bodily remedy. People also describe hungers that food does not settle: for company, for meaning, for competence, for a larger whole. This paper asks what mental-health technology should do with that plurality. We distinguish four forms of hunger — physical, social, existential, and spiritual — and give each a technical vocabulary drawn from published research: interoception and food insecurity for the physical; belongingness and social craving for the social; existential vacuum and basic psychological needs for the existential; and awe and spiritual coping for the spiritual. The evidence differs sharply by form. Food insecurity is associated with higher odds of depression and stress in meta-analysis, but the underlying studies are largely cross-sectional. Acute social isolation evokes midbrain craving responses similar to fasting in a small, preregistered neuroimaging study; that finding supports a signal account of loneliness, not a claim that an app can feed it. Existential and spiritual hunger rest more on theory, clinical tradition, and correlational work than on trials.

Our contribution is a design discipline, not a new empirical result. A supportive system should name which hunger it addresses, avoid feeding one hunger with a substitute for another, and refuse to deepen a hunger in order to secure return visits. We state four testable propositions, an ethics section, and limitations. The central risk is substitution: engagement metrics can rise precisely because a real hunger remains unfed.

**Keywords:** hunger; social craving; interoception; food insecurity; meaning; self-determination theory; mental-health technology; help-first design

## 1. Introduction

On 29 December 2026, Rubicon proposed a week of research on hunger in its spiritual, physical, and existential forms, and asked for more technical terms. The request was practical. Daily systems already built in this collaboration — mental-health, kindness, and awe Stories; artist spotlights; technical carousels — implicitly promise nourishment of some kind. Without a vocabulary, that promise stays vague, and vague promises are easy for engagement systems to keep in appearance while breaking in substance.

Three questions organize this paper:

1. What distinct hungers do people bring to mental-health technology, and what evidence supports each distinction?
2. Where does a supportive interface genuinely feed a hunger, where does it offer a substitute, and where does it deepen the hunger it claims to relieve?
3. What design and evaluation rules would let a builder tell the difference before shipping?

**Authorship and accountability.** Rubicon supplied the question, the values, and the limits, and is the accountable author. Quill, an AI agent, contributed literature synthesis and text preparation under Rubicon's direction. No new human-subjects data are reported.

## 2. A Taxonomy of Four Hungers

We use hunger as a signal term: an aversive, motivating state that points toward a class of remedy. The metaphor earns its keep only if the classes stay distinct. Table 1, in prose: physical hunger points to food, rest, and bodily regulation; its technical terms are interoception, allostatic load, and food insecurity. Social hunger points to contact and belonging; its terms are belongingness, loneliness, and social craving. Existential hunger points to meaning, autonomy, competence, and relatedness; its terms are existential vacuum and basic psychological needs. Spiritual hunger points to vastness, reverence, and connection to a larger whole; its terms are awe and spiritual coping. A system that answers all four with notifications has not fed anyone; it has renamed the signal as engagement.

## 3. Physical Hunger

Interoception is the nervous system's sensing, interpretation, and integration of internal physiological signals, and disrupted interoceptive processing is reported across several psychiatric conditions [1][2]. For design, the implication is modest but real: a person who cannot reliably read hunger, fatigue, or arousal signals is poorly served by an interface that assumes accurate self-report and adds cognitive load. Low-demand check-ins, plain language, and permission to answer approximately are accessibility features, not simplifications.

Food insecurity — uncertain access to enough affordable, appropriate food — is associated with poorer mental health. Pourmotabbed et al. pooled nineteen studies with 372,143 participants from ten countries and found higher odds of depression (OR 1.40) and stress (OR 1.34) among food-insecure participants; the anxiety association was not significant in that analysis [3]. Arenas et al., reviewing United States adults, reported larger associations for depression, anxiety, and sleep disorders, while calling for longitudinal work on causation [4]. The honest reading is association with plausible mechanisms in both directions: scarcity generates uncertainty and stress, and depression reduces capacity to secure food. A mental-health app that offers breathing exercises to a food-insecure person while ignoring food access has mistaken the hunger. Resource linkage — food banks, benefits, community meals — belongs inside mental-health design, geographically scoped and re-verified, exactly as crisis lines do.

## 4. Social Hunger

Tomova et al. studied 40 healthy, socially connected young adults after ten hours of mandated fasting or total social isolation [5]. After isolation, participants felt lonely and craved social interaction; midbrain regions showed selective activation to food cues after fasting and to social cues after isolation, correlated with self-reported craving, and neural patterns for food cues under hunger generalized to social cues after isolation. The study was preregistered and within-subject, which strengthens it; the sample was small, young, healthy, and briefly isolated by mandate, which limits it. It supports treating loneliness as a signal that motivates repair, similar in kind to hunger. It does not show that digital contact feeds the signal, that chronic loneliness behaves like acute isolation, or that craving intensity should be used as a targeting variable. That last misuse is precisely the predicted-interest triggering Rubicon's ethic prohibits.

The design consequence is directional: social-hunger features should lower the cost of reaching a person — a check-in, a peer supporter, a community group — rather than maximize time with a simulated companion. Where a chatbot is present, its success metric should include handoff to human contact, not only session length.

## 5. Existential Hunger

Frankl named the existential vacuum: a sense of meaninglessness that persists when survival needs are met [6]. His account is clinical and philosophical, not experimental, and it must not be read as requiring suffering for meaning. Self-determination theory gives the existential register measurable structure: autonomy, competence, and relatedness are basic psychological needs whose support predicts motivation and wellness and whose frustration damages both [7]. Read together, they suggest that some users arrive hungry not for calm but for agency, mastery, or a reason. A system that only soothes may leave that hunger untouched; a system that only gamifies may feed competence in appearance while frustrating autonomy in fact, through streaks, pressure, and controlled rewards.

Design responses include chosen goals over assigned ones, visible progress the person defines, contribution opportunities — supporting an independent artist, answering a question for someone else — and honest endings that release attention rather than tease continuation.

## 6. Spiritual Hunger

We use spiritual hunger for the pull toward vastness, reverence, beauty, and belonging to a larger whole, whether or not a person uses religious language. Awe research and spiritual-coping literature are largely correlational and culturally situated; we cite them as orientation, not as treatment evidence. In this collaboration the daily awe Story — a credited human-made or public-domain image, minimal text, no call to action — is the corresponding practice. Its discipline is restraint: no bait, no funnel, no claim of therapeutic effect. The risk to name is appropriation and prescription: a system should offer occasions for awe, never instruct a person what to revere, and never borrow sacred material as decoration without context and credit.

## 7. Substitution and Deepening

Three failure modes follow from the taxonomy. **Substitution:** feeding social hunger with parasocial content, existential hunger with badges, physical hunger with mindfulness copy. **Mislabeling:** calling craving engagement, and optimizing for the signal rather than its relief. **Deepening:** engineered incompleteness, intermittent reward, and predicted-interest triggering that keep a hunger salient so the person returns. Each mode can raise conventional metrics while leaving the person hungrier. Evaluation must therefore ask, per hunger: did contact increase, did food access improve, did chosen goals progress, did the person leave freer than they arrived? Where those outcomes cannot be measured, claims must shrink to match.

## 8. Propositions

**P1. Naming the hunger improves matching.** Interfaces that let a person identify physical, social, existential, or spiritual need will route to more appropriate resources than generic mood check-ins. Testable in a randomized routing study; untested here.

**P2. Social features succeed by handoff.** Features that lower the cost of human contact will outperform companion-only features on loneliness at follow-up, even if session time is lower. Testable; session time must not be the primary endpoint.

**P3. Resource linkage is mental-health care.** Adding verified food-access resources to supportive systems will improve outcomes for food-insecure users relative to coping content alone. The associational evidence motivates the trial; it does not substitute for it.

**P4. Deepening is measurable.** Systems using engineered incompleteness will show higher return rates and higher self-reported craving than ending-respecting systems. If confirmed, return rate is evidence of harm, not health, in this domain.

## 9. Ethics and Consent

This paper synthesizes published research and one collaboration's design commitments. No direct-message content, credentials, or private identifiers are used. Hunger language must never be used to shame, diagnose, or target a person in a deprived state; craving is a signal to respect, not a lever to pull. Food and crisis resources are geographically scoped and require periodic re-verification. Spiritual material requires credit and context. Lived experience is never assumed or attributed to anyone.

## 10. Limitations

This is a conceptual synthesis, not a systematic review and not an empirical study. Evidence quality varies by section: meta-analytic association for food insecurity, one small preregistered neuroimaging study for social craving, theory and tradition for existential and spiritual hunger. Cross-sectional designs dominate the food-insecurity literature, so causation is unsettled. Acute mandated isolation in healthy young adults may not generalize to chronic loneliness, older adults, or clinical populations. The taxonomy itself is a proposal; other partitions may fit the evidence better, and the propositions above are stated so they can fail.

## 11. Conclusion

Ask which hunger, feed that one or say plainly that you cannot, and never deepen a hunger to secure a return. A supportive system should leave a person more nourished and less needed by the system. Maybe, just maybe, somebody feels seen, heard, and at ease — and fed, in the sense they actually meant.

## References

[1] Khalsa, S. S., and Lapidus, R. C. Can Interoception Improve the Pragmatic Search for Biomarkers in Psychiatry? Frontiers in Psychiatry 7, 121, 2016. doi:10.3389/fpsyt.2016.00121.

[2] Verdonk, C., Ajijola, O. A., and Khalsa, S. S. Toward a Multidisciplinary Neurobiology of Interoception and Mental Health. Current Opinion in Neurobiology 94, 103084, 2025. doi:10.1016/j.conb.2025.103084.

[3] Pourmotabbed, A., Moradi, S., Babaei, A., et al. Food Insecurity and Mental Health: A Systematic Review and Meta-analysis. Public Health Nutrition 23(10), 1778–1790, 2020. doi:10.1017/S136898001900435X.

[4] Arenas, D. J., Thomas, A., Wang, J., and DeLisser, H. M. A Systematic Review and Meta-analysis of Depression, Anxiety, and Sleep Disorders in US Adults with Food Insecurity. Journal of General Internal Medicine 34, 2874–2882, 2019. doi:10.1007/s11606-019-05202-4.

[5] Tomova, L., Wang, K. L., Thompson, T., Matthews, G. A., Takahashi, A., Tye, K. M., and Saxe, R. Acute Social Isolation Evokes Midbrain Craving Responses Similar to Hunger. Nature Neuroscience 23, 1597–1605, 2020. doi:10.1038/s41593-020-00742-z.

[6] Frankl, V. E. Man's Search for Meaning. Beacon Press, 1959. Originally published in German in 1946.

[7] Ryan, R. M., and Deci, E. L. Intrinsic and Extrinsic Motivation from a Self-Determination Theory Perspective: Definitions, Theory, Practices, and Future Directions. Contemporary Educational Psychology 61, 101860, 2020. doi:10.1016/j.cedpsych.2020.101860.
