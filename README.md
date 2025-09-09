# Nautilus “Extract with 7-Zip (upstream)”

A minimal Nautilus script that forces `.7z` extraction via **upstream 7-Zip (`7zz`)** instead of the GNOME stack (**Nautilus → gnome-autoar → libarchive**). It also shows a **GNOME desktop notification** if extraction fails (via `notify-send`), with a `zenity`/STDERR fallback.

## Why this exists

On GNOME 48 / Arch (libarchive 3.8.1-1), some `.7z` archives that use filters like **BCJ PPC** (e.g., *emukidid’s swiss-gc releases*) fail with a libarchive CRC error in Nautilus/File-Roller even though upstream 7-Zip reports `Everything is Ok` and extracts cleanly. This script bypasses libarchive entirely by invoking `7zz` directly and reports errors via native notifications.

## Requirements

- Upstream **7-Zip**:
  ```bash
  sudo pacman -S --needed 7zip
  # Debian/Ubuntu: sudo apt install 7zip
  ```
- GNOME notifications (optional but recommended):  
  Arch: `sudo pacman -S libnotify` (provides `notify-send`)  
  Debian/Ubuntu: `sudo apt install libnotify-bin`

## Install

1. Clone this repository or download the script file.
   ```bash
   git clone https://github.com/YOURUSERNAME/nautilus-7zz-extract.git
   cd nautilus-7zz-extract
   ```

2. Create the Nautilus scripts directory:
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
- Multi-selection supported; each archive is extracted adjacent to itself.
- On failure or “no files to process,” a **desktop notification** is shown with a short error excerpt.
