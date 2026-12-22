<p align="center">
  <img src="screenshots/icon.png" width="128" height="128" alt="">
</p>

<h1 align="center">Cartographer</h1>

<p align="center">
  A native file manager for the Mac that combines the best of Finder and Windows File Explorer.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest version</b></a>
  &nbsp;·&nbsp; macOS 14 or later &nbsp;·&nbsp; Apple silicon and Intel
</p>

<p align="center">
  <img src="screenshots/dual-pane.png" width="880" alt="Two folders side by side in one window, with a folder tree in the sidebar">
</p>

## What it does

**From File Explorer**

- A folder tree in the sidebar that expands and follows the folder you are in
- An address bar with clickable folders that also takes typed and pasted paths
- Cut and paste for files, an Up button, New File, and Open in Terminal
- Folders on top, and a details view that remembers its columns for each folder
- Folder sizes in the details view, if you turn them on in the View menu

**From Finder**

- Favorites, tags, tabs, and spring-loaded folders
- Icon, list, column, and gallery views, Quick Look, and a preview pane
- Spotlight search of a folder or the whole Mac
- Get Info, sharing, and undo for file operations
- The Trash as a folder, with Put Back, Delete Immediately, and Empty Trash
- Compress to a zip, and extract zip, tar, and 7z archives
- Rename several items at once: replace text, add text, or number them
- Make Alias and Make Symbolic Link
- iCloud Drive, OneDrive, Proton Drive and other cloud storage in the sidebar
- Connect to Server for SMB, AFP, NFS, FTP, and WebDAV, and eject from the sidebar

**Its own**

- Two panes side by side, with F5 to copy and F6 to move to the other one
- A queue for file operations that can be paused, with merging and other ways to settle conflicts
- Finder or File Explorer keyboard shortcuts, whichever your hands know
- Themes: your own colors for the window, down to the tint of the folder icons

## A closer look

<p align="center">
  <img src="screenshots/gallery.png" width="880" alt="Gallery view: a large preview of the selected picture above a strip of thumbnails">
</p>
<p align="center"><i>Gallery view, with the folder tree following along in the sidebar.</i></p>

<p align="center">
  <img src="screenshots/icons.png" width="880" alt="Icon view with large thumbnails and colored tags">
</p>
<p align="center"><i>Icon view. Tags show as colored dots next to the names.</i></p>

<p align="center">
  <img src="screenshots/get-info.png" width="360" alt="The Get Info window of a folder, with its size and how many items it holds">
</p>
<p align="center"><i>Get Info adds up what a folder holds.</i></p>

## Install

1. Download `Cartographer-<version>.dmg` from the [latest release](../../releases/latest).
2. Open it and drag Cartographer to Applications.

The app is signed with a Developer ID and notarized by Apple, so macOS doesn't warn about an
unidentified developer.
It runs outside the sandbox so that it can browse the whole disk; macOS asks before it lets the
app into folders such as Documents and Downloads.

## Updates

Cartographer keeps itself up to date. Choose **Check for Updates…** in the Cartographer menu, or
let it look by itself; the choice is in Settings › General. What changed in each version is on the
[Releases](../../releases) page.

## Shortcuts worth knowing

| | Finder shortcuts | File Explorer shortcuts |
| --- | --- | --- |
| Open | ⌘O or ⌘↓ | Return |
| Rename | Return | F2 |
| Rename several items | Return | F2 |
| Move to Trash | ⌘⌫ | ⌦ |
| Delete Immediately | ⌥⌘⌫ | ⇧⌦ |
| Empty Trash | ⇧⌘⌫ | ⇧⌘⌫ |
| Make Alias | ⌃⌘A | ⌃⌘A |
| Get Info | ⌘I | Alt-Return |
| Two panes | ⌘U | ⌘U |
| Copy / move to the other pane | F5 / F6 | F5 / F6 |
| Edit the address | ⌘L | ⌘L |
| Connect to Server | ⌘K | ⌘K |
| Open in Terminal | ⌥⌘T | ⌥⌘T |

Choose between the two sets in Settings › General.

---

This repository holds the releases of Cartographer and the feed for its updates.
