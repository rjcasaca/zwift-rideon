# Zwift Ride On Auto-Clicker

macOS desktop utility that detects the Zwift "Ride On" thumbs-up button via OpenCV template matching and auto-clicks it.

## Tech Stack

- Python 3 (macOS native)
- OpenCV (`cv2`) for template matching
- `mss` for screen capture
- `pyautogui` for click simulation
- `numpy` for image processing

## Project Structure

- `zwift_rideon_clicker.py` — Main script: screen capture → template match → click loop
- `rideon_template.png` — 43×41px cropped Ride On button used as OpenCV template
- `create_desktop_app.py` — Installer: copies files to `~/.zwift-rideon/` and creates a `.command` shortcut on Desktop
- `~/.zwift-rideon/` — Runtime install directory (script, template, logs)
- `~/.zwift-rideon/rideon.log` — Persistent log file with timestamps and click counts

## How It Works

1. Captures the screen using `mss` (handles multi-monitor via `MONITOR_INDEX`)
2. Runs `cv2.matchTemplate` at multiple scales (50%–200%) against `rideon_template.png`
3. If confidence > `MATCH_THRESHOLD` (default 0.7), clicks the centroid via `pyautogui`
4. Respects `CLICK_COOLDOWN` (3s) to avoid double-clicks
5. Scans every `SCAN_INTERVAL` (0.5s)

## macOS Specifics

- Requires **Screen Recording** + **Accessibility** permissions for Terminal in System Settings → Privacy & Security
- Retina displays: screenshots are 2× logical resolution, coordinates divided by `RETINA_SCALE` before clicking
- Launched via `.command` file (macOS opens these natively in Terminal.app). Do NOT use `.app` bundles — Python scripts without a GUI event loop trigger "application not responding"
- `pyautogui.FAILSAFE = True`: moving mouse to top-left corner aborts the script

## Key Configuration (top of zwift_rideon_clicker.py)

- `MATCH_THRESHOLD` — Raise to 0.8 if false positives, lower to 0.6 if missing clicks
- `RETINA_SCALE` — Set to 1 for external non-Retina monitors
- `MONITOR_INDEX` — 0 = all screens, 1 = primary, 2 = secondary
- `SCAN_INTERVAL` — Seconds between scans (balance CPU vs responsiveness)
- `CLICK_COOLDOWN` — Seconds to wait after a click before scanning again
- `MULTI_SCALE` / `SCALE_RANGE` — Multi-scale template matching toggle and range

## Commands

- `pip3 install pyautogui numpy mss opencv-python` — Install dependencies
- `python3 zwift_rideon_clicker.py` — Run directly from terminal
- `python3 create_desktop_app.py` — Create Desktop shortcut + install to `~/.zwift-rideon/`

## Development Rules

- Keep it a single-file script — no frameworks, no packages, no build step
- All configuration via constants at the top of the file, not CLI args or config files
- Template matching over color detection — color scanning was unreliable with other orange UI elements
- Always handle Retina scaling in coordinate conversions
- Log every click with coordinates and confidence score
- Fail-safe mechanisms are non-negotiable (mouse corner abort + Ctrl+C)
- Test with Zwift actually running — mock screenshots don't capture real color/scale conditions
