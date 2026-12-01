---
layout: page
title: Vision-Guided Robotic Assembly and Optical Alignment
description: An xArm7 assembles a Michelson interferometer, then two fixed fine alignment tools tune its mirrors using detector feedback in simulation.
img: assets/img/robot-optics-fixed-fat.jpg
img_alt: Isaac Sim replay of the assembled Michelson interferometer and its detector feedback
demo_url: /projects/robot-optics/#assembly-replay
code_url: https://github.com/AIDROL/robot-arm-control/
experience_role: Robot-Arm Simulation & Control, AIDROL
experience_period: 2026 - Present
importance: 2
category: research
---

In this AIDROL project, an xArm7 builds a Michelson interferometer from five optical components. After the arm parks, a fixed fine alignment tool (FAT) on each mirror mount adjusts the mirror's yaw and pitch using simulated detector feedback. The project uses MuJoCo for manipulation experiments and Isaac Sim 5.1 for the full assembly and alignment run below.

<h2 id="assembly-replay">Assembly and alignment replay</h2>

<figure>
  <video class="w-100 rounded" controls playsinline preload="metadata" aria-label="Simulated xArm7 assembly and detector-guided alignment with two fixed FAT units" poster="{{ '/assets/img/robot-optics-fixed-fat.jpg' | relative_url }}">
    <source src="{{ '/assets/video/xarm7-fixed-fat-michelson.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption class="caption">November 29, 2026 · 37.6 seconds · Assembly at 5× speed, alignment at 1× speed</figcaption>
</figure>

The replay follows the run from an empty work area through all five placements and the final detector measurement. It shows the overhead ArUco detections, wrist RGB-D view, splitter close-up, and detector feedback during alignment.

## Closed-loop mirror alignment

The layout uses two AMM-1B mirror assemblies with integrated FAT motors and an MBS1455-A cube splitter mounted on a PR-1S base, PH-75A holder, and OP-75 rod. The optical model uses an ideal 50:50 splitter power ratio and a simulated source wavelength of 632.8 nm.

Each FAT drives two angular axes. The controller estimates spot centering and relative fringe slope from simulated detector images. In the recorded run, two capture moves and four axis probes preceded two feedback corrections. An eight-phase detector scan measures fringe visibility before and after alignment.

| November 29 simulation | Result |
| --- | --- |
| Components placed | 5 of 5, maximum planar error 0.83 mm |
| Unintended contacts | 0 |
| Fringe visibility after assembly | 0.00016% |
| Fringe visibility after the first feedback correction | 98.22% |
| Final fringe visibility | 100% on both 768 × 768 and 1024 × 1024 grids, at the model's reporting ceiling |

{% include figure.liquid path="assets/img/robot-optics-fixed-fat-phase-scan.png" alt="Simulated detector images and phase scans before and after fixed FAT alignment" zoomable=true caption="Recorded detector measurements before and after closed-loop alignment." %}

These results come from one simulated run. The physical system still requires camera calibration, motor characterization, and detector validation. [Workflow, replay commands, and acceptance checks](https://github.com/AIDROL/robot-arm-control#run-and-replay-the-latest-workflow)

## Perception and manipulation

- **Image-derived localization.** The overhead camera detects ArUco markers, and the wrist RGB-D camera refines the grasp pose.
- **Cartesian control.** The robot uses online Jacobian-based control for approach, grasp, transport, placement, and retreat.
- **Contact-aware handling.** The Isaac backend uses native PhysX contacts, frictional grasps, support-settling checks, and placement-error diagnostics. The MuJoCo backend shares geometry, perception, and optics interfaces.

## Earlier mobile FAT experiments

The earlier workflow used a tool the arm picked up to engage and turn a mirror mount's adjusters. [November 18 replay]({{ '/assets/video/xarm7-michelson.mp4' | relative_url }}) · [November 3 validation report](https://github.com/AIDROL/robot-arm-control/blob/main/docs/isaac-michelson-validation-2026-11-03.md)
