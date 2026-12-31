---
layout: page
title: MiniRHex Locomotion & Multi-Robot Cooperation
permalink: /projects/minirhex-locomotion/
description: Research based on CMU's open-source MiniRHex platform, including locomotion simulation, hardware prototyping, and physical cooperation.
track: Robotics research
importance: 1
img: /assets/img/minirhex/body-assembly-02.jpeg
---

**Biorobotics Lab | Sejong University**

## Overview

This research is based on **MiniRHex, an open-source hexapod platform developed by the Robomechanics Lab at Carnegie Mellon University (CMU)**. The current prototype uses CMU's published mechanical design; I have not developed an original robot design at this stage. My work focuses on reproducing and integrating the hardware, conducting locomotion simulations, and preparing experimental research on physical cooperation between robots.

**Original platform:** [CMU MiniRHex project documentation](https://robomechanics.github.io/MiniRHex/) · [Open-source repository](https://github.com/robomechanics/MiniRHex)

## C-leg geometry and locomotion

The first research direction investigates how variations in C-shaped leg geometry affect locomotion performance and terrain adaptability using modeling and simulation. The study builds on the existing MiniRHex platform and provides a basis for future physical experiments.

## Multi-robot cooperation

The ongoing second direction explores how identical legged robots can use on-demand physical interaction to support one another when independent locomotion is difficult. The goal is to investigate whether physical cooperation can improve mobility and recovery in challenging situations.

## Prototyping and experimental evaluation

The physical prototype's mechanical body has been assembled using the published open-source mechanical models. Subsequent system integration, experimental methods, and approved research results will be documented as the work progresses.

### 3D Assembly & Exploded Views

Based on CMU's open-source MiniRHex platform, these 3D visualizations document the planned hardware arrangement and the relationship between mechanical, control, and power components. The illustrations are assembly and integration references, not a validated electrical design or evidence of completed installation or functional testing.

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/img/minirhex/assembly-visualization.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/assembly-visualization.png' | relative_url }}" alt="Interactive 3D assembled MiniRHex representation showing six C-legs, numbered XL330-M077 actuators, an OpenRB-150, planned battery, UBEC, and illustrative wiring" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: 0.5rem;">Assembly view: illustrative arrangement of the mechanical components, controller, power supply, and wiring.</figcaption>
</figure>

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/img/minirhex/exploded-visualization.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/exploded-visualization.png' | relative_url }}" alt="Exploded 3D MiniRHex representation separating the chassis, six motors, six C-shaped legs, controller, battery, and power regulator" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: 0.5rem;">Exploded view: component locations and assembly relationships for the planned hardware configuration.</figcaption>
</figure>

### 3D Printing & Fabrication

The open-source chassis and C-shaped leg models were prepared in Bambu Studio for additive manufacturing. The sliced build was configured for a Bambu Lab H2S using PLA, a 0.20 mm layer height, and 15% infill.

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/img/minirhex/print-preparation.webp' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/print-preparation.webp' | relative_url }}" alt="MiniRHex chassis and C-shaped legs arranged on the build plate in Bambu Studio" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: 0.5rem;">Build-plate preparation: arranging the chassis and leg components for 3D printing.</figcaption>
</figure>

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/img/minirhex/slicer-preview.webp' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/slicer-preview.webp' | relative_url }}" alt="Sliced MiniRHex chassis and six C-shaped legs with print settings for the Bambu Lab H2S" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: 0.5rem;">Slicing preview: Bambu Lab H2S printing profile and toolpath preparation.</figcaption>
</figure>

The physical print was followed by inspection and preparation of the open-source chassis and leg components for assembly.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 240px), 1fr)); gap: 1rem; margin: 1.5rem 0;">
  <figure style="margin: 0;">
    <a href="{{ '/assets/img/minirhex/printer-build-plate.jpg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/printer-build-plate.jpg' | relative_url }}" alt="Printed MiniRHex chassis and curved leg components on the Bambu Lab printer build plate, with loose filament visible" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
    <figcaption style="margin-top: 0.5rem;">Fabrication: chassis and leg parts on the printer build plate before cleanup.</figcaption>
  </figure>
  <figure style="margin: 0;">
    <a href="{{ '/assets/img/minirhex/printed-chassis-and-legs.jpg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/printed-chassis-and-legs.jpg' | relative_url }}" alt="Gray 3D-printed CMU MiniRHex chassis and separate C-shaped legs arranged on a workbench" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
    <figcaption style="margin-top: 0.5rem;">Printed mechanical components laid out for inspection and assembly.</figcaption>
  </figure>
</div>

### Motor Installation & Wiring

Six DYNAMIXEL actuators were mounted on the 3D-printed chassis and connected to the OpenRB-150 controller as part of hardware integration. The motor ID labels support identification during assembly and subsequent testing.

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/img/minirhex/motor-wiring.jpeg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/motor-wiring.jpeg' | relative_url }}" alt="MiniRHex chassis with six numbered DYNAMIXEL motors wired to the OpenRB-150 controller" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: 0.5rem;">Motor installation and wiring: six actuators integrated with the controller on the printed chassis.</figcaption>
</figure>

### Mechanical Body Assembly

The printed chassis, C-shaped legs, and six DYNAMIXEL actuators have been mechanically assembled. The photos document the current hardware configuration before functional locomotion testing.

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/img/minirhex/body-assembly-01.jpeg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/body-assembly-01.jpeg' | relative_url }}" alt="Oblique view of the assembled MiniRHex chassis, C-shaped legs, numbered actuators, wiring, and controller" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: 0.5rem;">Assembled body: printed chassis, leg components, six actuators, and controller integration.</figcaption>
</figure>

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/img/minirhex/body-assembly-02.jpeg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/body-assembly-02.jpeg' | relative_url }}" alt="Landscape view of the MiniRHex body with C-shaped legs, DYNAMIXEL actuators, and bundled wiring" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: 0.5rem;">Completed mechanical body assembly, viewed from the side.</figcaption>
</figure>

## Original platform reference

Barragan, M., Flowers, N., & Johnson, A. M. (2018). *MiniRHex: A Small, Open-source, Fully Programmable Walking Hexapod.* Robotics: Science and Systems Workshop on Design and Control of Small Legged Robots.

[← Back to projects]({{ '/projects/' | relative_url }})
