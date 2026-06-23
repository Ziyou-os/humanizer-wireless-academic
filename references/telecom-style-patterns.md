# Telecom Style Patterns

Use these patterns when humanizing academic text in wireless communications, telecommunications, signal processing, and networking.

## 1. 5G/6G hype inflation

Watch for: revolutionary, transformative, pivotal, paradigm-shifting, next-generation landscape, seamless connectivity, ubiquitous intelligence, unprecedented opportunities, future-proof, unlocks the full potential.

Problem: The sentence inflates the field rather than describing the paper's technical problem.

Before:
> Reconfigurable intelligent surfaces represent a pivotal technology in the evolving landscape of 6G wireless networks, unlocking unprecedented opportunities for seamless connectivity.

After:
> Reconfigurable intelligent surfaces can improve coverage by adjusting the phase shifts of passive reflecting elements, particularly when the direct link is blocked or weak.

## 2. Vague performance claims

Watch for: improves performance, enhances efficiency, boosts reliability, achieves superior results, optimizes the network, demonstrates effectiveness.

Fix: Name the metric, baseline, scenario, or condition.

Before:
> The proposed algorithm significantly improves system performance compared with existing methods.

After:
> In the simulated urban microcell scenario, the proposed algorithm achieved a higher average sum rate than the zero-forcing and random phase shift baselines.

If the input gives numbers, preserve them:

Before:
> The proposed beamforming scheme significantly improves spectral efficiency by 18%.

After:
> The proposed beamforming scheme increased spectral efficiency by 18% relative to the baseline.

## 3. Unsupported novelty and priority claims

Watch for: novel, first, pioneering, state-of-the-art, cutting-edge, comprehensive framework.

Fix: Replace with the concrete contribution unless the priority claim is supported.

Before:
> This paper proposes a novel framework for RIS-assisted NOMA networks.

After:
> This paper formulates a joint power allocation and RIS phase shift design problem for an RIS-assisted NOMA downlink.

## 4. Generic framework language

Watch for: framework, architecture, paradigm, solution, approach when they replace the actual method.

Fix: Use the technical noun: algorithm, estimator, precoder, beamformer, scheduler, channel model, optimization problem, protocol, detector.

Before:
> The framework optimizes the communication process in a holistic manner.

After:
> The algorithm jointly optimizes the transmit beamformer and RIS phase shifts under a total power constraint.

## 5. Superficial "-ing" tails

Watch for: highlighting, underscoring, showcasing, demonstrating, enabling, paving the way, reflecting, contributing to.

Problem: These clauses often add a vague interpretation after a concrete result.

Before:
> The proposed method reduces outage probability, highlighting its potential for reliable 6G communications.

After:
> The proposed method reduces outage probability under the considered Nakagami-m fading model.

## 6. Promotional adjectives

Watch for: remarkable, impressive, powerful, robust, efficient, scalable, flexible, seamless, groundbreaking.

Fix: Keep the adjective only if the text states the evidence. Otherwise replace it with the result.

Before:
> The algorithm provides a robust and efficient solution for large-scale networks.

After:
> The algorithm converged within 25 iterations in the largest simulated network and maintained feasibility under the tested CSI error levels.

## 7. Over-condensed acronym stacks

Watch for stacked compounds such as:

- RIS-assisted NOMA-enabled ISAC networks
- UAV-aided mmWave massive MIMO systems
- SWIPT-enabled cell-free massive MIMO IoT networks

Fix: Expand once when readability suffers. Keep standard compound terms when they are clear.

Before:
> We study an RIS-assisted NOMA-enabled ISAC system.

After:
> We study an ISAC system in which an RIS assists a NOMA downlink.

## 8. Elegant variation of technical terms

Problem: AI often varies technical nouns for style, but engineering papers need consistent terminology.

Do not rotate among: user, terminal, device, node, receiver, and client unless they mean different entities in the system model.

Do not rotate among: BS, access point, transmitter, and base station unless the paper defines them separately.

Before:
> Each user receives a data stream from the base station. The terminal then decodes the signal, while the device reports CSI to the transmitter.

After:
> Each user receives a data stream from the base station. The user then decodes the signal and reports CSI to the base station.

## 9. Equation-to-text drift

Problem: A rewrite may accidentally change a technical claim.

Check these carefully:

- maximize vs. minimize
- upper bound vs. lower bound
- convex vs. nonconvex
- optimal vs. suboptimal vs. heuristic
- perfect CSI vs. imperfect CSI
- instantaneous CSI vs. statistical CSI
- centralized vs. distributed
- offline vs. online
- simulation-only vs. analytically proved

Before:
> The problem is solved optimally using an iterative algorithm.

After:
> The nonconvex problem is handled using an iterative algorithm.

Use "optimally" only if the text proves global optimality.

## 10. Simulation vagueness

Watch for: extensive simulations, comprehensive experiments, validate superiority, verify effectiveness.

Fix: Identify what was simulated and what was compared.

Before:
> Extensive simulations validate the superiority of the proposed scheme.

After:
> Simulations compare the proposed scheme with random phase shifts, zero-forcing beamforming, and equal power allocation.

If results are given:

After:
> Simulations show that the proposed scheme reduces outage probability by 12% compared with random phase shifts at 20 dBm transmit power.

## 11. Complexity and scalability overclaims

Watch for: low-complexity, scalable, real-time, lightweight.

Fix: State the complexity order, iteration count, runtime, or system size if available.

Before:
> The proposed low-complexity algorithm is suitable for large-scale deployment.

After:
> The proposed algorithm has per-iteration complexity \(O(KM^2)\), where \(K\) is the number of users and \(M\) is the number of reflecting elements.

## 12. Causal overclaiming

Watch for: guarantees, ensures, eliminates, enables, solves, revolutionizes.

Fix: Match the claim strength to the evidence.

Before:
> The RIS guarantees reliable communication in blocked environments.

After:
> In the simulated blocked-link scenario, the RIS-assisted design improved the received signal power relative to the no-RIS baseline.

## 13. Machine-learning generic claims

Watch for: leverages AI, intelligent, data-driven, smart, learns complex patterns, unlocks insights.

Fix: Name the model, input, output, training data, or objective.

Before:
> The proposed intelligent model leverages deep learning to optimize the wireless network.

After:
> The neural network maps the estimated channel matrix to a beamforming vector and is trained to maximize the predicted sum rate.

## 14. Results without conditions

Problem: Wireless results depend on channel, topology, mobility, SNR, power, bandwidth, and CSI assumptions.

Fix: Attach claims to conditions when the input provides them.

Before:
> The proposed method outperforms conventional schemes.

After:
> Under the Rician channel model and the considered user distribution, the proposed method achieved higher energy efficiency than equal power allocation.

## 15. Decorative intensifiers

Watch for: significantly, substantially, remarkably, dramatically, notably, critically, fundamentally.

Keep them only when they convey statistical or quantitative meaning.

Before:
> The proposed scheme dramatically reduces pilot overhead.

After:
> The proposed scheme reduces pilot overhead from 64 pilots to 24 pilots per coherence block.
