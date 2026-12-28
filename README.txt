# Hybrid Sigmoid-Blended Control for an Inverted Pendulum

## Objective
This project investigates a hybrid control architecture for a cart-pole (inverted pendulum) system aimed at reducing the mechanical shock caused by abrupt controller transitions.

In standard swing-up-to-balance implementations, transitioning from an energy-based swing-up law to a stabilizing Linear Quadratic Regulator (LQR) relies on a hard switch. This discrete handoff introduces a sudden discontinuity in the control input, producing high instantaneous jerk, actuator stress, and structural vibration.

To achieve a smoother transition, a sigmoid blending function was implemented to continuously interpolate control authority between the swing-up controller and the LQR along an S-shaped curve. The primary design objective was actuation smoothness and mechanical longevity.

## Findings and Observations
The hybrid controller successfully stabilized the pendulum, but it introduced an overly conservative convergence pattern—termed **"diffident behavior"**—exposing a pronounced trade-off between transition smoothness and closed-loop responsiveness.

### 1. Extended Settling Time (Creeping Response)
Because the sigmoid function keeps the system inside the intermediate blending zone for too long, effective LQR authority remains attenuated throughout part of the stabilization phase. As a result, the cart converges slowly toward the target position:
* **Hard switching (baseline):** 9 s settling time
* **Sigmoid blending:** 30 s settling time

### 2. Steady-State Error (Stiction Sensitivity)
With reduced corrective gain during the final stage of settling, the controller struggles to overcome residual static friction and system damping. In testing, the cart reached within **0.0025 m** of the target position but converged very slowly over an extended tail to close the remaining offset.

### 3. Smoothness vs. Speed Trade-off
These results illustrate a standard trade-off in hybrid control design:
* **Advantage (smoothness):** Eliminates abrupt switching discontinuities, significantly attenuates mechanical jerk, and maintains steady upright regulation with minimal jitter.
* **Cost (responsiveness):** Increases settling time by more than a factor of three and introduces sluggish, creeping cart dynamics.

## Conclusion
Continuous sigmoid blending protects the actuator and smooths the handoff from swing-up to stabilization, but an overly gradual transition heavily penalizes settling performance. When fast response is the priority, hard switching (or a steeper transition curve) is preferable; when smooth actuation and reduced mechanical stress take precedence, prolonged settling is the primary trade-off.

> *Note: Mathematical formulations, blending parameters, and comparative plots will be added in a subsequent update.*
