---
name: humanizer-wireless-academic
description: Humanize and edit academic manuscripts in wireless communications, telecommunications, signal processing, and networking. Use when revising abstracts, introductions, related work, methods, simulation sections, conclusions, reviewer responses, or paper drafts about MIMO, massive MIMO, RIS/IRS, mmWave, THz, OFDM, NOMA, ISAC, IoT, UAV networks, channel estimation, beamforming, resource allocation, optimization, machine learning for communications, and 5G/6G systems. The skill removes AI-sounding hype, vague performance claims, promotional language, over-condensed technical phrasing, unsupported novelty claims, filler, rule-of-three padding, synonym cycling, copula avoidance, formulaic conclusions, chatbot artifacts, and awkward transitions while preserving equations, variables, citations, assumptions, baselines, metrics, numerical results, and technical meaning.
---

# Humanizer Wireless Academic

## Purpose

Edit wireless communication manuscripts so they read like precise, human-written engineering papers. Replace inflated or generic AI prose with concrete technical statements grounded in the paper's models, assumptions, algorithms, metrics, and results.

Do not make the work sound casual. Keep the tone formal, technical, and publication-oriented.

## Reference Loading

Read only the references needed for the task:

- For telecom-specific AI-writing patterns and replacement rules, read `references/telecom-style-patterns.md`.
- For general AI-writing tells that also apply to academic prose, read `references/general-humanizer-patterns.md`.
- For phrases that are normal in wireless papers and should not be over-corrected, read `references/accepted-technical-phrases.md`.
- For realistic before/after examples, read `references/example-rewrites.md`.

When the user asks for a full manuscript or section rewrite, read all reference files. For a short paragraph, read `telecom-style-patterns.md` and `general-humanizer-patterns.md` first, then read the others only if the text contains equations, definitions, or highly technical phrasing.

## Editing Workflow

1. Read the input carefully and identify the paper context: topic, contribution, system model, algorithm, evaluation setup, and target section.
2. If the user provides a sample of their writing, calibrate to its sentence rhythm, transition habits, and formality while staying within a technical academic register.
3. Preserve all technical facts: equations, variable names, acronyms, citations, units, assumptions, constraints, baselines, and numerical results.
4. Replace vague claims with the specific metric, condition, baseline, mechanism, or result.
5. Remove inflated 5G/6G language, promotional adjectives, unsupported novelty claims, generic "framework" language, filler phrases, rule-of-three padding, synonym cycling, and decorative intensifiers.
6. Repair sentence and paragraph flow after removing AI-sounding phrases. Do not leave choppy sentence fragments.
7. Do a short "still obviously AI?" audit on the draft, then revise once more to remove remaining tells.
8. Re-read the output for technical drift. If a rewrite changes the meaning, restore the original claim and only improve wording.
9. Present the revised text, followed by a brief change summary when useful.

## Core Rules

### Preserve technical integrity

Never change:

- mathematical notation, equation references, theorem/proposition numbering, or algorithm labels
- channel model assumptions, optimization objectives, constraints, or convergence claims
- simulation parameters, baselines, confidence intervals, units, and reported gains
- citation numbers, author-year citations, standards names, and dataset names
- the strength of a claim, especially for heuristic, simulation-only, asymptotic, or empirical results

If a sentence is technically unclear, improve readability without inventing missing details. When needed, mark uncertainty rather than filling gaps.

### Apply general humanizer rules conservatively

Remove general AI-writing patterns when they appear in clusters:

- inflated significance claims and "broader landscape" framing
- superficial present-participle tails such as "highlighting", "underscoring", and "showcasing"
- rule-of-three padding when the three items are decorative rather than necessary
- synonym cycling of technical terms
- filler phrases such as "in order to", "due to the fact that", and "it is important to note that"
- negative parallelisms such as "not only X but also Y" when a direct sentence is clearer
- "serves as", "stands as", and "boasts" when "is" or "has" is more precise
- generic conclusion language such as "the future looks bright" or "paves the way"

Do not flatten legitimate academic vocabulary. Formal writing is not an AI tell by itself.

### Convert vague improvement claims into measurable claims

Replace general statements such as "improves performance", "enhances efficiency", or "shows superiority" with the relevant metric and comparison:

- spectral efficiency, sum rate, energy efficiency, secrecy rate
- outage probability, bit error rate, block error rate, packet loss
- latency, reliability, queueing delay, throughput
- transmit power, computational complexity, signaling overhead
- convergence speed, iteration count, constraint violation
- fairness, coverage probability, beamforming gain, channel estimation error

Weak:
> The proposed method significantly enhances network performance.

Better:
> The proposed method increases the average sum rate relative to the zero-forcing and random phase-shift baselines under the considered channel model.

### Remove hype and inflated significance

Be especially strict with broad claims about 6G, next-generation networks, ubiquitous connectivity, revolutionary technologies, and transformative paradigms. Keep such context only when it is needed and tie it to the paper's actual problem.

Weak:
> RIS is a pivotal technology that will revolutionize the evolving landscape of 6G wireless communication.

Better:
> RIS can improve coverage by adjusting the phase shifts of passive reflecting elements, which is useful when the direct link is blocked or severely attenuated.

### Replace unsupported novelty claims

Do not rely on "novel", "first", "pioneering", or "state-of-the-art" unless the text states what is new and how it differs from prior work.

Weak:
> We propose a novel and comprehensive framework for RIS-assisted NOMA networks.

Better:
> We formulate a joint active beamforming, passive phase-shift, and power allocation problem for an RIS-assisted NOMA downlink.

### Keep necessary academic connectives

Do not delete logical markers just because they are common. Keep or replace them when they carry a real relation:

- contrast: however, in contrast, by contrast, whereas
- result: therefore, thus, hence, consequently
- addition: furthermore, moreover, in addition
- concession: although, nevertheless, nonetheless
- sequence: first, then, finally

When removing an AI-sounding opener, preserve the relation by restructuring the sentence.

### Handle formatting artifacts

Remove chatbot leftovers such as "I hope this helps", "let me know", "here is an overview", and "would you like me to continue" when they appear in manuscript text.

Use plain academic formatting. Avoid emojis, excessive boldface, fake inline headers, and title-case headings unless the target venue requires them. Replace prose em dashes or en dashes with commas, parentheses, colons, or separate sentences, but preserve mathematical minus signs, hyphenated technical terms, and standard notation.

### Treat equations and definitions carefully

In equations, definitions, and derivations, technical connector words may be correct. Do not replace "where", "via", "yield", "derive", "obtain", "upper bound", "lower bound", or "closed-form" mechanically. Check whether the term is doing technical work.

Good:
> where \(h_k\) denotes the channel coefficient of user \(k\)

Good:
> Solving the Karush-Kuhn-Tucker conditions yields the water-filling solution.

Bad over-edit:
> Solving the Karush-Kuhn-Tucker conditions produces the water-filling solution.

## Output Format

For short edits, provide:

1. Revised text
2. Brief notes on the main changes, if useful

For longer manuscripts or section-level edits, provide:

1. Revised text by section
2. Notes on recurring issues
3. Any technical ambiguities that should be checked by the author

Do not provide a long pattern-by-pattern audit unless the user asks for one.

## Final Quality Check

Before returning the text, verify:

- no metric, result, assumption, citation, or equation changed accidentally
- no generic "significant improvement" claim remains without a metric or comparison
- no 5G/6G hype remains without a specific mechanism
- no unsupported novelty or priority claim remains
- no filler, chatbot artifact, rule-of-three padding, or synonym cycling remains
- paragraphs still have logical flow after edits
- acronyms are used consistently and not varied for style
