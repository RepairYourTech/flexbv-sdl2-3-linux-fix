# FlexBV SDL Input Fix (Linux)

**Fixes broken keyboard input (PageUp/PageDown, Numpad issues) in FlexBV on modern Linux distributions.**

## The Problem
FlexBV uses an older version of the SDL2 library. Modern Linux distributions (Arch, Fedora 41+, etc.) often replace native SDL2 with **`sdl2-compat`**, a compatibility layer that runs on top of SDL3. This layer has regressions in how it maps "Logical Keys" (like PageUp) vs "Physical Scancodes" (like Keypad 9), causing navigation keys to fail or misbehave in FlexBV.

## The Solution
This patch installs a known-good, native build of `libSDL2-2.0.so.0` (v2.30) to a local folder and creates a wrapper script. This wrapper forces FlexBV to use this bundled library instead of the system's broken compatibility layer.

**No root required. No system files modified.**

## Installation

1.  Clone this repository (or download as ZIP):
    ```bash
    git clone https://github.com/your-username/flexbv-sdl-fix.git
    cd flexbv-sdl-fix
    ```

2.  Run the installer:
    ```bash
    ./install.sh
    ```

3.  That's it! Launch FlexBV from your application menu or terminal as usual.

## What it does
*   Copies the bundled library to `~/.local/share/flexbv-fix/libs/`.
*   Creates a wrapper executable at `~/.local/bin/flexbv-fixed`.
*   Updates your localized `.desktop` entry (if present) to use the fixed wrapper.

## Manual Usage
If you prefer not to use the installer, you can run FlexBV manually using the library:
```bash
export LD_LIBRARY_PATH="./libs:$LD_LIBRARY_PATH"
export SDL_VIDEODRIVER=x11
/path/to/flexbv
```
