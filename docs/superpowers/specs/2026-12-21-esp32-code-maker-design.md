# ESP32 Code Maker — Design

## Intent
A beginner-friendly Python desktop app for people who want to assemble an ESP32 Arduino sketch by selecting features instead of writing C++ themselves.

## Goals
- Every checked feature contributes its required code to a live preview; unchecking it removes that code.
- MVP features: LED, push button, and optional button-controls-LED behavior.
- Let users set GPIO numbers explicitly and validate them.
- Show a short project caption; copy the generated sketch and save it as a `.ino` file.
- Include a plain-text guide for users who do not know C++.

## Non-goals
- The app will not flash/upload firmware to the ESP32 in this first version.
- It will not guess that a board's printed label (such as D2) always maps to the same GPIO. The UI asks for GPIO number and explains this distinction.
- No third-party Python packages.

## Approaches
1. Tkinter desktop app (chosen): built into Python, lightweight, works offline, and supports checkboxes and live preview.
2. Terminal menu: simpler but less accessible for selecting multiple features and previewing changes.
3. Browser app: more setup and complexity than needed for this small offline utility.

## Design
- Use Python's standard-library Tkinter for the UI.
- Keep sketch generation in a separate pure-Python module so it can be tested without opening a window.
- A checkbox toggles a feature; the preview is regenerated from current selections and pin values.
- MVP code generation emits a complete Arduino-style sketch with setup() and loop(), not disconnected snippets.
- LED-only mode supports an LED output; button-only mode supports button input; when both are enabled, an optional checkbox makes the button control the LED.
- Save the generated sketch as `.ino`; offer copy-to-clipboard.
- README.txt explains running the Python app and how to use the generated sketch. Uploading still requires a compatible ESP32 Arduino toolchain; users do not need to author C++.

## Constraints
- Python 3.10+; standard library only.
- Target ESP32 boards using Arduino core.
- Pin entries are GPIO numbers, not board-specific Dx aliases.
- Use safe, clear defaults and validate pin input before generating code.
