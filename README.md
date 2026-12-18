# Object-Following Robot: System Identification and Controller Design

## Overview

This project involves the development and control-system analysis of an object-following mobile robot.

The robot uses an ultrasonic sensor to measure the distance to an object and DC geared motors to control its movement. The system is modelled and analysed using MATLAB and Simulink.

## Hardware Components

- Arduino Uno
- HC-SR04 ultrasonic sensor
- L298N motor driver
- Two DC geared motors
- Robot chassis
- Battery supply

## Technologies Used

- MATLAB
- Simulink
- System Identification Toolbox
- Arduino
- PID Control
- State-Space Modelling

## Project Implementation

### 1. System Identification
Identification of the plant transfer function relating motor PWM input to measured object distance.

### 2. Stability Analysis
Analysis of closed-loop stability and critical gain.

### 3. Controller Design
Design and comparison of:
- Lead compensator
- Lead compensator with integrator
- PID controller using pole placement

### 4. State-Space Modelling
Development of a state-space representation and state-feedback controller.

## Identified Plant Model

G(s) = 0.01082 / (s² + 0.3497s + 0.06104)

Reported model fit: approximately 80%.

## Repository Structure

- `hardware/` – Hardware connections and components
- `matlab/` – MATLAB scripts
- `simulink/` – Simulink models
- `arduino/` – Arduino code
- `results/` – Response plots and comparisons
- `docs/` – Project documentation

## Results

Results should distinguish between simulated model predictions and experimentally measured hardware responses.

## Future Improvements

- Improve model identification accuracy.
- Evaluate controller performance under different operating conditions.
- Explore encoder-based feedback.
- Investigate improved disturbance rejection.
