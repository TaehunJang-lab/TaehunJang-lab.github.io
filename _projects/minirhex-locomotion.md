---
layout: page
title: MiniRHex Locomotion & Multi-Robot Cooperation
permalink: /projects/minirhex-locomotion/
description: Mechanical design, locomotion simulation, prototyping, and physical cooperation between legged robots.
track: Robotics research
importance: 1
img: /assets/img/minirhex/motor-wiring.jpeg
---

**Biorobotics Lab | Sejong University**

## Overview

This research explores the locomotion and mobility of MiniRHex, a compact six-legged robot. The work combines mechanical design, simulation, physical prototyping, and experimental evaluation, with two closely related research directions.

## Leg design and locomotion

The first direction investigates how C-shaped leg geometry affects locomotion performance and terrain adaptability. Mechanical modeling and simulation are used to compare leg designs and establish a basis for experimental validation.

## Multi-robot cooperation

The ongoing second direction explores how identical legged robots can use on-demand physical interaction to support one another when independent locomotion is difficult. The goal is to investigate whether physical cooperation can improve mobility and recovery in challenging situations.

## Prototyping and experimental evaluation

CAD models, hardware assembly, experimental methods, and approved research results will be added as the work progresses.

### 3D Printing & Fabrication

The chassis and C-shaped legs were prepared in Bambu Studio for additive manufacturing. The sliced build was configured for a Bambu Lab H2S using PLA, a 0.20 mm layer height, and 15% infill.

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/img/minirhex/print-preparation.webp' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/print-preparation.webp' | relative_url }}" alt="MiniRHex chassis and C-shaped legs arranged on the build plate in Bambu Studio" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: 0.5rem;">Build-plate preparation: arranging the chassis and leg components for 3D printing.</figcaption>
</figure>

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/img/minirhex/slicer-preview.webp' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/slicer-preview.webp' | relative_url }}" alt="Sliced MiniRHex chassis and six C-shaped legs with print settings for the Bambu Lab H2S" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: 0.5rem;">Slicing preview: Bambu Lab H2S printing profile and toolpath preparation.</figcaption>
</figure>

### Motor Installation & Wiring

Six DYNAMIXEL actuators were mounted on the 3D-printed chassis and connected to the OpenRB-150 controller as part of hardware integration. The motor ID labels support identification during assembly and subsequent testing.

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/img/minirhex/motor-wiring.jpeg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/minirhex/motor-wiring.jpeg' | relative_url }}" alt="MiniRHex chassis with six numbered DYNAMIXEL motors wired to the OpenRB-150 controller" loading="lazy" style="width: 100%; height: auto; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: 0.5rem;">Motor installation and wiring: six actuators integrated with the controller on the printed chassis.</figcaption>
</figure>

[← Back to projects]({{ '/projects/' | relative_url }})
