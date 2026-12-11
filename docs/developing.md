---
title: Developing Negatives
nav_order: 5
---

# Developing negatives

GrainForge develops negatives without any input from you. There is no film base to pick and no colour to sample. Every frame is measured from the file, and the result is printed the way an enlarger prints a negative onto paper. This page explains what happens, so you know what the [darkroom controls](/docs/editor/process_print.html) change.

![A colour negative as scanned (left) and as GrainForge develops it (right)](/assets/images/v3/negative_developed.jpg)

To compare a photo with its scan yourself, press ⌘Y or click the eye button in the editor footer.

## The four processes

Every photo has one of four processes, shown as a tag under it in the gallery:

| Process | Tag | For |
|---|---|---|
| Color Negative | C− | colour negative film (C-41) |
| B/W Negative | BW− | black-and-white negative film |
| Color Positive | C+ | slides, and anything that should not be inverted |
| B/W Positive | BW+ | black-and-white slides, or a colour picture shown in black and white |

New photos start as Color Positive, so after adding a roll of negatives select all photos and pick the negative process from **Apply Preset** in the gallery footer, or choose it in the editor's Process section.

## What GrainForge does with a negative

GrainForge uses its V3 algorithm by default. For a negative it:

1. **Reads the scan as light that passed through film.** RAW files are decoded from the linear sensor data, without the camera's tone curve.
2. **Finds the picture.** Frame borders, the film holder and the bare film between frames are left out of the measurement (the picture itself is not cropped). Where bare film is visible, it gives the film base.
3. **Converts to density**, the unit film is built in, and divides out the orange (or grey) film base.
4. **Balances the colour layers** against each other, so a neutral grey in the scene comes out grey.
5. **Prints the negative** onto simulated photographic paper. A paper grade and print exposure are worked out for each frame so its darkest parts print near black and its brightest near white. Where the ends of a frame need it, the shadows and highlights get a different grade than the midtones, as in split-grade printing.

All of this is measured once per frame from a fixed-size version of the scan. Because of that the gallery thumbnail, the editor preview and the full-size export develop identically.

## Rolls

The film base colour and the contrast of the colour layers belong to the film stock, not to a single frame. For colour negatives, GrainForge therefore measures every photo in the folder and groups frames by film base colour. Each group of at least six frames is treated as one roll: its frames share the film base and layer contrasts measured over the whole roll, and only fit their own exposure and colour balance. Frames in smaller groups, and all black-and-white negatives, are developed on their own.

This is why one folder should hold one roll. A folder with two different film stocks works too: the frames form two groups.

The first time a folder is opened, measuring the roll takes a moment; the gallery footer and the editor show "Analysing roll" while it runs. The results are cached. Adding or removing photos in the folder measures the roll again, and its frames develop again.

## Black-and-white negatives

B/W negatives go through the same steps on a single channel. There is no colour balance and no roll profile, and they are printed onto a paper with a deeper black, like fibre paper.

## Older algorithms

**Settings ▸ Advanced ▸ Development Algorithm** still offers the earlier algorithms. V2 inverts with per-channel auto-levels. V1 is the original algorithm and subtracts a film base colour that you pick yourself; the [film base colors](/docs/settings.html#advanced) in Settings are only used by V1. Changing the algorithm develops every photo again. V3 is recommended.

The positive processes are the same in all three algorithms.
