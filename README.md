# OCR — Screenshot-to-Clipboard Text Extractor

A tiny keyboard-shortcut friendly script that runs [tesseract](https://github.com/tesseract-ocr/tesseract) OCR on your latest screenshot and copies the extracted text straight to your clipboard.

Perfect for debugging with AI: grab text from a screenshot without uploading full images or burning vision credits — just the text, copied and ready to paste.

## Demo flow

1. Press **PrtSc** to take a screenshot (saved to `~/Pictures/Screenshots`).
2. Press **Super + PrtSc** → the latest screenshot is OCR'd.
3. Extracted text lands in your clipboard, and a notification pops up showing what was found.

Paste it into your AI chat, terminal, editor, or wherever you need it.

## Requirements

- `tesseract` — the OCR engine
- `wl-copy` — Wayland clipboard utility (used to copy text)
- `notify-send` — desktop notifications

Install on Arch-based systems:

```bash
sudo pacman -S tesseract wl-clipboard libnotify
```

On Debian/Ubuntu:

```bash
sudo apt install tesseract-ocr wl-clipboard libnotify-bin
```

> Note: This script uses `wl-copy`, so it's meant for **Wayland** sessions. If you're on X11, swap `wl-copy` for `xclip -selection clipboard` or `xsel --clipboard` in the script.

## Installation

1. Clone or copy this repo:

   ```bash
   git clone <your-repo-url> ~/ocr
   cd ~/ocr
   ```

2. Make the script executable:

   ```bash
   chmod +x ocr
   ```

3. (Optional) Add it to your `PATH` so you can run it from anywhere:

   ```bash
   # add to your shell rc file (e.g. ~/.bashrc, ~/.zshrc)
   export PATH="$HOME/ocr:$PATH"
   ```

   Or symlink it:

   ```bash
   sudo ln -s "$(pwd)/ocr" /usr/local/bin/ocr
   ```

## Usage

### With no arguments (recommended)

OCRs the most recent screenshot in `~/Pictures/Screenshots` and copies the text to your clipboard:

```bash
./ocr
```

### Print to stdout

Pass `-p` to print the extracted text to stdout instead of copying to clipboard:

```bash
./ocr -p /path/to/screenshot.png
```

### OCR a specific image

```bash
./ocr /path/to/image.png
```

## Setting up the Super + PrtSc shortcut

Bind your keyboard shortcut to run the script with no arguments. Examples:

### Hyprland

Add to your `hyprland.conf`:

```ini
bind = $mainMod, PRINTSCREEN, exec, ~/ocr/ocr
```

*(Assuming `$mainMod` is your Super key.)*

### Sway

Add to your config:

```ini
bindsym $mod+Print exec ~/ocr/ocr
```

### Other Wayland compositors

Bind `Super + Print` (or `Super + PrtSc`) to execute the script path, e.g.:

```text
exec ~/ocr/ocr
```

or if installed in your `PATH`:

```text
exec ocr
```

## How it works

1. Finds the newest image file (`.png`, `.jpg`, `.jpeg`, `.webp`) in `~/Pictures/Screenshots`.
2. Runs `tesseract` on it to extract text.
3. Copies the text to the clipboard with `wl-copy`.
4. Sends a notification titled "Screenshot OCR Copied!" with a preview of the text.

If the text is long, the notification shows a preview while the full text is already in your clipboard.

## License

MIT — do whatever you want with it.