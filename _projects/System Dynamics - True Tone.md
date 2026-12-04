---
layout: project
title: "System Dynamics: True Tone"
description: A conceptual dynamic model of an ambient-light-adaptive display white point.
image: /assets/images/true-tone-system-dynamics.svg
imagealt: Block diagram of ambient light sensing, display control, and white-point response
---

This project applies system dynamics to an ambient-light-adaptive display feature such as True Tone. The model follows how a change in surrounding illumination is sensed, translated into a display target, and experienced as a change in screen white point. It focuses on the system's structure and transient behavior rather than claiming access to proprietary implementation details.

## Project Overview

An adaptive display is a chain of interacting components: the environment changes, a sensor estimates the illumination, control logic selects a display setting, and the screen responds. The central system-dynamics question is how quickly and smoothly the screen should adapt when the user moves between lighting conditions.

For this conceptual model, the system boundary runs from the ambient-light input to the display's resulting white point. Ambient color and intensity are inputs; the sensor estimate and commanded display setting are internal signals; the visible display white point is the output.

<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/true-tone-system-dynamics.svg' | relative_url }}" alt="Block diagram showing ambient illumination passing through a sensor, control mapping, and display response" style="max-width:100%;height:auto;" />
  <figcaption>Figure 1 — Simplified signal path for ambient-responsive display adaptation.</figcaption>
</figure>

## Dynamic Model

The sensor is represented as a first-order response to a changing ambient condition:

$$
\tau_s \frac{dx_s}{dt} + x_s = x_a
$$

Here, $x_a$ is a normalized measure of the ambient condition, $x_s$ is the sensor's filtered estimate, and $\tau_s$ represents sensor and filtering delay. This is a general model of lag; it does not specify a particular device's sensor calibration.

The controller maps the sensor estimate to a desired display setting:

$$
r = f(x_s, L_a)
$$

where $r$ is the commanded white-point adjustment and $L_a$ represents ambient brightness. The function $f$ stands for the system's calibration and control logic. Keeping it as a mapping makes the model useful without assuming the exact algorithm or response curve.

The screen itself can also be approximated as a first-order element:

$$
\tau_d \frac{dx_d}{dt} + x_d = K_d r
$$

In this expression, $x_d$ is the display's resulting adjustment, $\tau_d$ is its response time, and $K_d$ is the effective gain. Together, the two stages predict that a sudden environmental change produces a gradual display response rather than an instantaneous one.

## Step-Response Interpretation

A step change in ambient illumination is a useful test input because it makes lag and overshoot easier to reason about. A very short response time may make adaptation noticeable or distracting, while an overly slow response can leave the display mismatched to the environment. The controller therefore has to balance tracking speed with visual stability.

Useful measures for comparing candidate models include:

- **Settling time:** how long the display takes to approach its new target.
- **Overshoot:** whether the display passes the target before settling.
- **Steady-state error:** the remaining difference between the target and final response.
- **Smoothness:** whether small sensor fluctuations produce visible display changes.

These are analysis criteria for the conceptual model, not measured performance claims about a commercial product.

## Assumptions and Limitations

The model uses lumped first-order sensor and display dynamics and treats the controller as a mapping from sensed conditions to a target. It does not model a specific sensor, calibration table, color gamut, user preference, or proprietary software behavior. A validated device-level model would require measured input-output data under controlled lighting.

## Reflection

This example shows how system dynamics can make an everyday feature easier to analyze. Separating sensing, decision-making, and display response reveals where delay enters the system and gives a clear framework for comparing responsiveness against stability. The same modeling approach can be extended with measured data, nonlinear limits, or user-adjustable settings.
