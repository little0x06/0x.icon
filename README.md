# 0x.icon

**A lightweight, portable Windows tool for customizing folder, drive, shortcut, and file-type icons — completely offline.**


<img width="1140" height="1122" alt="0x icon" src="https://github.com/user-attachments/assets/57e27a99-0cca-4e56-9c74-7d5398a94444" />


## Features

- **Customize Everything in One Place**
  - **Folders (Portable):** Icons travel with the folder. Existing external icons (not created by `0x.icon`) are backed up once so you can restore the previous icon or reset back to the default Windows folder. Unmanaged `.ico` files are left untouched.
  - **USB & Removable Drives (Portable):** Keeps custom icons portable with the drive and leaves existing entries intact.
  - **Fixed & Network Drives:** Per-user drive icon customization.
  - **Shortcuts (`.lnk`):** Update shortcut icons directly.
  - **File Types:** Customize extensions individually or in batch, detect when another app overwrites them, and restore or re-apply in one click. System-critical extensions (like `.exe`, `.msi`, `.lnk`, `.dll`) are protected.

- **Works With Almost Any Source**
  - **Images:** `PNG`, `JPG`, `JPEG`, `WebP`, `AVIF`, `JFIF`, `BMP`, `GIF`, `TIFF`
  - **Icons & Vectors:** `ICO`, `CUR`, `SVG`
  - **Apps, Installers & Shortcuts:** Extract icons directly from `EXE`, `DLL`, `SCR`, `CPL`, `OCX`, `ICL`, `SYS`, `MSI`, `MSP`, `MSIX`, `APPX`, `MSIXBUNDLE`, `APPXBUNDLE`, `LNK`, `URL`
  - **Clipboard:** Paste images, screenshots, or copied files with `Ctrl + V`.

- **Built-In Templates & Live Editing**
  - **5 Modes:** `None` (raw image/icon with corner radius), `Folder`, `Doc`, `Disc`, and `Box` (transparent logos sit inside the box; photos appear as folded-corner cards).
  - **Smart Detection & Auto-Trim:** Automatically separates logos/icons from full photos and trims excess transparent padding.
  - **Live Controls:** Zoom, drag-to-pan, double-click to reset, and instant `256×256` multi-size icon preview.
  - **Colors:** 8 preset colors, a minimalist live color picker (`HTML` / `RGB`), a screen eyedropper with magnifier, and 3 saved color slots.

- **Clean & Effortless Workflow**
  - No installer, no admin rights required (per-user changes only), and runs completely offline.
  - Compact frameless UI with **Auto / Light / Dark** themes.
  - **Convenient Drag & Drop:** Drop a folder, drive, or shortcut onto the `File Type` tab to switch to `Folder`; drop a supported file onto `Folder name` to switch to `File Type`; drop any file onto `Output directory` to use its parent folder.

<img width="1140" height="830" alt="icons" src="https://github.com/user-attachments/assets/f5ef5fbc-874f-4dbf-b71c-318915ef5cc2" />
*Note: Sample artworks shown above are not bundled with the app — use any image or icon to create your own.*


## Usage

1. Download the latest executable from [Releases](https://github.com/little0x06/0x.icon/releases/latest).
2. Run it directly — no installation needed.
3. Drop an image, app, shortcut, or press `Ctrl + V` in **Icon Source** (or use a template on its own).
4. Pick a template, color, zoom, pan, or corner radius, then choose your target and click **Apply / Build**.

> **Taskbar Pinning:** Because this is a portable single-file app, dragging the `.exe` onto the taskbar may create a duplicate icon when opened. Launch `0x.icon`, right-click its running icon on the taskbar, and select **Pin to taskbar**.

> **USB Drives:** Windows caches removable drive icons — replug the drive after updating or resetting its icon to see the change.

## Privacy & Updates

`0x.icon` works fully offline. When connected to the internet, it performs at most one anonymous daily update check and sends stripped crash diagnostics only if an unexpected crash occurs — no cookies, tracking IDs, usernames, or local file paths are collected.

## SmartScreen Notice

Because `0x.icon` is a free, unsigned indie executable, Windows SmartScreen may occasionally display a warning until the file builds enough download reputation. You can download directly from this repository's official Releases page.

## Built With

Python, PySide6 (`LGPL-3.0`), Pillow, and Nuitka.

## Author & License

Created by **[little.0x06](https://github.com/little0x06)**.  
Distributed as freeware — see the [LICENSE](LICENSE) file for terms.
