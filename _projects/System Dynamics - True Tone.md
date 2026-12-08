---
layout: project
title: "System Dynamics: True Tone"
description: Two-channel LTI state-space modeling, open-loop asymmetric filtering, and closed-loop PI control of smartphone auto-brightness and True Tone display dynamics in MATLAB.
image: /assets/images/true-tone-system-dynamics.svg
imagealt: Block diagram of ambient light sensing, display control, and white-point response
---

[PDF of Project]({{ '/assets/Copy%20of%20MAE%203260%20Final%20Group%20Work_True%20Tone.pdf' | relative_url }})

## Project Overview

This project models and analyzes the dynamic response of smartphone auto-brightness and **True Tone** color-temperature adaptation (**MAE 3260: System Dynamics**, completed in collaboration with Teddy Rauchway). Smartphones use ambient light sensors to continuously adjust display luminance and white point as surrounding lighting changes; mapping raw sensor readings directly to the screen would cause distracting flicker when walking past streetlights or brief shadows. We formulate the smoothing filters as a two-channel linear state-space system and transfer function matrix in MATLAB, then evaluate open-loop symmetric vs. asymmetric time-domain filtering alongside frequency-domain attenuation and closed-loop PI disturbance rejection.

### Team Roles & Core Concepts

| Team Member | Primary Responsibilities | Portfolio |
| :--- | :--- | :--- |
| **Junayed Ridwan** | Co-developed the shared state-space and transfer function model; led open-loop time-domain step response, symmetric time-constant tradeoff sweep, and piecewise-linear asymmetric filter (`ode45`) analysis in MATLAB. | This Page |
| **Teddy Rauchway** | Co-developed the shared state-space and transfer function model; led frequency-domain Bode analysis and closed-loop PI feedback control & disturbance-rejection design in MATLAB. | [Teddy's Portfolio](https://trauchway.github.io/mae-autobrightness-fowt.html) |

- **MAE 3260 Concepts Applied:** First-order vector ODE and state-space modeling, transfer function derivation and pole analysis, parameter estimation, open-loop step and pulse response, frequency response and Bode plots, and closed-loop PI control with disturbance rejection.

---

## Shared System Model

### System Architecture & Key Assumptions

An ambient light sensor measures surrounding brightness and color temperature, passes both signals through a low-pass smoothing filter to reject high-frequency noise, and maps the filtered states to screen settings via a diagonal gain matrix:

$$\text{Ambient Lighting} \longrightarrow \text{Light Sensor} \longrightarrow \text{Low-Pass Filter} \longrightarrow \text{Gain Matrix} \longrightarrow \text{Screen Settings}$$

To form an analytical baseline, the following modeling assumptions are applied:

- Brightness and color temperature are controlled independently (decoupled channels).
- Both sensor channels share the same baseline filter time constant, $\tau$.
- Filtered sensor measurements map linearly to screen settings, and display hardware responds instantaneously relative to filter dynamics.
- The system operates within physical display limits without saturation.
- The baseline model is open-loop with no output feedback (feedback is introduced in the closed-loop PI extension).

### State-Space Formulation & Transfer Function Matrix

Define the ambient input vector $u(t)$, filtered state vector $x(t)$, screen output vector $y(t)$, and diagonal gain matrix $K$ (subscripts $a$, $f$, and $s$ denote ambient, filtered, and screen values):

$$u(t) = \begin{bmatrix} B_a(t) \\ T_a(t) \end{bmatrix}, \quad x(t) = \begin{bmatrix} B_f(t) \\ T_f(t) \end{bmatrix}, \quad y(t) = \begin{bmatrix} B_s(t) \\ T_s(t) \end{bmatrix}, \quad K = \begin{bmatrix} k_B & 0 \\ 0 & k_T \end{bmatrix}$$

The smoothing filter is governed by the decoupled first-order vector ODE:

$$\tau \dot{x}(t) + x(t) = u(t) \quad \Longleftrightarrow \quad \begin{cases} \tau \dot{B}_f(t) + B_f(t) = B_a(t) \\ \tau \dot{T}_f(t) + T_f(t) = T_a(t) \end{cases}$$

Writing this in standard LTI state-space form ($\dot{x} = Ax + Bu$, $y = Cx + Du$) gives:

$$A = \begin{bmatrix} -\frac{1}{\tau} & 0 \\ 0 & -\frac{1}{\tau} \end{bmatrix}, \quad B = \begin{bmatrix} \frac{1}{\tau} & 0 \\ 0 & \frac{1}{\tau} \end{bmatrix}, \quad C = \begin{bmatrix} k_B & 0 \\ 0 & k_T \end{bmatrix}, \quad D = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}$$

Taking the Laplace transform with zero initial conditions ($x(0) = 0$) yields the open-loop transfer function matrix and characteristic equation:

$$G(s) = \begin{bmatrix} \dfrac{k_B}{\tau s + 1} & 0 \\[8pt] 0 & \dfrac{k_T}{\tau s + 1} \end{bmatrix}, \qquad \det(sI - A) = \left(s + \frac{1}{\tau}\right)^2 = 0 \implies p_1 = p_2 = -\frac{1}{\tau}$$

Because both repeated poles are real and strictly in the left half-plane for any $\tau > 0$, the open-loop system is asymptotically stable with zero natural oscillation.

### Nominal System Parameters

| Parameter | Description | Proposed Value |
| :--- | :--- | :--- |
| **Filter Time Constant ($\tau$)** | First-order smoothing time constant | $2.0\text{ s}$ |
| **Brightness Gain ($k_B$)** | Mapping from ambient lux to screen brightness | $0.08\text{ \%/lux}$ |
| **Color Temperature Gain ($k_T$)** | Mapping from ambient shift to screen white-point shift | $0.8\text{ K/K}$ |
| **Ambient Inputs ($B_a$, $T_a$)** | Ambient brightness (lux) and color deviation from $6500\text{ K}$ | Variable |
| **Screen Outputs ($B_s$, $T_s$)** | Screen brightness ($0\text{–}100\%$) and color deviation from $6500\text{ K}$ | Variable |

Substituting the nominal parameters gives:

$$G(s) = \begin{bmatrix} \dfrac{0.08}{2s + 1} & 0 \\[8pt] 0 & \dfrac{0.8}{2s + 1} \end{bmatrix}, \qquad p_1 = p_2 = \mathbf{-0.5\text{ s}^{-1}}, \qquad t_{\text{settling}} \approx 4\tau = \mathbf{8.0\text{ s}}$$

---

## Open-Loop Time-Domain & Asymmetric Filter Analysis (Junayed Ridwan)

### 1. Baseline Step Response (Indoor to Outdoor)

Using the nominal parameters ($\tau = 2.0\text{ s}$, $k_B = 0.08\text{ \%/lux}$, $k_T = 0.8\text{ K/K}$), a clean step from a dim indoor environment ($B_a = 150\text{ lux}$, $\Delta T_a = -2000\text{ K}$ relative to $6500\text{ K}$) to bright outdoor shade ($B_a = 1000\text{ lux}$, $\Delta T_a = 0\text{ K}$) was simulated at $t = 1\text{ s}$ in MATLAB.

- **Brightness Response:** Rises smoothly from $12\%$ to $80\%$, completing $63.2\%$ of the transition after $\tau = 2.0\text{ s}$ and settling within $2\%$ at $4\tau \approx 8.0\text{ s}$.
- **True Tone Response:** Shifts from $-1600\text{ K}$ to $0\text{ K}$ with identical first-order dynamics.
- **Overshoot:** $\mathbf{0.0\%}$ on both channels due to the repeated real negative poles—essential so the display never flashes brighter than its target.

<!-- Uncomment and update filename once you save your MATLAB plot to assets/images/
<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/true-tone-fig1-step-response.png' | relative_url }}" alt="Open-loop step response of screen brightness and True Tone color shift" style="max-width:100%;height:auto;" />
  <figcaption>Figure 1 - Open-loop step response of screen brightness B_s(t) and True Tone color shift Delta T_s(t) for the baseline filter (tau = 2.0 s).</figcaption>
</figure>
-->

### 2. Symmetric Time-Constant Tradeoff Study

To test disturbance rejection under realistic conditions, a $35\text{ s}$ ambient brightness profile was simulated: stepping outdoors at $t = 2\text{ s}$ ($150 \rightarrow 1000\text{ lux}$), passing through a brief $1.5\text{ s}$ shadow from $t = 14\text{ s}$ to $15.5\text{ s}$ ($250\text{ lux}$), and returning indoors at $t = 22\text{ s}$ ($150\text{ lux}$). Three symmetric time constants were compared:

- **Fast ($\tau = 0.5\text{ s}$):** Settles outdoors in $2.0\text{ s}$, but drops $\mathbf{57.0}$ percentage points (down to $23\%$) during the $1.5\text{ s}$ shadow, producing visible flicker.
- **Baseline ($\tau = 2.0\text{ s}$):** Reduces the shadow dip to $\mathbf{31.7}$ percentage points, but requires $8.0\text{ s}$ to settle in sunlight.
- **Slow ($\tau = 5.0\text{ s}$):** Limits the dip to $\mathbf{20.1}$ percentage points, but takes $20.0\text{ s}$ to settle and never reaches $80\%$ before the shadow arrives at $t = 14\text{ s}$.

<!-- Uncomment and update filename once you save your MATLAB plot to assets/images/
<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/true-tone-fig2-symmetric-sweep.png' | relative_url }}" alt="Comparison of symmetric filter time constants on step speed vs shadow flicker" style="max-width:100%;height:auto;" />
  <figcaption>Figure 2 - Comparison of symmetric filter time constants (tau = 0.5 s, 2.0 s, and 5.0 s) during an outdoor step, a 1.5 s shadow disturbance, and a return indoors.</figcaption>
</figure>
-->

### 3. Asymmetric Filter Analysis ($\tau_{\text{up}}$ vs. $\tau_{\text{down}}$)

Human eyes adapt to bright light far faster than to darkness. To mirror human perception and overcome the symmetric filter tradeoff, a piecewise-linear asymmetric filter was implemented in MATLAB and integrated numerically with `ode45`:

$$\tau(t) = \begin{cases} \tau_{\text{up}} = 0.5\text{ s}, & \text{if } B_a(t) \ge B_f(t) \quad (\text{brightening}) \\ \tau_{\text{down}} = 4.5\text{ s}, & \text{if } B_a(t) < B_f(t) \quad (\text{dimming}) \end{cases}$$

The asymmetric filter reaches $80\%$ brightness in $\mathbf{2.0\text{ s}}$ outdoors (four times faster than the baseline), limits the shadow dip to $\mathbf{17.0}$ percentage points (nearly half the baseline's flicker), recovers immediately after the shadow passes, and provides a gradual $18.0\text{ s}$ dimming transition when returning indoors at $t = 22\text{ s}$.

<!-- Uncomment and update filename once you save your MATLAB plot to assets/images/
<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/true-tone-fig3-asymmetric-filter.png' | relative_url }}" alt="Asymmetric filter response compared against symmetric baseline" style="max-width:100%;height:auto;" />
  <figcaption>Figure 3 - Asymmetric filter response (tau_up = 0.5 s, tau_down = 4.5 s) compared against the symmetric baseline (tau = 2.0 s).</figcaption>
</figure>
-->

### Open-Loop Performance Summary

| Filter Configuration | Brighten $t_s$ (2%) | Dim $t_s$ (2%) | Max Shadow Dip (from 80%) | Overshoot |
| :--- | :--- | :--- | :--- | :--- |
| **Symmetric ($\tau = 0.5\text{ s}$)** | $2.0\text{ s}$ | $2.0\text{ s}$ | $57.0\%$ | $0.0\%$ |
| **Symmetric Baseline ($\tau = 2.0\text{ s}$)** | $8.0\text{ s}$ | $8.0\text{ s}$ | $31.7\%$ | $0.0\%$ |
| **Symmetric ($\tau = 5.0\text{ s}$)** | $20.0\text{ s}$ | $20.0\text{ s}$ | $20.1\%$ | $0.0\%$ |
| **Asymmetric ($\tau_{\text{up}} = 0.5\text{ s}$, $\tau_{\text{down}} = 4.5\text{ s}$)** | **$2.0\text{ s}$** | **$18.0\text{ s}$** | **$17.0\%$** | **$0.0\%$** |

---

## Frequency-Domain & Closed-Loop PI Analysis (Teddy Rauchway)

### 1. Open-Loop Frequency Response

Normalizing the brightness channel by $k_B$ yields the unity-DC-gain plant $P(s) = \frac{1}{\tau s + 1}$, with ambient fluctuations entering as an equivalent disturbance $d = k_B \cdot \Delta B_a$ (in $\%$ brightness). The Bode plot exhibits a corner frequency at $\omega_c = 1/\tau = 0.5\text{ rad/s}$ and rolls off at $-20\text{ dB/decade}$:

- **Mains Flicker ($120\text{ Hz}$):** Attenuated by $\mathbf{63.6\text{ dB}}$ at $\tau = 2.0\text{ s}$.
- **Walking Flicker ($1\text{ Hz}$):** Attenuated by $\mathbf{22.0\text{ dB}}$.
- **Passing Shadow ($1.5\text{ s} \approx 0.33\text{ Hz}$):** Attenuated by only $\mathbf{12.7\text{ dB}}$, allowing roughly $23\%$ of the disturbance through to the display.

<!-- Uncomment and update filename once you save your MATLAB plot to assets/images/
<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/true-tone-fig4-open-loop-bode.png' | relative_url }}" alt="Open-loop Bode magnitude and phase plot for tau = 0.5, 2.0, and 5.0 s" style="max-width:100%;height:auto;" />
  <figcaption>Figure 4 - Open-loop Bode magnitude and phase of P(s) = 1/(tau*s + 1) for tau = 0.5 s, 2.0 s, and 5.0 s.</figcaption>
</figure>
-->

### 2. Closed-Loop PI Controller Design & Disturbance Rejection

Measured brightness is fed back through a PI controller $C(s) = K_p + \frac{K_i}{s}$ tuned via pole-zero cancellation ($K_i / K_p = 1/\tau$), giving loop transfer function $L(s) = \frac{K_p}{\tau s}$ and closed-loop reference response $T(s) = \frac{1}{(\tau / K_p)s + 1}$. Setting $K_p = 4$ and $K_i = 2\text{ s}^{-1}$ places the closed-loop pole at $-2\text{ s}^{-1}$ with a $\mathbf{90^\circ}$ phase margin at $2.0\text{ rad/s}$ and infinite gain margin.

- **Reference Step ($0 \rightarrow 80\%$):** PI control settles in $\mathbf{1.96\text{ s}}$ with $0.0\%$ overshoot and $0.00$ steady-state error (roughly $4\times$ faster than open-loop), whereas P-only control ($K_p = 4$) settles at $64\%$ (a $16.0$-point / $20\%$ steady-state error).
- **Sustained Disturbance ($-60\%$, $1000 \rightarrow 250\text{ lux}$):** P-only control leaves a $12.0$-point steady-state error, while the PI integrator eliminates it completely (with a $\sim 5\text{ s}$ recovery tail governed by the cancelled plant pole at $-0.5\text{ s}^{-1}$).
- **Shadow Pulse ($1.5\text{ s}$):** Brightness dip drops from $31.7$ points (open-loop) to $11.7$ points (P-only) and $\mathbf{9.4}$ points (PI), compared with $17.0$ points for the open-loop asymmetric filter. Above $10\text{ rad/s}$, $|Y/D|$ retains $-20\text{ dB/decade}$ roll-off while the integrator drives low-frequency disturbance gain toward $-\infty\text{ dB}$ (peaking near $-14\text{ dB}$ around $1\text{ rad/s}$).

<!-- Uncomment and update filenames once you save your MATLAB plots to assets/images/
<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/true-tone-fig5-closed-loop-step.png' | relative_url }}" alt="Closed-loop reference step and step-disturbance rejection for open-loop, P-only, and PI control" style="max-width:100%;height:auto;" />
  <figcaption>Figure 5 - Closed-loop reference step (left) and -60% step-disturbance rejection (right) for open-loop, P-only, and PI control.</figcaption>
  <img src="{{ '/assets/images/true-tone-fig6-disturbance-bode.png' | relative_url }}" alt="Disturbance-to-output magnitude Bode plot for open-loop, P-only, and PI control" style="max-width:100%;height:auto;margin-top:1rem;" />
  <figcaption>Figure 6 - Disturbance-to-output magnitude |Y/D| showing low-frequency integral rejection and high-frequency -20 dB/decade roll-off.</figcaption>
</figure>
-->

---

## Engineering Reflection: Control Architecture Tradeoffs

| Architecture | Brighten Speed ($t_s$) | $1.5\text{ s}$ Shadow Dip | Steady-State Error | Implementation Complexity |
| :--- | :--- | :--- | :--- | :--- |
| **Open-Loop Symmetric ($\tau = 2.0\text{ s}$)** | $8.0\text{ s}$ | $31.7\%$ | $0.0\%$ (tracks target) | Minimal (single first-order filter) |
| **Open-Loop Asymmetric ($\tau_{\text{up}} = 0.5\text{ s}$, $\tau_{\text{down}} = 4.5\text{ s}$)** | $2.0\text{ s}$ | $17.0\%$ | $0.0\%$ (tracks target) | Low (software conditional, no added sensors) |
| **Closed-Loop PI ($K_p = 4$, $K_i = 2\text{ s}^{-1}$)** | $1.96\text{ s}$ | $9.4\%$ | $0.0\%$ | Higher (requires display output feedback loop) |

- **Practical Takeaway:** Switching to asymmetric open-loop time constants resolves the symmetric speed-vs.-flicker tradeoff purely in software with zero added hardware complexity, matching a $0.5\text{ s}$ filter when brightening while outperforming a $5.0\text{ s}$ symmetric filter through brief shadows. Adding closed-loop PI feedback further cuts the shadow dip nearly in half ($9.4\%$ vs. $17.0\%$) while preserving high-frequency attenuation.
- **Model Limitations:** The baseline model uses engineering parameter estimates rather than measured smartphone sensor curves and neglects physical display saturation ($0\text{–}100\%$ brightness clamping), nonlinear human luminance perception (Weber–Fechner/gamma scaling), and hysteresis deadbands used in production devices.