---
title: Getting Started
nav_order: 2
---

# Getting started

GrainForge works on folders. Each folder on your disk that you add becomes a gallery in the app, and as a rule of thumb one folder should hold the scans of one roll of film. GrainForge never changes your files: edits are stored in the app's own library, and developed pictures are written as new files when you export.

## The window

![The GrainForge window with no folder selected](/assets/images/v3/folders_empty.jpg)

The window has two parts. The sidebar on the left lists your folders, each with a cover picture and its number of photos. The area on the right shows the open folder, either as a [gallery](/docs/gallery.html) of all its photos or, after a double-click on a photo, in the [editor](/docs/editor/editor.html).

## From scan to picture

1. **Add a folder** with ⌘O, the + button above the sidebar, or by dropping folders from Finder onto the sidebar. See [Folders](/docs/Folders.html).
2. **Choose the process.** New photos start as Color Positive, so for negatives pick the matching process: select all photos (⌘A), open the **Apply Preset** menu at the bottom of the gallery and choose **Color Negative** or **B/W Negative**. See [Developing Negatives](/docs/developing.html).
3. **Check the roll** in the gallery. GrainForge measures the whole roll and develops every frame on its own. Exclude frames you don't want (⌘⌫).
4. **Fine-tune** frames that need it in the editor, then save the settings as a [preset](/docs/editor/presets.html) and use them on the rest of the roll or on your next roll of the same film.
5. **Export** with ⌘E. See [Export](/docs/Export.html).

## Where your edits are stored

GrainForge keeps the edit of every photo, your folders and your presets in a library inside the app's sandbox. Nothing is uploaded; there is no online storage. No sidecar files are written next to your scans.

The edits are tied to the file's folder and name. If you rename a scan in Finder, GrainForge treats it as a new photo. If you move or rename a whole folder, GrainForge shows the folder as missing and lets you locate it again: the edits are then matched by file name and kept.
