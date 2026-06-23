# Accepted Technical Phrases

Do not over-correct standard wireless communication wording. These phrases are not AI tells when they are used accurately.

## Equation and derivation language

Keep:

- "where \(x\) denotes ..."
- "where \(k \in K\)"
- "by substituting (7) into (8)"
- "solving the KKT conditions yields ..."
- "the closed-form solution is given by ..."
- "the upper bound" and "the lower bound"
- "without loss of generality"
- "subject to the transmit power constraint"
- "under perfect/imperfect/statistical CSI"
- "the problem is nonconvex due to ..."

Avoid mechanical replacements. In technical derivations, "where", "yield", "via", "obtain", "derive", and "given by" are often correct.

## Standard wireless terminology

Keep terms consistent with the paper:

- base station, access point, transmitter, receiver
- user equipment, user, terminal, device
- channel state information, CSI
- signal-to-noise ratio, SNR
- signal-to-interference-plus-noise ratio, SINR
- bit error rate, BER
- block error rate, BLER
- outage probability
- spectral efficiency, energy efficiency, sum rate
- beamforming, precoding, combining
- channel estimation, pilot overhead
- path loss, shadowing, small-scale fading
- Rician, Rayleigh, Nakagami-m
- line-of-sight, non-line-of-sight, LoS, NLoS
- mmWave, THz, sub-6 GHz
- massive MIMO, cell-free massive MIMO
- RIS, RHS, IRS, intelligent reflecting surface
- ISAC, SWIPT, NOMA, OFDM, OMA, UAV, IoT, URLLC

Do not vary acronyms for elegance. If the manuscript uses RIS, keep RIS. Do not alternate RIS, IRS, reflecting surface, and intelligent surface unless the paper defines these distinctions.

## Acceptable academic connectives

Keep connectives when they express real logic:

- however, whereas, although, nevertheless
- therefore, thus, hence, consequently
- furthermore, moreover, in addition
- specifically, in particular
- as a result, as expected
- in contrast, by contrast

Do not delete them in a cleanup pass. If one sounds repetitive, replace it with a connective from the same logical relation or restructure the sentence.

## Valid claim-strength words

These are acceptable when supported:

- "optimal" when global optimality is proved
- "near-optimal" when benchmarked against an optimum or tight bound
- "low-complexity" when complexity is analyzed or compared
- "robust" when the uncertainty model or stress condition is stated
- "scalable" when complexity, runtime, or system-size behavior is shown
- "significant" when it means statistically significant or is backed by a stated quantitative difference
- "novel" when the novelty is explicit and defensible

If support is missing, do not remove the whole sentence automatically. Replace the unsupported label with the actual method or result.

## Section-specific expectations

Abstract:
State the problem, method, and result. Avoid field-level hype and broad 6G promises.

Introduction:
Keep motivation, but connect it to concrete technical gaps: CSI overhead, blockage, nonconvex optimization, pilot contamination, hardware impairments, latency, reliability, or interference.

Related work:
Preserve distinctions among prior methods. Avoid flattening all studies into "existing works".

System model:
Prioritize notation consistency and unambiguous assumptions.

Problem formulation:
Preserve objectives and constraints exactly.

Algorithm:
State what is optimized or updated at each step. Do not upgrade a heuristic into an optimal method.

Simulation:
Report baselines, parameters, and metrics. Avoid "extensive simulations" unless followed by what was tested.

Conclusion:
Summarize technical findings and limitations. Avoid "paves the way", "future landscape", and "promising direction" unless made specific.
