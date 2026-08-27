# FOC-Based-PMSM-Motor-Controller-for-EV-Systems.
FOC-Based PMSM Motor Controller for EV Systems

Overview

This project presents the design and MATLAB/Simulink simulation of a Field Oriented Control (FOC)-based Permanent Magnet Synchronous Motor (PMSM) controller for Electric Vehicle (EV) traction applications.

The controller uses Clarke and Park transformations, cascaded PI controllers, Inverse Park transformation, and Space Vector Pulse Width Modulation (SVPWM) to achieve precise speed regulation, torque control, and stable motor operation.

Key Features

Closed-loop Field Oriented Control (FOC)

Interior Axial Flux PMSM model

Clarke Transformation: abc → αβ

Park Transformation: αβ → dq

Inverse Park Transformation: dq → αβ

Outer speed PI controller

Inner d-axis and q-axis current PI controllers

SVPWM generation

Three-phase 2-level IGBT Voltage Source Inverter

Speed, torque, phase-current, and d-q current analysis

System Architecture

Speed Reference
       ↓
   Speed PI
       ↓
      Iq*
       ↓
  Id/Iq Current PI
       ↓
     Vd*, Vq*
       ↓
   Inverse Park
       ↓
      Vα, Vβ
       ↓
      SVPWM
       ↓
  3-Phase IGBT VSI
       ↓
       PMSM
       ↓
Current & Speed Feedback
       └──────────────→ Closed Loop

Simulation Parameters

Parameter

Value

PMSM Type

Interior Axial Flux PMSM

Pole Pairs

4

Stator Resistance (Rs)

0.02 Ω

d-axis Inductance (Ld)

1.7e-3 H

q-axis Inductance (Lq)

3.2e-3 H

Permanent Magnet Flux (λPM)

0.2 Wb

Rotor Inertia (J)

0.001 kg·m²

Damping Coefficient (B)

0.0004

DC Link Voltage

30 V

Speed Reference

200 RPM

Simulation Time

5 s

Sample Time

50 µs

PWM Technique

SVPWM

Inverter

3-Phase 2-Level IGBT VSI

Id Reference

0 A

Platform

MATLAB/Simulink R2023b

PI Controller Parameters

Controller

Kp

Ki

Function

Speed PI

0.048

0.844

Speed regulation

d-axis Current PI

3.4

40

Flux/current regulation

q-axis Current PI

6.4

40

Torque/current regulation

Control Principle

FOC transforms three-phase motor currents into the rotating d-q reference frame.

Id represents the flux-producing current component.

Iq represents the torque-producing current component.

The speed PI controller generates the Iq* reference.

The baseline controller uses Id* = 0 A below base speed.

Current PI controllers generate Vd* and Vq*.

Inverse Park converts the voltage references to the α-β frame.

SVPWM generates the inverter gate signals.

For the Interior PMSM:

Te = (3p/2) [λPM Iq + (Ld - Lq) Id Iq]

Results Analyzed

The simulation evaluates:

Motor speed response

Electromagnetic torque

Three-phase stator currents (Ia, Ib, Ic)

d-axis current (Id)

q-axis current (Iq)

SVPWM gate signals

The reported simulation demonstrates stable closed-loop operation, balanced three-phase currents, controlled q-axis current, and correct SVPWM switching behavior.

Objectives

Model an Axial Flux Interior PMSM in MATLAB/Simulink.

Implement Clarke, Park, and Inverse Park transformations.

Design cascaded speed and current PI controllers.

Generate SVPWM gate signals for a three-phase inverter.

Analyze speed, torque, phase currents, and d-q currents.

Software

MATLAB

Simulink

Simscape Electrical

MATLAB/Simulink R2023b

Repository Structure

FOC-PMSM-EV/
├── README.md
├── MATLAB/
│   └── PMSM_FOC_simulation_3_1.slx
├── Results/
│   ├── Speed_Response.png
│   ├── Torque_Response.png
│   ├── Phase_Currents.png
│   ├── dq_Currents.png
│   └── SVPWM_Gate_Pulses.png
├── Documentation/
│   └── Project_Report.pdf
└── References/
    └── References.md

Replace the example filenames with the actual files uploaded to your repository.

Team

Akshay Nalage — Simulation and Modeling

Viraj Jadhav — Control System Design

Karan Jadhav — Documentation and Integration

Atharva Sole — Testing and Analysis

Guide: Dr. Saket Yeolekar
Department: Electrical and Electronics Engineering, MIT World Peace University, Pune

Future Scope

Maximum Torque Per Ampere (MTPA) control

Flux weakening for high-speed EV operation

Sensorless rotor-position estimation

Hardware-in-the-Loop (HIL) implementation

Model Predictive Control (MPC)

Hardware implementation using a motor-control DSP

References

[1] M. B. B. Sharifian, T. Herizchi, and K. G. Firouzjah, “Field Oriented Control of Permanent Magnet Synchronous Motor Using Predictive Space Vector Modulation,” Proc. IEEE ISIEA, Kuala Lumpur, Malaysia, 2009.

[2] Unnikrishnan P. C., Delgin Saji, Ashwini M., Georgee Cleetus, and Joshua Andrews Chandy, “Field Oriented Control (FOC) of Permanent Magnet Synchronous Motor (PMSM) Applied in Electric Vehicle (EV),” Manipal Journal of Science and Technology, vol. 9, no. 2, 2024.

[3] D. Fodorean, A. Djerdir, A. Miraoui, and I. A. Viorel, “FOC and DTC Techniques for Controlling a Double Excited Synchronous Machine,” Proc. IEEE IEMDC, 2007.

[4] L. H. Hoang, “Comparison of Field-Oriented Control and Direct Torque Control for Induction Motors,” Proc. IEEE Industry Applications Conference, 1999.

License

This project is intended for academic and educational purposes. Please provide appropriate attribution when reusing project content or results.
