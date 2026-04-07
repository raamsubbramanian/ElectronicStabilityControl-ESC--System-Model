# Electronic Stability Control (ESC) System using Simulink

## Overview

- This project presents the development of an Electronic Stability Control (ESC) system using MATLAB/Simulink. The model simulates real-world vehicle dynamics and demonstrates how selective wheel braking can stabilize a vehicle during understeer and oversteer conditions.

## Problem Statement

- Vehicles can lose stability during aggressive steering maneuvers due to:

- Understeer (vehicle does not turn enough)
- Oversteer (vehicle turns too much)

- The goal is to design a system that detects these conditions and applies corrective braking to maintain stability.

## System Architecture

- 4-Wheel Vehicle Model
- Slip Angle Estimation
- Tire Force Model
- Yaw Dynamics
- ESC Controller (Stateflow)

## Workflow

- Driver provides steering input
- Vehicle dynamics compute motion
- Slip angles are calculated
- Tire forces are generated
- Desired yaw rate is computed
- Error between desired and actual yaw is calculated
- ESC detects instability
- Selective braking is applied
- Vehicle stabilizes

## Control Strategy

- A rule-based ESC controller is implemented using Stateflow.

- Understeer → brake inner rear wheel
- Oversteer → brake outer front wheel

- Control decisions depend on:

- Yaw rate error
- Steering direction

## Results

- Stable yaw rate tracking
- Reduced yaw error
- Realistic slip angle behavior
- Effective stabilization using selective braking

## Key Insights

- ESC works by modifying tire forces
- Braking specific wheels generates corrective yaw moment
-Closed-loop system ensures stability

## Conclusion

The developed ESC model successfully demonstrates how vehicle stability can be improved using control logic and selective braking. This project reflects real-world ADAS functionality and provides a strong foundation for advanced vehicle control systems.

## Tools
- MATLAB
- Simulink
- Stateflow

## Author
- Ramasubramanian
