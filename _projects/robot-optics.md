---
layout: page
title: Vision-Guided Robotic Assembly and Optical Alignment
description: An xArm7 places optical components for a Michelson interferometer in simulation and on a physical optical table.
img: assets/img/robot-optics-card.jpg
img_alt: Side-by-side views of the simulated xArm7 and the physical arm placing optical mounts
demo_url: /projects/robot-optics/#sim-to-real
demo_label: 30 s demo
code_url: https://github.com/AIDROL/robot-arm-control/
experience_role: Robot-Arm Simulation & Control, AIDROL
experience_period: 2026 - Present
importance: 2
category: research
---

<figure id="sim-to-real" style="scroll-margin-top: 5rem">
  <div class="project-demo" style="width: 100%; margin-bottom: .5rem">
    <a class="d-block position-relative" href="https://youtu.be/-IlfDgeP8Co" aria-label="Play the 30-second xArm7 assembly demo on YouTube">
      <img src="{{ '/assets/img/robot-optics-sim-to-real.jpg' | relative_url }}" alt="" width="1280" height="720" class="w-100 h-auto d-block">
      <svg aria-hidden="true" viewBox="0 0 80 56" width="72" height="50" style="position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%)">
        <rect width="80" height="56" rx="14" fill="#e00012"/>
        <path d="M33 15 L55 28 L33 41 Z" fill="white"/>
      </svg>
    </a>
    <template>
      <iframe title="xArm7 placing Michelson interferometer components in simulation and on the optical table"
        src="https://www.youtube-nocookie.com/embed/-IlfDgeP8Co?autoplay=1&amp;playsinline=1&amp;rel=0"
        referrerpolicy="strict-origin-when-cross-origin"
        allow="autoplay; encrypted-media; picture-in-picture; fullscreen" allowfullscreen></iframe>
    </template>
  </div>
  <figcaption class="caption"><a href="https://youtu.be/-IlfDgeP8Co">Watch on YouTube</a> · 30 seconds · Isaac Sim at 5× (left) and hardware at 2× (right). The labels follow the simulation. The physical arm places components in a different order.</figcaption>
</figure>
<script>
  document.querySelector('#sim-to-real .project-demo a').addEventListener('click', function (event) {
    if (event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;
    const player = this.parentElement;
    const frame = player.querySelector('template').content.querySelector('iframe').cloneNode(true);
    event.preventDefault();
    player.replaceChildren(frame);
    frame.focus();
  });
</script>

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
