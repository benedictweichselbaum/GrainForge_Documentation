---
title: Gallery
nav_order: 4
---

# Gallery

The gallery opens when you select a folder. It shows every photo of the folder, developed with its current edit, in file-name order.

![The gallery with one photo selected](/assets/images/v3/gallery_selected.jpg)

- **Header:** the folder button (Show in Finder, ⌘R), the folder's name, path, number of photos and number of excluded photos. On the right are [Start Presentation](/docs/presentation.html) and [Export](/docs/Export.html).
- **Tool strip** on the left: undo and redo, rotate left and right, mirror, copy edits and crop, insert edits, insert crop, and exclude. At the bottom: show originals and hide excluded photos.
- **Footer:** the **Apply Preset** menu, the number of photos (or the name of the selected photo) and the thumbnail size slider.

Under each photo is its frame number, a dot if the photo has been edited, and a tag with its process: C− (Color Negative), C+ (Color Positive), BW− (B/W Negative) or BW+ (B/W Positive).

While GrainForge measures a roll of colour negatives for the first time, the footer shows "Analysing roll" with its progress. Frames that are still being developed show a moving light.

## Selecting photos

- Click a photo to select it. ⌘-click adds or removes a photo, ⇧-click selects a range.
- Drag a frame across empty space to select several photos.
- The arrow keys move the selection; with ⇧ they extend it.
- ⌘A selects all photos, Escape clears the selection.
- Return or a double-click opens the photo in the [editor](/docs/editor/editor.html).
- Space shows the selected photo large over the gallery; Space or Escape closes it again.

## Editing many photos at once

The buttons of the tool strip, the **Photo** menu in the menu bar and the context menu (right-click on a photo) all act on the selected photos. A right-click on a photo that isn't selected acts on that photo only.

| Action | Shortcut |
|---|---|
| Rotate left / right | ⌘← / ⌘→ |
| Mirror | ⌘L |
| Copy edits and crop | ⌘C |
| Insert edits | ⌘V |
| Insert crop | ⇧⌘V |
| Exclude / include | ⌘⌫ or X |

**Copy and insert:** copy takes the edits and crop of one photo. The copied photo is marked next to its number, and the insert buttons and menu items name it. **Insert Edits** gives the selected photos all edit settings of the copied photo, **Insert Crop** only its crop.

**Apply Preset** in the footer applies a process or a saved [preset](/docs/editor/presets.html) to the selected photos. The menu lists one entry per process first (the neutral settings with that process), then your saved presets, then **Reset**. Rotation, crop and exclusion are kept.

Every action in the gallery is one undo step for all photos it changed. Undo with ⌘Z or the tool strip, redo with ⇧⌘Z. The history belongs to the open folder and is cleared when you open another one.

## Excluding photos

Excluded photos are crossed out, can't be edited and are left out of exports and presentations. Use them for blank frames, duplicates or failed shots.

![Excluded photos are crossed out](/assets/images/v3/gallery_excluded.jpg)

**View ▸ Hide Excluded Photos** (⇧⌘X), or the lowest button of the tool strip, leaves excluded photos out of the gallery. The footer then shows how many are hidden.

## Comparing with the scan

Hold O, or hold the eye button in the tool strip, to see the undeveloped scans in all cells. Release it to see the developed photos again.

## Thumbnail size

Drag the slider in the footer, or press ⌘− and ⌘+, to change the size of the thumbnails.
