---
title: Modelling and Control of a 2-DOF Robot
short_title: 2-DOF Robot Control
subtitle: Identification and trajectory-tracking control of a coupled MIMO robot that draws like a CNC plotter, from PID to MPC.
degree: msc
order: 3
kind: Course project · Control
role: Developer, team of four
period: 2026
place: Politecnico di Milano
team: with Giuliano Livi, Enrico Castelli, Matteo Giovanelli
cover: /assets/images/projects/robot-2dof-control/four-bar-linkage.webp
cover_fit: contain
cover_bg: "#ffffff"
cover_caption: "The Quanser 2-DOF robot: two rotary servo units drive the four-bar linkage, joints A to E, with the end effector at E. Image: Quanser documentation."
summary: Identified the motors and kinematics of a Quanser 2-DOF robot driven through a four-bar linkage, built a simulation model, and compared PID with feedforward, pole placement with observer, LQG with Kalman filter and MPC.
tags: [MATLAB, Simulink, Simscape Multibody, QUARC, System identification, LQG, MPC]
links:
  - label: Repository
    url: https://github.com/WalterAImade/2DOF_Robot_Control
    icon: github
metrics:
  - value: "4"
    label: controllers designed and compared
  - value: 2 ms
    label: control sample time
  - value: MIMO
    label: two motors coupled by the linkage
pipeline:
  - title: Identify
    text: Motor model k/(s(τs+1)) fitted on a multisine, plus friction and input delay.
  - title: Kinematics
    text: Closed-form forward kinematics and Jacobian of the linkage, singularities mapped.
  - title: Simulate
    text: Simscape model from the CAD with a deliberately different motor model.
  - title: Control
    text: PID + feedforward, pole placement + observer, LQG, MPC.
  - title: Real robot
    text: Every controller run on the robot with QUARC and compared on the same paths.
---

## The system

The Quanser **2-DOF Robot** emulates a CNC machine: two rotary servos drive a **four-bar linkage**, and the pen at the end has to follow a path in the plane. The two motors are coupled through the linkage, so it is a **MIMO** system.

{% include figure.html src="/assets/images/projects/robot-2dof-control/cover.svg" caption="Schematic: the linkage drives the pen C along the reference path, compared across the four controllers." %}

## Model first

Each motor was modelled as `G(s) = k / (s(τs + 1))` and its parameters were identified with a periodic **multisine** experiment, with the linkage attached. Coulomb friction and a 3.5 ms input delay were fitted on top. The **forward kinematics and Jacobian** of the linkage were written in closed form, inverse kinematics was solved numerically, and the singularities were mapped to define a safe working area.

A **Simscape Multibody** model built from the CAD, driven by a motor model whose parameters differ on purpose from the ones used in the designs, let us test every controller offline before running it on the real robot.

## Four controllers

- **PID with feedforward** from the inverse kinematics.
- **Pole placement** with a **Luenberger observer**.
- **LQG**: a Kalman filter that also estimates an input disturbance (friction, load, model errors), LQR weights chosen with Bryson's rule, plus feedforward.
- **MPC** on contour and lag error: it weighs the error normal to the path more than the one along it, because only the first one changes the drawing, with a voltage limit of ±6 V.

All of them were run on the robot through **QUARC**, and the runs were saved and compared with the same figures and indices.
