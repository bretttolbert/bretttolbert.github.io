---
layout: post
title:  "A crystal pyramid holder night light"
date:   2026-12-31 00:00:00 -0600
categories: dev
---

# A crystal pyramid holder night light

After making my [crystal holder night light]({% post_url 2026-12-26-crystal-holder-night-light %}), I made another holder, this time for a 3-inch glass pyramid paperweight. The [crystal pyramid holder night light](https://github.com/bretttolbert/scad-misc-projects/tree/main/projects/crystal-holders/crystal-pyramid-holder-night-light) uses a 3D-printed base to shine light up through the pyramid.

![Illuminated crystal pyramid in its holder](https://raw.githubusercontent.com/bretttolbert/scad-misc-projects/main/projects/crystal-holders/crystal-pyramid-holder-night-light/img/assembled-1.jpg)

## Room to experiment

This holder has room for a solderless breadboard, so it can also double as an educational STEM toy. The breadboard provides a place to experiment with LEDs and the light-sensing circuit without soldering the components together.

The holder has openings for a power cord, rocker switch, and photoresistor. It also includes a rotating cover for the photoresistor: swing the cover over the sensor when you want the light to stay on, or rotate it away to let the sensor detect the surrounding light.

## Printing the holder

The OpenSCAD project includes the holder, a removable bottom plate, and the photoresistor cover. A grid of holes in the top of the holder lets light reach the pyramid. The default model is sized for a pyramid with a 90 mm square base, so check the fit and adjust the dimensions for your own paperweight before printing.

![Pyramid holder parts layout](https://raw.githubusercontent.com/bretttolbert/scad-misc-projects/main/projects/crystal-holders/crystal-pyramid-holder-night-light/screenshots/layout.png)

The [project repository](https://github.com/bretttolbert/scad-misc-projects/tree/main/projects/crystal-holders/crystal-pyramid-holder-night-light) has the OpenSCAD source, build photos, and instructions. It requires OpenSCAD and [BOSL2](https://github.com/BelfrySCAD/BOSL2).
