---
title: Folders
nav_order: 3
---

# Folders

Each folder you add to GrainForge is one gallery. Keep the scans of one roll, or at least of one film stock shot in similar light, in one folder: GrainForge measures colour negatives across the whole folder (see [Developing Negatives](/docs/developing.html)), and presets and mass edits work best on a consistent set of photos.

Only the images directly inside the folder are loaded, not those in subfolders. Files that GrainForge exported into the same folder (recognised by the export postfix, `-developed` by default) are left out of the gallery.

![The folder sidebar next to a gallery](/assets/images/v3/gallery.jpg)

## Adding folders

- Press ⌘O or **File ▸ Add Folder…**, or click + above the sidebar. You can choose several folders at once; the last one opens.
- Drop one or more folders from Finder onto the sidebar.
- With no folders yet, the empty sidebar and the main area have an **Add Folder** button.

## The sidebar

Every row shows a cover (the first photo that has been edited and isn't excluded), the folder's name and its number of photos. While a folder is exported, its row shows the progress.

Right-click a folder for its menu: **Show in Finder**, **Reload Folder**, **Copy Path**, **Rename**, **Remove from GrainForge…** and **Sort Folders By** (Name, or Date Added with the newest first). For the open folder the menu also has **Start Presentation** and **Export Folder…**.

If your folders are on more than one drive, the sidebar groups them by drive, with this Mac first.

The button next to + and − hides the sidebar to give the gallery or editor more room.

## Renaming

Select a folder and press Return, or double-click its name, then type the new name. Return confirms and Escape cancels. The name only changes inside GrainForge; the folder on disk keeps its name. A name can't contain a slash, because [Quick Export](/docs/Export.html#quick-export) can use it as a folder name.

## Removing

**File ▸ Remove Folder…** (⇧⌘⌫), the − button or **Remove from GrainForge…** in the row menu remove a folder after you confirm. This deletes the folder's edits from GrainForge's library. Your files on disk are not touched.

## Changes on disk

GrainForge notices when files are added, removed or replaced in the open folder and reloads the gallery on its own once the files are written. To read a folder again by hand, use **Reload Folder** in its row menu.

## Missing folders

A folder that can't be found, because it was moved, renamed or is on a drive that isn't connected, is dimmed in the sidebar. GrainForge never removes it on its own. Opening it shows options to locate it, try again or remove it. **Locate Folder…** lets you pick its new place; the edits are matched to the files by name. When the drive is connected again, the folder comes back by itself.
