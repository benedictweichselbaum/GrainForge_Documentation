---
title: Export
nav_order: 7
---

# Export

Exporting writes the developed photos as new image files. Your scans are never changed.

Start an export from the gallery with the export button at the top right or ⌘E, with **Photo ▸ Export…** for the selected photos, or with **Export Folder…** in the open folder's row menu in the sidebar. Excluded photos are never exported.

## The export dialog

![The export dialog](/assets/images/v3/export_dialog.jpg){: width="512"}

| Option | Choices |
|---|---|
| Format | PNG, JPEG or TIFF. See [Image Formats](/docs/image_formats.html#export-formats). |
| Quality | JPEG quality in percent (only for JPEG). |
| Size | **Full Size**, or **Long Edge** to scale the photos down so their longer side has the given number of pixels. Photos are developed at full resolution first and never enlarged. |
| Destination | **Next to the Scans** creates a folder (named "Developed" by default) inside the folder of scans. **Other Folder** creates a folder named like the folder of scans inside a folder you choose. The path below shows where the files go. |
| Existing Files | What happens when a file of the same name is already there: **Replace** it, **Keep Both** (the new file is saved as "name 2"), or **Skip** the photo. |
| Photos | **All Photos** of the folder, or only the **Selection**. |

The dialog remembers your choices for the next export. Each exported file is named like its scan plus the export postfix, `-developed` by default (change it in [Settings](/docs/settings.html#export)).

After you click **Export**, the export runs in the background and the gallery footer and the folder's row in the sidebar show its progress. If some photos couldn't be exported, GrainForge lists them when the export is finished.

## Quick Export

With Quick Export, ⌘E and **Export…** export right away with fixed settings, without the dialog. Turn it on in **Settings ▸ Export** with **Export without showing the dialog**, and set the format, quality, size, destination, folder name and existing-files behaviour there. These settings are separate from the dialog's: what you choose in the dialog doesn't change them.

⌥⌘E always opens the export dialog, also with Quick Export on. If the Quick Export settings can't be used (for example because the chosen folder is missing), the dialog opens instead.
