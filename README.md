# FallenSnip

**Screenshots that look right with HDR on.** A small Windows tray app in the style of Snipping Tool: press a key, select, draw on it, copy or save. The difference is the colors: with HDR enabled, most screenshot tools give you washed-out or blown-out pictures. FallenSnip doesn't.

![HDR comparison](screenshots/compare.png)

*Measured on an HDR monitor with "SDR content brightness" at 440 nits, capturing a window that renders in HDR (like a video player, a browser or a game does).*

## Why screenshots look washed out with HDR

With HDR on, Windows composes the desktop in a floating-point format (scRGB) where the brightness of normal content depends on your **SDR content brightness** slider. Classic capture methods ask Windows for an 8-bit picture and get a conversion that ignores that slider and clips anything rendered in HDR: greys turn white, colors fade. Whether it happens depends on what's on screen, which is why it looks fine one time and wrong the next.

FallenSnip reads the screen in its native FP16 format (DXGI Desktop Duplication) and converts it itself, with the real SDR white level of each monitor, read from Windows at every capture. Nothing is tuned for one PC: on an SDR monitor the picture is passed through as is, on an HDR monitor it matches what you see. Very bright HDR highlights (above SDR white) are compressed smoothly instead of clipped, and only when the area you selected actually contains them, so ordinary desktop content stays pixel-exact.

## Features

- **One key** (PrtScn by default, or any key / combination you like, e.g. Pause), or a click on the tray icon.
- **Win+Shift+S, if you want it:** an opt-in setting takes the combination over from Snipping Tool (through a keyboard hook that only watches for Win+Shift+S; off by default because some antivirus programs dislike hooks).
- **Snip modes:** Rectangle, Window (click a window) and Full screen. The screen freezes and dims in about 0.1 s.
- **Editor:** pen, highlighter, shapes (rectangle, ellipse, arrow, line), eraser, crop, undo / redo, zoom. Click a tool again for its color and size.
- **Saved and copied automatically**, like Windows does: every snip lands in your folder as `Screenshot 2026-12-06 153012.png` and on the clipboard. Ctrl+S writes your edits into the same file; Save as for PNG / JPG copies.
- Optional quick mode without the editor: select and it's on the clipboard.
- **Updates itself** from this page: it checks at start and every 6 hours, installs with one click and verifies the download (SHA-256).
- Multiple monitors, mixed DPI, start with Windows, Romanian and English UI.
- No installer, no account, no upload, no telemetry (the only request it makes is the update check to GitHub, which you can turn off). One exe.

![Snip](screenshots/overlay-sel.png)

| | |
|---|---|
| ![Editor](screenshots/editor.png) | ![Crop](screenshots/editor-crop.png) |
| ![Colors and size](screenshots/flyout.png) | ![Settings](screenshots/settings.png) |

## Download

Get the zip from [Releases](../../releases), extract it anywhere and run `FallenSnip.exe`. On first start the settings window asks for your capture key. Windows 10 (1903+) or 11, 64-bit.

If the key doesn't respond, another program owns it (Lightshot, Greenshot, ShareX...): close that program or pick another key. On Windows 11, PrtScn may be assigned to Snipping Tool; FallenSnip offers to take it over.

## Keys

| Where | Key | Action |
|---|---|---|
| Snip | 1 / 2 / 3 | Rectangle / Window / Full screen |
| Snip | Ctrl+A | Whole monitor |
| Snip | Esc, right-click | Cancel |
| Editor | P / H / R / E / C | Pen / Highlighter / Shapes / Eraser / Crop |
| Editor | Ctrl+Z / Ctrl+Y | Undo / Redo |
| Editor | Ctrl+C / Ctrl+S / Ctrl+Shift+S | Copy (and close, like Windows; optional) / Save edits into the snip's file / Save as |
| Editor | Ctrl+N | New snip |
| Editor | Ctrl+wheel, Ctrl+0, Ctrl+1 | Zoom, fit, 100% |
| Editor | Shift (shapes) | Square, circle, 45° lines |

## Version history

- **1.2.2** (2026-12-09): Copy closes the editor, like Windows (optional).
- **1.2.1** (2026-12-06): fixed upside-down snips on portrait monitors; clearer "key is taken" message that names the likely owner, and the key is taken over automatically once free.
- **1.2.0** (2026-12-06): every snip is saved automatically with Windows-style names; Ctrl+S updates the same file.
- **1.1.0** (2026-12-06): optional Win+Shift+S, automatic updates from GitHub, the capture stays fast when the app sits in the background.
- **1.0.0** (2026-12-06): first public release.

## License

Free for personal, non-commercial use. All rights reserved, see [LICENSE](LICENSE).

© 2026 Fallen
