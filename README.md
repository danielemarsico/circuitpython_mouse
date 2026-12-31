# Circuitpython Mouse

A CircuitPython project for continuous mouse movement and keyboard input, controllable via Bluetooth (BLE UART).
Configured for the [MDBT50Q-RX](https://circuitpython.org/board/raytac_mdbt50q-rx/) (nRF52840).

---

## Flashing the Firmware

> **Note:** CircuitPython 8.2+ requires bootloader **0.6.1 or later**. If your board has an older bootloader (check the boot info printed over USB serial), update it first.

### Step 1 — Update the Bootloader (if needed)

1. Hold the button and plug the board into USB — it appears as a `MDBT50QRX` USB drive
2. Drag `device/firmware/update-raytac_mdbt50q_rx_bootloader-0.10.0_nosd.uf2` onto the drive
3. The board will reboot back into bootloader mode with version 0.10.0

### Step 2 — Flash CircuitPython

1. Hold the button and plug in again to enter bootloader mode (`MDBT50QRX` drive)
2. Drag `device/firmware/adafruit-circuitpython-raytac_mdbt50q-rx-en_US-10.1.3.uf2` onto the drive
3. The board will reboot and appear as a `CIRCUITPY` USB drive

## Deploying the Code

Copy the following onto the `CIRCUITPY` drive:

- `device/boot.py` → `CIRCUITPY/boot.py` *(optional — hides the USB drive, see below)*
- `device/code.py` → `CIRCUITPY/code.py`
- `device/lib/` → `CIRCUITPY/lib/`
- `device/secret.txt` → `CIRCUITPY/secret.txt` *(required for the CIPHER command — edit it first)*

> **Linux users:** always run `sync` after copying files to avoid empty files caused by the OS flushing writes after the device reboots:
> ```bash
> cp device/code.py /media/$USER/CIRCUITPY/ && sync
> ```

The code runs automatically on boot.

### Updating over USB from the web app (recommended)

Once the dongle runs this firmware, the easiest upgrade needs no drive and no
installer: open the web app in **Chrome or Edge on the PC the dongle is plugged
into**, go to **Settings → Updates** and click **Update over USB**, then pick
the dongle's serial port (CircuitPython CDC).

The app talks to the CircuitPython serial console, which stays on in HID-only
mode: it stops `code.py`, compares every file with the published
`firmware/manifest.json` (size + CRC32), writes only the files that changed
(libraries first, `code.py` last, each one written to `<name>.new`, verified,
then swapped in), keeps the previous `code.py` as `code.bak`, and hard-resets
the dongle. `secret.txt` is never touched. If something fails, leftover `.new`
files are removed and **Retry** resumes; the old firmware is intact until the
final swap. Because it works from the REPL, it also repairs a dongle whose
`code.py` is broken.

- Leave the dongle in **normal (HID-only) mode**. In maintenance mode the PC
  owns the drive and the update can't write; the app says so.
- **Linux:** your user needs access to `/dev/ttyACM*`:
  `sudo usermod -aG dialout $USER`, then log out and back in.
- **Ubuntu / Lubuntu Chromium (snap):** the snap sandbox hides serial ports,
  so the port picker stays empty. Run `sudo snap connect chromium:raw-usb`,
  then quit Chromium completely and reopen it. Chrome or Edge from a `.deb`
  doesn't need this. If the picker is still empty, `chrome://device-log`
  shows why.
- Not available on the phone (no Web Serial); the Updates card says so.

When connected over Bluetooth, the app asks the dongle for its `VERSION` and
shows **Firmware update available** in Settings when a newer release is
published. Firmware older than this feature doesn't answer and is shown as
"unknown (older than 1.4)".

### Packaged Install / Upgrade

Instead of copying files by hand you can build a release archive and use the
installer scripts:

```bash
python3 tools/build_package.py            # writes dist/circuitpython_mouse-device-<date>.zip
```

The zip contains the `CIRCUITPY/` payload (`boot.py`, `code.py`, `lib/`), a
`secret.txt.example`, and both installers. Unzip it on the target machine and run:

```bash
./install.sh                    # Linux/macOS, auto-detects the CIRCUITPY drive
./install.sh /media/$USER/CIRCUITPY
```

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1     # Windows
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Target E:\
```

Both installers copy `boot.py`, `code.py` and `lib/`, **keep an existing
`secret.txt`** (so upgrades don't wipe your CIPHER password), and `sync` on
Linux. The scripts also run straight from a repo checkout (`tools/install.sh`),
using `device/` as the payload. See `tools/INSTALL.md` for details.

Publishing a GitHub release builds this archive automatically
(`.github/workflows/release-package.yml`) and attaches
`circuitpython_mouse-device-<tag>.zip` to the release, so you can just download
it from the Releases page instead of building it yourself.

> Remember: once `boot.py` is installed the drive is hidden — put the dongle in
> maintenance mode first (hold the button 3 s, or send `MAINTENANCE` over BLE).

### Hiding the USB Drive (HID-only mode)

By default a CircuitPython board enumerates as **both** a USB HID device and a
`CIRCUITPY` mass-storage drive. Copying `device/boot.py` onto the board makes it
enumerate as **HID only** — no drive appears when you plug it into a PC.

### Getting the drive back (maintenance mode)

The on-board button **cannot** be used for this: holding it while plugging in
enters the UF2 bootloader (`MDBT50QRX` drive), before CircuitPython — and
therefore `boot.py` — ever runs. Instead the running firmware is asked to bring
the drive back on the next boot:

- **Long-press the button for 3 seconds** while the dongle is running, or
- send the BLE command **`MAINTENANCE`** from the web app.

Either one writes a `maintenance.flag` file and resets the board. `boot.py`
finds the flag, deletes it and leaves the `CIRCUITPY` drive enabled, so the
drive appears a second or two later. Copy your files (or run an installer from
`tools/`), then unplug and re-plug — the flag is already consumed, so the dongle
comes back HID-only.

A short press still toggles the auto-movement; only a press held for 3 s or more
triggers maintenance mode.

> **Note:** `boot.py` only runs on power-up or a hard reset — not on a soft
> reload after saving a file.

### If you can't get into maintenance mode (REPL recovery)

The USB serial console (REPL) stays enabled in both modes, and with the drive
hidden CircuitPython may write to its own filesystem — which is what makes
recovery possible. Note that `enable_usb_drive()` / `disable_usb_drive()` only
work *inside* `boot.py`, so they cannot be called from the REPL.

**Easiest: Thonny.** Install [Thonny](https://thonny.org/), then
*Run → Configure interpreter…* → interpreter **CircuitPython (generic)** →
pick the board's serial port → OK. Press **Ctrl-C** in the Shell pane to
interrupt the running code and get a `>>>` prompt.

**Or a plain terminal.** Find the port first:

```bash
ls -l /dev/serial/by-id/     # stable names, e.g. usb-Raytac_MDBT50Q-RX_...-if00
sudo dmesg -w | grep -i tty  # or watch it appear while you plug the board in
screen /dev/ttyACM0 115200   # exit with Ctrl-A then K   (or: tio /dev/ttyACM0)
```

On Windows the board shows up as a COM port in Device Manager; connect with
PuTTY (Serial, 115200). `Permission denied` on Linux means you are not in the
device's group: `sudo usermod -aG dialout $USER`, then log out and back in.

Press **Ctrl-C** to interrupt `code.py` — easiest during its 10-second startup
delay right after a replug — and at the `>>>` prompt:

```python
import storage, microcontroller
storage.remount("/", readonly=False)   # take write access to the filesystem
open("maintenance.flag", "w").write("1")
microcontroller.reset()                # hard reset: boot.py re-runs and mounts the drive
```

If the installed `boot.py` predates the flag mechanism (or you just want the
drive back unconditionally), delete it instead:

```python
import os, storage, microcontroller
storage.remount("/", readonly=False)
os.remove("boot.py")
microcontroller.reset()
```

A soft reload (Ctrl-D) is not enough — `boot.py` and USB enumeration are only
re-evaluated on a hard reset or power cycle.

As a last resort, double-tap the RESET button to enter the bootloader and
re-flash the `.uf2` firmware (this erases the filesystem).

---

## Usage

### Physical Button

Press the button on the board to toggle the auto-movement on/off. The LED indicates the current state (on = LED lit).

Hold the same button for **3 seconds** to reboot into maintenance mode, which
re-enables the `CIRCUITPY` drive for one boot (see
[Hiding the USB Drive](#hiding-the-usb-drive-hid-only-mode)).

### Bluetooth (BLE UART)

The board advertises a Nordic UART BLE service. You can connect using:

- The **Progressive Web App** (see [Web App](#web-app) section below)
- Any BLE UART app such as [Adafruit Bluefruit Connect](https://learn.adafruit.com/bluefruit-le-connect)

Send the following text commands (terminated with a newline):

| Command         | Action                                                      |
|-----------------|-------------------------------------------------------------|
| `START`         | Enable auto-movement                                        |
| `STOP`          | Disable auto-movement                                       |
| `TOGGLE`        | Toggle auto-movement on/off                                 |
| `MOVE x y`      | Move mouse by x,y pixels (e.g. `MOVE 50 -20`)              |
| `CLICK`         | Left click                                                  |
| `CLICK LEFT`    | Left click                                                  |
| `CLICK RIGHT`   | Right click                                                 |
| `CLICK MIDDLE`  | Middle click                                                |
| `SCROLL n`      | Scroll by n steps (positive=up, negative=down)              |
| `TYPE text`     | Type text via USB HID keyboard with the active layout (e.g. `TYPE Hello World`); characters the layout can't type are skipped |
| `KEY name`      | Press one key by `Keycode` name (e.g. `KEY ENTER`, `KEY SPACE`) |
| `LAYOUT code`   | Switch the keyboard layout: `US` (or `EN`), `IT`, `UK`, `DE`, `FR`, `ES` (Windows layouts); replies `Layout: <code>` or `Layout <code> not available` |
| `LAYOUTS`       | Reply with the installed layouts, e.g. `Layouts: US,IT,UK,DE,FR,ES` |
| `VERSION`       | Reply with the firmware version, e.g. `Version: 2026.10.27` |
| `MAINTENANCE`   | Re-enable the `CIRCUITPY` drive on the next boot and reset (see [Hiding the USB Drive](#hiding-the-usb-drive-hid-only-mode)) |
| `CIPHER <b64>`  | Decrypt an AES-128-CTR payload and type the result (see [Cipher](#cipher)) |

The board re-advertises automatically after a disconnect.

---

## Cipher

The `CIPHER` command lets the web app send sensitive text (e.g. passwords) over BLE without transmitting it in plaintext.

### How it works

- **Encryption:** AES-128-CTR. A fresh random 16-byte IV is generated for every message.
- **Payload format:** `CIPHER <base64(IV + ciphertext)>`
- **Key derivation:** the pre-shared password is UTF-8-encoded and zero-padded/truncated to 16 bytes. Both the device and the app use the same derivation.

### Setup

1. Choose a strong password and write it as the only line in `device/secret.txt`.
2. Copy `secret.txt` to `CIRCUITPY/secret.txt`.
3. Open the **Settings** tab in the web app, enter the same password in the **Pre-shared Key** field, and click **Save** — it is stored in the browser's `localStorage` and persists across sessions.

> **Security note:** AES-128-CTR with a random IV protects against passive BLE sniffing. The password itself is stored in plaintext on the device (`secret.txt`) and in `localStorage` in the browser, so physical access to either device defeats the protection.

---

## Web App

A Progressive Web App (PWA) is included in `app/` to control the device from Android (or any browser with Web Bluetooth support, such as Chrome on Android or desktop Chrome/Edge).

Hosted on GitHub Pages: [danielemarsico.github.io/circuitpython_mouse](https://danielemarsico.github.io/circuitpython_mouse/)

### Features

- Connect / disconnect to the board via BLE
- Buttons for all commands: Start, Stop, Toggle, Click (L/M/R), Scroll
- Move controls: X/Y number inputs and an arrow pad
- **Type Text** — send text to be typed via the USB HID keyboard on the connected PC
- **Cipher Text** — encrypt and send sensitive text using AES-128-CTR; the device decrypts and types it
- **Speech to Keyboard** (Voice tab) — dictate on the phone and the text is typed on the PC (see [Speech to Keyboard](#speech-to-keyboard))
- **Keyboard Layout** (Settings tab) — US, Italian, UK, German, French or Spanish (the list comes from the dongle); saved in `localStorage`, sent on Save and on every connect. The layout must match the OS keyboard layout of the machine the dongle is plugged into. **Layout test** types a sample string so you can check
- Custom command text box — type any raw command and press Send or Enter
- Live log showing sent commands and replies from the device
- Installable on Android as a home screen app (PWA)
- `ble-debug.html` — standalone debug page for testing BLE connectivity and commands

### Tab Layouts

The app has a tab bar with five tabs:

```
[ Mouse ]  [ Cipher ]  [ Trackpad ]  [ Voice ]  [ ⚙ Settings ]
```

#### Mouse Tab

Primary control surface for everyday mouse use.

```
┌──────────────────────────────────┐
│  [ Connect ]                     │  ← BLE connect / disconnect button
├──────────────────────────────────┤
│  Movement                        │
│       ┌──────┐                   │
│       │  ▲   │                   │
│  ┌────┴──────┴────┐              │
│  │  ◄   ●   ►    │              │  ← Arrow pad (MOVE commands)
│  └────┬──────┬────┘              │
│       │  ▼   │                   │
│       └──────┘                   │
├──────────────────────────────────┤
│  Clicks                          │
│  [ Left ]  [ Middle ]  [ Right ] │
├──────────────────────────────────┤
│  Scroll                          │
│  [ Scroll Up ]  [ Scroll Down ]  │
├──────────────────────────────────┤
│  Type Text                       │
│  ┌────────────────────────────┐  │
│  │ text to type…              │  │  ← Textarea
│  └────────────────────────────┘  │
│  [ Type ]                        │
├──────────────────────────────────┤
│  Log                             │  ← Scrollable command log
│  > MOVE 10 0                     │
│  > CLICK LEFT                    │
└──────────────────────────────────┘
```

#### Cipher Tab

Encrypts text with AES-128-CTR and sends it to the device to type.

```
┌──────────────────────────────────┐
│  Cipher Text                     │
│  ┌────────────────────────────┐  │
│  │ sensitive text here…       │  │  ← Plaintext textarea
│  └────────────────────────────┘  │
│  [ Send Cipher ]                 │  ← Encrypts with stored PSK and sends
│                                  │    CIPHER <base64(IV+ciphertext)>
└──────────────────────────────────┘
```

The pre-shared key is configured in Settings and stored in `localStorage`.

#### Trackpad Tab

Finger-trackpad experience. Tap to click; drag to move. Draw Mode holds the mouse button for freehand drawing.

```
┌──────────────────────────────────┐
│  Trackpad                        │
│  [ Draw Mode OFF ]  [Right Click]│  ← Toggle draw mode; one-shot right click
│  ┌────────────────────────────┐  │
│  │                            │  │
│  │   (touch / drag area)      │  │  ← 4:3 trackpad canvas
│  │                            │  │
│  │   tap (< 200 ms) → CLICK   │  │
│  │   drag            → MOVE   │  │
│  │   Draw Mode ON:            │  │
│  │     down → PRESS LEFT      │  │
│  │     up   → RELEASE LEFT    │  │
│  └────────────────────────────┘  │
│  Sensitivity  ──●──────  3       │  ← Range 1–10, multiplies movementX/Y
└──────────────────────────────────┘
```

#### Voice Tab

Speech to Keyboard: dictate, check the text, type it on the PC.

```
┌──────────────────────────────────┐
│  [ Auto ] [ Italiano ] [ English ]│  ← Speech language (not the PC layout)
│  [  Hold to talk · tap to toggle ]│  ← Hold = record while pressed; tap = start/stop
│  ▬▬▬▬▬▬▬▬▬                       │  ← Level meter; recording stops at 60 s
│  recording 0:07                  │
├──────────────────────────────────┤
│  Transcript                      │
│  ┌────────────────────────────┐  │
│  │ editable text…             │  │
│  └────────────────────────────┘  │
│  [ Type it ] [ ↵ Enter ] [ Clear ]│
│  [ Use the raw transcript ]      │  ← Only after an agent cleanup changed it
│  ☐ Type automatically            │
└──────────────────────────────────┘
```

#### Settings Tab

Persists configuration to `localStorage` and applies it to the device on Save.

```
┌──────────────────────────────────┐
│  Keyboard Layout                 │
│  Layout: [ English (US) ▾ ]      │  ← Sent as LAYOUT EN / IT / UK / DE / FR / ES
│  [ Layout test ]                 │  ← Types àèéìòù ç £ € @ # [ ] { } " ' ~ `
├──────────────────────────────────┤
│  Pre-shared Key                  │
│  ┌────────────────────────────┐  │
│  │ ••••••••                   │  │  ← Password input, stored in localStorage
│  └────────────────────────────┘  │
├──────────────────────────────────┤
│  Speech to Keyboard              │
│  Engine: [ DuDu worker ▾ ]       │  ← or browser speech recognition, or on this device
│  Worker URL / API key            │
│  ☐ Agent cleanup  ☐ Trailing space│
│  [ Test connection ]             │  ← GET health check
├──────────────────────────────────┤
│  Jiggle Speed & Range            │
│  Speed (s)  ──●──────  2s        │  ← Range 0.5–30 s (jiggle interval)
│  Range (px) ──●──────  2px       │  ← Range 1–50 px (move amplitude)
├──────────────────────────────────┤
│  Jiggle Path                     │
│  ┌────────────────────────────┐  │
│  │  (draw freehand path here) │  │  ← Canvas 300×150; draws in blue
│  └────────────────────────────┘  │
│  [ Clear ] [ Load SVG ] [Set Jiggle (disabled until path drawn)]
├──────────────────────────────────┤
│  Updates                         │
│  App              2026.10.27-…   │  ← from version.json (dev locally)
│  Dongle firmware  2026.10.25     │  ← VERSION reply on connect
│  Latest firmware  2026.10.27     │  ← firmware/manifest.json
│  [ Update over USB ]             │  ← desktop Chrome/Edge only (Web Serial)
├──────────────────────────────────┤
│  [ Save Settings ]               │  ← Persists all values + sends JIGGLE
└──────────────────────────────────┘
```

**Jiggle Path:** draw a shape freehand or upload an SVG `<path>`. **Set Jiggle** downsamples to ≤ 30 delta pairs and sends `JIGGLEPATH dx1,dy1,...` to the device.

**Updates:** shows the app version, the dongle's firmware version and the
latest published firmware, and updates the dongle over USB (see
[Updating over USB](#updating-over-usb-from-the-web-app-recommended)).

#### Keeping the installed app up to date

The installed PWA never needs to be reinstalled. The service worker revalidates
every file with the server (`cache: 'no-cache'`), and each deploy publishes a
`version.json`. When the app comes back to the foreground (at most every
5 minutes) and finds a newer version, an **Update available → Reload** banner
appears. It never reloads on its own, and it waits while you are dictating or
typing.

---

### Speech to Keyboard

The Voice tab records from the phone's microphone and sends the audio to the
[DuDu worker](https://dudu.officinegenerative.com) (`POST /v1/utterance`, Whisper
speech recognition). The transcript appears in an editable box, and **Type it**
sends it to the dongle as a series of `TYPE` commands.

- **Setup:** Settings → *Speech to Keyboard* → paste your worker API key → **Save** →
  **Test connection**. The worker must allow this site's origin (CORS).
- **Language** (Voice tab) is what you speak. **Keyboard Layout** (Settings) is the PC's
  layout. They are separate: Italian dictation on a PC set to US English types
  `perche` for `perché`, because the US layout has no accented letters.
- **Agent cleanup** (optional) asks the worker to fix punctuation and turn spoken
  commands such as "virgola" or "a capo" into text and Enter. **Use the raw
  transcript** brings back the unedited text.
- **Browser** engine: uses Chrome's built-in speech recognition instead of the worker.
  You don't need a key, but the audio goes to the browser vendor.
- **On this device** engine: transcribes on the device with
  [Cactus Whistle](https://huggingface.co/Cactus-Compute/whistle). No key, no worker, and
  the audio never leaves the device. It downloads an 18 MB model once, then works offline.
  Expect some wrong words in Italian, so check the text. Agent cleanup is not available.
- Text is split into chunks of 60 bytes or less and paced, so long dictations arrive
  complete. Characters the layout can't type are replaced (`è`→`e`) or dropped.
- **Don't dictate passwords.** Use the Cipher tab.

The rules behind this feature are in [RULEBOOK.md](RULEBOOK.md) §5.

### Requirements

- Chrome on Android (or any Chromium-based browser with Web Bluetooth)
- The app **must be served over HTTPS** — Web Bluetooth does not work over plain HTTP

### Self-hosting with Docker

The app is packaged as a Docker container served by nginx. It listens on HTTP port 80 — TLS must be terminated by your reverse proxy (nginx, Traefik, Caddy, etc.), which is required for Web Bluetooth to work.

```bash
# From the repo root
docker compose -f app/docker-compose.yml up -d --build
```

The app is then available at `http://<server-ip>:9090`. Point your reverse proxy to that address and expose it over HTTPS.

### Installing on Android

1. Open the app URL in Chrome
2. Tap the menu → **Add to Home Screen**
3. The app installs like a native app and works offline

---

## Project Structure

```
app/
├── index.html           # UI (buttons, inputs, log)
├── app.js               # Web Bluetooth + command logic
├── voice.js             # Speech to Keyboard (Voice tab)
├── updates.js           # App version + update banner, firmware version, Updates card
├── updater.js           # USB firmware updater (Web Serial raw REPL), loaded on demand
├── version.json         # App version (generated at deploy, not in git)
├── firmware/            # Device files + manifest.json (generated at deploy, not in git)
├── layouts.json         # Typable characters per keyboard layout (generated)
├── about.html           # Project description page
├── ble-debug.html       # Standalone BLE debug/test page
├── manifest.json        # PWA manifest
├── service-worker.js    # Offline caching
├── Dockerfile           # nginx:alpine container
├── nginx.conf           # nginx config (gzip, caching, SPA fallback)
└── docker-compose.yml   # Compose file (port 9090)

tools/
├── build_package.py     # Builds dist/circuitpython_mouse-device-<version>.zip
├── build_firmware_manifest.py # Publishes device files + manifest.json to app/firmware/
├── gen_layout_charsets.py # Regenerates app/layouts.json from the layout sources
├── install.sh           # Linux/macOS installer for a mounted CIRCUITPY drive
├── install.ps1          # Windows (PowerShell) installer
└── INSTALL.md           # Instructions bundled inside the release zip

device/
├── boot.py              # USB setup: HID-only; drive visible for one boot in maintenance mode
├── code.py              # Main CircuitPython script
├── secret.txt           # Pre-shared password for CIPHER command (copy to CIRCUITPY/)
├── firmware/            # Bootloader updater + CircuitPython 10.1.3 (.uf2)
└── lib/
    ├── adafruit_ble/                # BLE + Nordic UART service
    ├── adafruit_hid/                # USB HID (mouse + keyboard)
    ├── adafruit_debouncer.mpy       # Button debouncing
    ├── adafruit_ticks.mpy           # Timing utility
    ├── keyboard_layout_win_{it,uk,de,fr,es}.mpy  # Windows layouts (Neradoc 20250409)
    └── keycode_win_it.mpy           # Italian keycodes
```

---

Enjoy!

---

## Test Suite

Automated browser tests for the web app using [Playwright](https://playwright.dev/) and a mock BLE device — no physical hardware required.

### Structure

```
test/
├── webapp_tests/            # Browser tests for app/
│   ├── package.json
│   ├── playwright.config.js # Auto-starts app on 127.0.0.1:8080 (TEST_PORT), headless Chromium
│   ├── fixtures.js          # Custom Playwright fixture: collects V8 JS coverage
│   ├── report-coverage.cjs  # Converts V8 coverage → Istanbul text report
│   ├── mocks/
│   │   ├── bluetooth-mock.js  # Replaces navigator.bluetooth with NUS device
│   │   └── serial-mock.js     # Replaces navigator.serial with a CircuitPython raw REPL + fake filesystem
│   └── tests/
│       ├── connect.spec.js    #  5 tests: connect, disconnect, enable/disable, log
│       ├── controls.spec.js   # 15 tests: START/STOP/TOGGLE, move, click, scroll, type
│       ├── trackpad.spec.js   #  7 tests: draw mode, right click, tap, press/release
│       ├── jiggle.spec.js     #  8 tests: sliders, localStorage, JIGGLE, canvas, SVG
│       ├── cipher.spec.js     #  5 tests: encrypt, eye toggle, layout, persistence
│       ├── voice.spec.js      # 26 tests: text pipeline, WebM/WAV, worker requests/errors,
│                              #           auto-type, settings, layouts (fake microphone)
│       └── updates.spec.js    # 21 tests: app version + banner, VERSION, firmware manifest,
│                              #           USB updater (changed files only, maintenance, retry)
└── device_test/             # Placeholder for future CircuitPython tests
```

### How it Works

Instead of connecting to a real BLE device, the mock injects a fake Web Bluetooth API stack that simulates a Nordic UART Service device. Every command the app sends (`START`, `MOVE x y`, `CLICK RIGHT`, etc.) is captured in `window.__bluetoothMock.commands`, and tests assert that clicking UI buttons produces the correct BLE payloads.

The app is served locally via Python's `http.server` on `127.0.0.1:8080`, which Playwright auto-starts and stops. Set `TEST_PORT` to use another port. Voice tests use Chromium's fake microphone and intercept the worker with `page.route()`, so they never reach the network.

### Running

```bash
cd test/webapp_tests

# Install dependencies (first time only)
npm install
npx playwright install chromium

# Run all 82 tests
npm test

# Run with browser visible
npm run test:headed
```

### Coverage

Coverage is collected via Chromium's V8 JS coverage API and converted to Istanbul format.

```bash
npm test                      # generates .coverage/*.json
node report-coverage.cjs      # prints text report
```

```
app.js      statements 87.12% (548/629) · branches 100%   (144/144)
voice.js    statements 92.6%  (426/460) · branches 98.57% (138/140) · functions 96.29% (26/27)
updates.js  statements 98.22% (221/225) · branches 93.58% (73/78)   · functions 100% (12/12)
updater.js  statements 96.93% (316/326) · branches 94.39% (101/107) · functions 91.66% (22/24)
```

**Uncovered code**: Copy-to-clipboard (not available in headless), keyboard Enter key shortcuts, and trackpad `pointermove` with real movement deltas (synthetic events carry `movementX/Y = 0`). In `voice.js` the browser speech engine is not covered, because headless Chromium has no speech recognition service. These are expected gaps for a headless test suite without network or clipboard infrastructure.

---

## License

MIT — see [LICENSE](LICENSE) for details.
