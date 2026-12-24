---
title: Vision-Based Pick and Place and Hand Teleoperation of an Estun Manipulator
short_title: Estun Pick & Place and Teleoperation
subtitle: An industrial robot that finds cylinders with a camera and inserts them in the right hole, then follows your hand from a webcam.
degree: msc
order: 2
kind: Course project · Robotics Laboratory
role: Developer, team of four
period: 2026
place: Politecnico di Milano
team: with Giuliano Livi, Enrico Castelli, Matteo Giovanelli
cover: /assets/images/projects/robotics-lab-estun/estun-cell.webp
cover_fit: cover
hero_fit: contain   # vertical photo: show it whole on the project page
cover_bg: "#0a0a0a"
summary: Pick and place driven by an industrial camera on an Estun ER4-550, then hand teleoperation from a webcam with MediaPipe, first through the Estun software and then through ROS2 to cut the delay.
tags: [Estun Editor, HIKrobot SCMVS, Python, MediaPipe, ROS2, MoveIt, Docker]
links:
  - label: Course repository
    url: https://github.com/WalterAImade/Robotics_Laboratory
    icon: github
  - label: Estun code
    url: https://github.com/riccardoserraino/Robotic_Manipulator
    icon: github
metrics:
  - value: "6"
    label: tray slots checked by the camera
  - value: "2"
    label: teleoperation modes (gestures, palm position)
  - value: ROS2
    label: version for lower delay
pipeline:
  - title: See
    text: The HIKrobot camera checks the 6 slots and returns, for each one, if a cylinder is there and the angle of its groove.
  - title: Pick and place
    text: The robot picks a cylinder, rotates it by that angle and inserts it into the matching hole, until the tray is empty.
  - title: Track the hand
    text: A normal webcam and MediaPipe find the hands in each frame.
  - title: Teleoperate
    text: Gestures become small jog steps, or the palm position becomes the tool position.
  - title: ROS2
    text: The same teleoperation moved to ROS2 and MoveIt to reduce the delay.
---

## Phase 1: pick and place with vision

The cell has an **Estun ER4-550** industrial robot and a **HIKrobot** industrial camera looking at a tray with six slots. The camera recipe (made in **SCMVS**) answers, for every slot, whether a cylinder is there and the **angle of its groove**. The robot program picks the first cylinder, rotates it by that angle, inserts it into the matching hole, goes back home and asks for a new photo, until the tray is empty.

To test without the real cell, a small Python **fake camera** answers the robot exactly like the real one, so the whole cycle runs on the Estun virtual controller.

## Phase 2: teleoperation with the hands

The robot is driven by a hand in front of a normal webcam, tracked with **MediaPipe**. Two modes:

- **Gestures**: each coded gesture is a small jog step (+X, −Y, wrist joints, gripper open or close).
- **Palm position**: the wrist position sets the tool's x and y, the apparent hand size sets z, a pinch closes the gripper.

{% include video.html src="/assets/images/projects/robotics-lab-estun/hand-teleoperation.mp4" poster="/assets/images/projects/robotics-lab-estun/hand-teleoperation-poster.webp" caption="Hand teleoperation in the lab: the robot follows the hand tracked by the webcam." %}

In both modes the PC runs a TCP server and the robot program connects to it and asks for the next command.

## Moving to ROS2

The last step moved the teleoperation to **ROS2** with **MoveIt**, running in **Docker**, to reduce the delay between the hand and the robot motion and to make a teleoperated pick and place possible.
