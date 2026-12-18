---
layout: post
title:  "Creating printable SVG labels with Copilot"
date:   2026-12-03 00:00:00 -0600
categories: dev
---

# Creating printable SVG labels with Copilot

I've started using GitHub Copilot in VS Code to create a collection of practical SVG labels for the tools and supplies around my workshop and home.

The results are collected in [svg-labels](https://github.com/bretttolbert/svg-labels), a public repository of printable graphics. The originals are dedicated to the public domain under CC0 1.0, so the labels can be useful to other people as well.

This project began as a way to organize an accumulation of useful things. I was tired of buying duplicate tools and supplies simply because I could not find what I already owned.

## Why SVG

SVG is a good format for labels because it is both vector-based and human-readable. The text and shapes remain sharp at any size, and the XML source can be edited directly in a text editor or by an AI coding assistant.

That made SVG more attractive to me than starting with a raster image editor. I could describe the layout and graphics, then refine the resulting source iteratively. When necessary, Copilot can also trace an existing black-and-white raster graphic into SVG paths.

The result is more convenient than hand-drawing every line, but it avoids the unclear and often blurry quality of AI-generated raster artwork.

## DYMO was too small

I initially used a DYMO label maker, but I found its labels too small and too text-oriented. In a cluttered garage or workshop, a larger graphic label is much easier to spot.

My current process uses full-size glossy sticker paper and a Brother MFC-J1010DW inkjet printer. I open the SVG in GIMP, rasterize it at 300 pixels per inch, and print it at the desired size.

For small items such as O-rings, I use a slightly different technique: I print the label on glossy paper, place it inside a gallon-size Ziploc bag, and tape magnets inside the bag. The labeled bags can then be attached to the railings of metal garage shelving.

## The label collection

The repository currently includes labels for several categories:

- [Metric and imperial tools](https://github.com/bretttolbert/svg-labels/tree/main/MetricImperial): wrench and socket labels for the blue metric toolbox and red imperial toolbox
- [Socket wrenches](https://github.com/bretttolbert/svg-labels/tree/main/SocketWrenches): sockets, torque wrenches, and accessories
- [O-rings](https://github.com/bretttolbert/svg-labels/tree/main/O-Rings): replacement O-rings for gas cans
- [USB cables](https://github.com/bretttolbert/svg-labels/tree/main/USBCables): miscellaneous USB cables
- [Sewing kit](https://github.com/bretttolbert/svg-labels/tree/main/SewingKit): sewing supplies and tools

![Metric and imperial label](https://raw.githubusercontent.com/bretttolbert/svg-labels/main/MetricImperial/MetricImperial.svg)

Each label remains source-controlled as SVG. Some directories also contain `.vscode` settings and source or example files for variants of the design.

## A useful workflow for graphics

The most useful part of this workflow is the rapid feedback loop:

1. Describe the desired label, dimensions, text, and visual hierarchy.
2. Let Copilot generate an initial SVG implementation.
3. Open the result in a browser or GIMP and inspect the spacing and details.
4. Ask for focused revisions to individual shapes, colors, labels, or alignment.
5. Repeat until the graphic is readable and printable.

Because the SVG source is the design, revisions are precise. Text can be changed, colors adjusted, or an icon moved without degrading the rest of the image.

## Printing

SVG labels can be printed using GIMP or another graphics application. My preferred workflow is:

- Keep the source in SVG
- Rasterize at 300 PPI in GIMP
- Print on full-size glossy sticker paper
- Cut or separate the labels as needed

The same source can also be resized for different storage containers or shelving layouts.

The complete [svg-labels repository](https://github.com/bretttolbert/svg-labels) includes the printable SVG files and examples. It is an experiment in combining ordinary organization work with source-controlled vector graphics and AI-assisted editing.
