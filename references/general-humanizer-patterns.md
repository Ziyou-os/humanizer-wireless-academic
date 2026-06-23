# General Humanizer Patterns for Academic Use

Use this reference to catch general AI-writing habits that also appear in academic manuscripts. Apply these patterns conservatively: a formal style, correct grammar, or a single common transition word is not enough to justify a rewrite.

## Voice calibration

If the user provides a sample of their own writing, infer:

- typical sentence length and rhythm
- preferred transition style
- level of formality
- tolerance for parenthetical explanations
- how directly they state contributions and limitations

Match those habits within an academic register. Do not add jokes, first-person opinions, or casual phrasing to a manuscript unless the user asks for a less formal style.

## Rewrite loop

For long sections, use a two-pass process:

1. Produce a clean draft that preserves meaning and technical detail.
2. Ask internally what still sounds obviously AI-generated.
3. Revise again to remove remaining tells without changing claims.

The final output should contain the polished rewrite, not the internal audit, unless the user asks for diagnosis.

## General patterns to remove

### Inflated significance

Watch for claims that an ordinary technical point "marks a pivotal moment", "plays a crucial role", "stands as a testament", or "reflects the broader landscape".

Before:
> This development marks a pivotal moment in the evolution of wireless communication.

After:
> This development reduces pilot overhead in the considered channel-estimation setting.

### Superficial present-participle tails

Watch for sentence endings built on "highlighting", "underscoring", "showcasing", "reflecting", "ensuring", "fostering", or "contributing to".

Before:
> The scheme improves throughput, highlighting its potential for next-generation systems.

After:
> The scheme improves throughput in the tested SNR range.

### Promotional language

Remove advertisement-like words: groundbreaking, powerful, vibrant, profound, remarkable, stunning, must-have, cutting-edge, and seamless when they do not name a measurable property.

Before:
> The proposed architecture offers a powerful and seamless solution.

After:
> The proposed architecture reduces signaling overhead by exchanging only local CSI.

### Vague attributions

Replace "experts believe", "researchers argue", "industry reports suggest", and "several studies show" with a cited source, a specific claim, or nothing.

Before:
> Experts believe that RIS will play a crucial role in 6G systems.

After:
> Prior RIS studies have considered coverage improvement, channel estimation, and joint beamforming design.

### Copula avoidance

Prefer direct verbs when ornate alternatives add no meaning.

Before:
> The proposed method serves as an efficient solution for user scheduling.

After:
> The proposed method schedules users with lower computational complexity.

Before:
> The base station features a large antenna array.

After:
> The base station has a large antenna array.

### Negative parallelisms

Rewrite "not only X but also Y" and "it is not just X, it is Y" when they are rhetorical rather than logical.

Before:
> RIS is not only a passive surface but also a transformative enabler of intelligent propagation.

After:
> RIS adjusts the propagation environment through passive reflecting elements.

### Rule-of-three padding

Remove forced three-item lists when the items overlap or serve only rhythm.

Before:
> The algorithm improves reliability, efficiency, and performance.

After:
> The algorithm reduces outage probability and improves energy efficiency.

### Synonym cycling

Repeat the defined technical term instead of rotating synonyms. Consistency is clearer than elegant variation.

Before:
> The user receives the signal. The terminal decodes the stream. The device then reports CSI.

After:
> The user receives the signal, decodes the stream, and reports CSI.

### False ranges

Avoid "from X to Y" when the items are not endpoints on a meaningful scale.

Before:
> The framework addresses challenges from channel estimation to beamforming and resource allocation.

After:
> The framework addresses channel estimation, beamforming, and resource allocation.

### Passive voice and subjectless fragments

Keep passive voice when the actor is unknown, irrelevant, or conventional in academic writing. Rewrite only when the sentence hides an important actor or becomes fragmentary.

Before:
> No additional pilot symbols are required.

After:
> The proposed estimator does not require additional pilot symbols.

### Filler and hedging

Tighten common fillers:

- "in order to" -> "to"
- "due to the fact that" -> "because"
- "at this point in time" -> "now" or omit
- "has the ability to" -> "can"
- "it is important to note that" -> omit or state the point directly
- "could potentially possibly" -> "may"

### Generic conclusions

Replace broad upbeat endings with findings, limits, or next steps.

Before:
> In conclusion, the future looks bright as this work paves the way for intelligent 6G communication.

After:
> The results suggest that joint beamforming and phase-shift optimization can improve energy efficiency under the considered CSI model. Future work should test the method under mobility and hardware impairments.

### Chatbot artifacts

Remove assistant-like wrappers from manuscript text:

- "Of course"
- "Here is an overview"
- "I hope this helps"
- "Let me know if you would like me to expand"
- "Would you like examples?"
- "Let's dive in"
- "Here's what you need to know"

### Manufactured drama and aphorisms

Avoid sequences of punchy fragments or aphorism formulas that sound profound but do not add technical content.

Before:
> Interference is the enemy of reliability. Coordination is the language of trust. Optimization is the bridge.

After:
> Interference reduces reliability, so the scheduler coordinates transmissions across users.

## False positives

Do not flag these on their own:

- polished grammar
- formal academic vocabulary
- a single common transition word
- passive voice used to foreground the method or result
- repeated use of a defined technical term
- one short sentence for emphasis
- unsourced claims in a draft that the user is still developing
- hyphenated technical compounds such as "cell-free", "near-field", "multi-user", and "low-complexity"

Look for clusters of patterns before rewriting aggressively.
