# Nautilus “Extract with 7-Zip (upstream)”

A minimal Nautilus script that forces `.7z` extraction via **upstream 7-Zip (`7zz`)** instead of the GNOME stack (**Nautilus → gnome-autoar → libarchive**).

## Why this exists

On GNOME 48 / Arch (libarchive 3.8.1-1), some `.7z` archives that use filters like **BCJ PPC** (e.g., *emukidid’s swiss-gc releases*) fail with a libarchive CRC error in Nautilus/File-Roller even though upstream 7-Zip reports `Everything is Ok` and extracts cleanly. This script bypasses libarchive entirely by invoking `7zz` directly.

## Requirements

- Arch/other Linux with **7-Zip** installed:
  ```bash
  sudo pacman -S --needed 7zip
  # (Debian/Ubuntu: sudo apt install 7zip)
  ```

## Install

1. Clone this repository or download the script file.
   ```bash
   git clone https://github.com/YOURUSERNAME/nautilus-7zz-extract.git
   cd nautilus-7zz-extract
   ```

2. Create the Nautilus scripts directory if it doesn’t exist:
   ```bash
   mkdir -p ~/.local/share/nautilus/scripts
   ```

3. Copy the script into place and make it executable:
   ```bash
   cp "Extract with 7-Zip" ~/.local/share/nautilus/scripts/
   chmod +x ~/.local/share/nautilus/scripts/"Extract with 7-Zip"
   ```

4. In Nautilus, right-click a `.7z` file → **Scripts → Extract with 7-Zip**.

## Behavior

- Extracts into the **archive’s own directory** using the archive’s **native paths** (no `_extracted` suffix).
- Works with multi-selection; each archive is handled adjacent to itself.

## Why not File-Roller/Nautilus?

GNOME’s extraction path uses libarchive, which currently fails to extract certain `.7z` archives (notably PPC BCJ-filtered payloads) and throws a CRC error dialog. Using the upstream reference tool `7zz` avoids this decoder gap.
