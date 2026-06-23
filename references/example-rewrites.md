# Example Rewrites

Use these examples as style anchors. Preserve the user's technical details when applying the pattern.

## Abstract

Before:
> The rapid evolution of 6G networks has created unprecedented opportunities for seamless and intelligent connectivity. In this paper, we propose a novel RIS-assisted framework that significantly enhances system performance and paves the way for next-generation wireless communication.

After:
> This paper studies an RIS-assisted wireless link in which the RIS phase shifts are optimized jointly with the transmit beamformer. The proposed design improves the average sum rate compare to random phase shifts and fixed beamforming under the considered channel model.

Why:
The revision removes broad 6G hype, replaces "framework" with the actual design variables, and ties the performance claim to metrics and baselines.

## Introduction motivation

Before:
> Massive MIMO is a transformative technology that plays a crucial role in the evolving landscape of wireless communication, offering remarkable improvements across capacity, reliability, and efficiency.

After:
> Massive MIMO increases spatial degrees of freedom by using large antenna arrays at the base station. It improves beamforming at the transmitter and signal detection at the receiver. This allows multiple users to be served on the same time-frequency resource when accurate CSI is available.

Why:
The revision replaces importance claims with the technical mechanism and its condition.

## Contribution statement

Before:
> We make the following groundbreaking contributions. First, a novel and holistic optimization framework is developed for RIS-assisted NOMA. Second, an efficient algorithm is proposed to achieve superior performance.

After:
> The main contributions are as follows. First, we formulate the joint power allocation and RIS phase shift design problem for an RIS-assisted NOMA downlink. Second, we develop an alternating optimization algorithm that updates the power variables and RIS coefficients in separate subproblems.

Why:
The revision removes promotional labels and states what the paper actually contributes.

## Simulation results

Before:
> Extensive simulation results demonstrate that the proposed scheme significantly outperforms existing approaches, highlighting its effectiveness and robustness in practical scenarios.

After:
> Simulation results compare the proposed scheme with equal power allocation, random RIS phase shifts, and zero-forcing beamforming. The proposed scheme achieves the highest sum rate in the tested SNR range and remains feasible under the considered CSI error model.

Why:
The revision names the baselines, metric, operating condition, and robustness condition.

## Derivation sentence

Before:
> By leveraging the KKT conditions, we obtain a powerful closed-form solution that dramatically simplifies the optimization process.

After:
> By applying the KKT conditions, we obtain a closed-form update for the power allocation subproblem.

Why:
The revision keeps the derivation but removes inflated adjectives and vague claims.

## Machine-learning method

Before:
> The proposed intelligent deep learning model learns the intricate patterns of the wireless environment and unlocks efficient beamforming for 6G networks.

After:
> The proposed neural network maps the estimated channel matrix to the beamforming vector. The network is trained with a loss function based on the achievable sum rate.

Why:
The revision states the input, output, and training objective.

## Paragraph cohesion after removing hype

Before:
> RIS has emerged as a pivotal enabler of future wireless systems. It can reconfigure the propagation environment. This capability is important. We therefore propose an optimization algorithm.

Weak after cleanup:
> RIS can reconfigure the propagation environment. We propose an optimization algorithm.

Better:
> RIS can reconfigure the propagation environment by adjusting the phase shifts of passive reflecting elements. To exploit this capability, we formulate a phase-shift optimization problem and solve it using an alternating optimization algorithm.

Why:
The revision keeps the logical bridge between the physical mechanism and the proposed method.

## Avoid changing claim strength

Before:
> The proposed algorithm is shown through simulations to improve energy efficiency under imperfect CSI.

Bad:
> The proposed algorithm optimally improves energy efficiency under imperfect CSI.

Better:
> Simulations show that the proposed algorithm improves energy efficiency under the considered imperfect-CSI model.

Why:
The revision preserves the simulation-based evidence and does not invent optimality.
