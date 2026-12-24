---
title: Autonomous Highway Overtaking
short_title: Autonomous Overtaking
subtitle: A car that overtakes slower vehicles on the highway by itself, built up from adaptive cruise control and lane keeping in ROS2.
degree: msc
order: 6
status: ongoing
kind: Ongoing project · Autonomous driving
role: Developer
period: 2026 – present
place: Politecnico di Milano
cover: /assets/images/projects/autonomous-overtake/cover.svg
cover_fit: contain
cover_bg: "#0a0a0a"
summary: In progress. ROS2 nodes for adaptive cruise control and lane keeping, tested in two simulators (the light WebDriveSim and CARLA), as the base for an autonomous overtaking manoeuvre.
tags: [ROS2, Python, Docker, CARLA, WebDriveSim]
links:
  - label: Repository
    url: https://github.com/riccardoserraino/Autonomous_Overtake
    icon: github
metrics:
  - value: "2"
    label: simulators, light and realistic
  - value: ROS2
    label: nodes running in Docker
pipeline:
  - title: ACC
    text: Keep the set speed, or a safe gap from the car ahead.
  - title: Lane keeping
    text: Steer to stay in the centre of the lane.
  - title: Overtake
    text: Change lane, pass the slower car and come back (in progress).
---

## Goal

Overtake slower vehicles on the highway **autonomously**. The work starts from two basic functions, **adaptive cruise control** (keep the speed, or a safe distance from the car ahead) and **lane keeping** (stay in the lane), and builds the overtaking manoeuvre on top of them.

## Setup

The code is a set of **ROS2** nodes running inside **Docker**, so the only thing to install on the PC is Docker. It is tested in two simulators:

- **WebDriveSim**, light and running in the browser on any PC, for quick tests;
- **CARLA**, realistic and heavier, for the final checks.

This project is still in progress: the page will grow with the results.
