---
layout: page
title: Vision-Guided Robotic Assembly and Optical Alignment
description: An xArm7 places optical components for a Michelson interferometer in simulation and on a physical optical table.
img: assets/img/robot-optics-card.jpg
img_alt: Side-by-side views of the simulated xArm7 and the physical arm placing optical mounts
demo_url: /projects/robot-optics/#assembly-replay
demo_label: Simulation
code_url: https://github.com/AIDROL/robot-arm-control/
experience_role: Robot-Arm Simulation & Control, AIDROL
experience_period: 2026 - Present
importance: 2
category: research
---

<figure id="sim-to-real" style="scroll-margin-top: 5rem">
  <img class="w-100 rounded" width="1080" height="720" style="height: auto" src="{{ '/assets/img/robot-optics-card.jpg' | relative_url }}" alt="An xArm7 places a beam splitter in Isaac Sim on the left and moves a marked optical mount on the bench on the right.">
  <figcaption class="caption">Component placement in Isaac Sim (left) and on the optical table (right). The two runs use different placement orders.</figcaption>
</figure>

In this AIDROL project, I transferred the pick-and-place task from simulation to the optical table. The arm grasps each mount, moves it into position and releases it. The alignment results below come from simulation.

<h2 id="assembly-replay">Assembly and mirror alignment in simulation</h2>

<figure>
  <video class="w-100 rounded" style="aspect-ratio: 16/9" controls playsinline preload="none" aria-label="Simulated xArm7 assembly and detector-guided alignment with two fixed FAT units" poster="{{ '/assets/img/robot-optics-fixed-fat.jpg' | relative_url }}">
    <source src="{{ '/assets/video/xarm7-fixed-fat-michelson.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption class="caption">November 29, 2026 · 37.6 seconds · Assembly at 5× speed, alignment at 1× speed</figcaption>
</figure>

In Isaac Sim 5.1, the xArm7 places two lenses, a pinhole, a beam splitter and a mirror. Once the arm parks, a fixed fine alignment tool (FAT) on each mirror mount adjusts yaw and pitch using simulated detector feedback. The replay includes overhead ArUco detections, the wrist RGB-D view and a close-up of the beam splitter.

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

These measurements describe one simulated run. Physical placement accuracy and fringe visibility require separate measurements on the optical table. [Workflow, replay commands, and acceptance checks](https://github.com/AIDROL/robot-arm-control#run-and-replay-the-latest-workflow)

## Perception and manipulation

- **Image-derived localization.** The overhead camera detects ArUco markers, and the wrist RGB-D camera refines the grasp pose.
- **Cartesian control.** The robot uses online Jacobian-based control for approach, grasp, transport, placement, and retreat.
- **Contact-aware handling.** The Isaac backend uses native PhysX contacts, frictional grasps, support-settling checks, and placement-error diagnostics. The MuJoCo backend shares geometry, perception, and optics interfaces.

## Earlier mobile FAT experiments

The earlier workflow used a tool the arm picked up to engage and turn a mirror mount's adjusters. [November 18 replay]({{ '/assets/video/xarm7-michelson.mp4' | relative_url }}) · [November 3 validation report](https://github.com/AIDROL/robot-arm-control/blob/main/docs/isaac-michelson-validation-2026-11-03.md)
