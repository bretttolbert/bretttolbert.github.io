---
layout: post
title:  "A crystal holder night light in OpenSCAD"
date:   2026-12-26 00:00:00 -0600
categories: dev
---

# A crystal holder night light in OpenSCAD

I made a [crystal holder night light](https://github.com/bretttolbert/scad-misc-projects/tree/main/projects/crystal-holders/crystal-holder-night-light) that combines a 3D-printed cradle with a light underneath the crystal. The OpenSCAD design includes space for the light and openings for the power cord, rocker switch, and photoresistor.

I used a combination of blue, green, and ultraviolet LEDs. A row of six LEDs backlights the crystal, and a few more illuminate it from underneath.

![Crystal holder night light in operation](https://raw.githubusercontent.com/bretttolbert/scad-misc-projects/main/projects/crystal-holders/crystal-holder-night-light/img/in-operation-1.jpg)

## Holder and plate

The design has two printable parts: the holder, which forms the crystal cradle and light housing, and a removable bottom plate with recessed fastener holes. Openings in the cradle let light from the bottom cavity reach the crystal.

![Crystal holder and bottom plate layout](https://raw.githubusercontent.com/bretttolbert/scad-misc-projects/main/projects/crystal-holders/crystal-holder-night-light/screenshots/layout.png)

The model has a 6 mm power cord opening, a rocker switch opening, and a front opening for a photoresistor. The bottom plate attaches with six M4 screws; the source includes settings for the fasteners and their clearances.

![Assembled night light internals](https://raw.githubusercontent.com/bretttolbert/scad-misc-projects/main/projects/crystal-holders/crystal-holder-night-light/img/assembled-internals.jpg)

## Fitting the crystal

The default crystal outline is an approximation, so it should be adjusted for the crystal being used. The [OpenSCAD source](https://github.com/bretttolbert/scad-misc-projects/blob/main/projects/crystal-holders/crystal-holder-night-light/src/scad/main.scad) includes dimensions and fit settings for the pocket, lip, walls, and light openings.

An SVG trace can also be enabled in the source. Place the trace relative to the source file and provide corresponding centered outline points in millimeters for the mounting and light-hole calculations. Check the crystal fit, hardware dimensions, and clearances before printing the final parts.

![Crystal base trace](https://raw.githubusercontent.com/bretttolbert/scad-misc-projects/main/projects/crystal-holders/crystal-holder-night-light/img/crystal-base-trace.jpg)

## Building the parts

The project requires OpenSCAD and [BOSL2](https://github.com/BelfrySCAD/BOSL2). From the project directory, `make` exports all parts to `out/`; `make out/holder.stl` exports just the holder.

The source can show the holder and plate together with the `"assembly"` layout or separated in the default print layout. The [project on GitHub](https://github.com/bretttolbert/scad-misc-projects/tree/main/projects/crystal-holders/crystal-holder-night-light) also includes part renders, build photos, and a circuit reference.
