---
layout: post
title:  "A parametric bolt-handle dexterity trainer"
date:   2026-12-19 00:00:00 -0600
categories: dev
---

# A parametric bolt-handle dexterity trainer

I've added a new [bolt-handle dexterity trainer](https://github.com/bretttolbert/scad-misc-projects/tree/main/projects/bolt-handle/bolt-handle-dexterity-trainer) to my collection of small OpenSCAD projects. It is a parametric set of bolt-handle nuts for practicing gripping and turning a threaded fastener.

![Bolt handle dexterity trainer layout](https://raw.githubusercontent.com/bretttolbert/scad-misc-projects/main/projects/bolt-handle/bolt-handle-dexterity-trainer/screenshots/BoltHandleDexterityTrainer.png)

The layout contains nine combinations of handle length and width. Each piece is labeled with its calculated length and width, making it possible to progress through progressively more difficult grips. Longer handles increase resistance from thread friction, while narrower widths reduce leverage and make turning more difficult.

## Design

The trainer reuses the bolt-handle geometry from the neighboring [bolt-handle](https://github.com/bretttolbert/scad-misc-projects/tree/main/projects/bolt-handle) project. The main model is [`BoltHandleDexterityTrainer.scad`](https://github.com/bretttolbert/scad-misc-projects/blob/main/projects/bolt-handle/bolt-handle-dexterity-trainer/src/scad/BoltHandleDexterityTrainer.scad), and the default bolt is 12 mm in diameter with a 1.75 mm thread pitch.

OpenSCAD controls include:

- Three length sizes and three width sizes
- Length and width increase percentages
- Bolt diameter, pitch, length, and thread clearance
- Trainer spacing and print layout
- Label text, font, size, and depth
- Views for the layout, individual handle pieces, nuts, assembly, section, and bolt reference

The length and width sizing is generated with parametric multipliers, so the model can be adjusted instead of editing nine individual parts by hand.

## Possible uses

The different handle sizes can provide a graded way to practice:

- Thumb-and-forefinger pinching
- Twisting and rotational dexterity
- Fine-motor coordination
- Progressing through increasingly difficult handle sizes

The README suggests that a supervised physical or occupational therapy activity may use the trainer when recommended by a clinician. It is explicitly a practice aid, not a medical device or a substitute for professional therapy guidance.

## Adding resistance

The design can be made more challenging with a compression spring. The README gives a starting-point suggestion of 2.0 mm wire diameter, 18 mm outer diameter, and 100 mm free length, but the spring should be checked against the actual assembly and desired resistance. Beeswax or rosin are also suggested alternatives.

Because this is a 3D-printed adjustable exercise tool, fit, fastener retention, spring loading, and sharp or rough printed edges should all be checked before use.

The complete project includes the OpenSCAD source, screenshot configuration, and rendered layout in [scad-misc-projects](https://github.com/bretttolbert/scad-misc-projects/tree/main/projects/bolt-handle/bolt-handle-dexterity-trainer).
