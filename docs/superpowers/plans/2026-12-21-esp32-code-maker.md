# ESP32 Code Maker Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an offline Python desktop app that adds/removes ESP32 sketch code as users tick features, without requiring them to write C++.

**Architecture:** Keep a pure sketch generator separate from the Tkinter interface. The GUI collects checkboxes, GPIO values, and a caption, then regenerates a complete sketch preview whenever a setting changes.

**Tech Stack:** Python 3.10+, Tkinter, unittest; standard library only.

**Spec:** `docs/superpowers/specs/2026-12-21-esp32-code-maker-design.md`

## Global Constraints
- Python 3.10+; standard library only.
- Target ESP32 boards using Arduino core.
- Pin entries are GPIO numbers, not board-specific Dx aliases.
- Do not claim the app uploads firmware; it generates and saves an `.ino` sketch.

## Review Focus
- No features selected: preview must explain that no sketch features are selected and must not emit unrelated feature code.
- Invalid or blank GPIO input: generation must fail with a clear validation message, not crash.
- LED-only selection: only LED setup/output code is emitted.
- Button-only selection: only button input/serial reporting code is emitted.
- Button-controls-LED selected without both components: control option must be ignored or unavailable, never emit undefined identifiers.

---

### Task 1: Testable ESP32 sketch generator

**Files:**
- Create: `esp32_maker.py` (generator functions first; GUI added in Task 2)
- Create: `tests/test_esp32_maker.py`

**Interfaces:**
- `generate_sketch(*, led_enabled: bool, led_gpio: str, button_enabled: bool, button_gpio: str, button_controls_led: bool, caption: str = "") -> str`
- Raise `ValueError` with a readable message for invalid required GPIO values.
- Use GPIO 2 as the default LED pin and GPIO 4 as the default button pin in the GUI.

- [ ] **Step 1: Write failing unit tests** for no features, LED-only, button-only, both with momentary button control, caption inclusion, and invalid GPIO values.
- [ ] **Step 2: Run** `python -m unittest discover -s tests -v`; confirm the new generator tests fail because the function is not implemented.
- [ ] **Step 3: Implement** `generate_sketch` using small feature-specific sections. LED-only must define and initialize the LED output. Button-only must configure `INPUT_PULLUP` and report presses over Serial. Combined control must turn the LED on while the button is pressed and off when released.
- [ ] **Step 4: Run** `python -m unittest discover -s tests -v`; all generator tests must pass.
- [ ] **Step 5: Commit** the generator and tests.

### Task 2: Tkinter live builder

**Files:**
- Modify: `esp32_maker.py`
- Modify: `tests/test_esp32_maker.py` only if a pure helper needs extra coverage.

**Interfaces:**
- `main() -> None` starts the desktop app.
- Keep UI construction under `if __name__ == "__main__":` so tests can import the generator without opening a window.

- [ ] **Step 1: Add a test** for any extracted helper that determines whether the button-controls-LED option is active only when LED and button are both enabled.
- [ ] **Step 2: Run** the unit tests and confirm the new helper test fails.
- [ ] **Step 3: Implement** a Tkinter window with LED and button checkboxes, GPIO entry fields, optional button-controls-LED checkbox, caption field, live read-only code preview, Copy Code button, and Save .ino button. Every checkbox or entry change refreshes the preview. Show validation errors clearly.
- [ ] **Step 4: Run** `python -m unittest discover -s tests -v` and manually launch `python esp32_maker.py` on a desktop to check toggling, live preview, copy, and save.
- [ ] **Step 5: Commit** the GUI.

### Task 3: Beginner guide

**Files:**
- Create: `README.txt`

- [ ] **Step 1: Write** concise Persian and simple-English usage instructions: install Python, run `python esp32_maker.py`, select features, enter GPIO numbers, copy/save the sketch, and upload it using an ESP32-compatible Arduino toolchain.
- [ ] **Step 2: Verify** filenames and commands match the actual app; clearly state that users do not need to write C++ but still need a supported tool to upload the generated `.ino` file.
- [ ] **Step 3: Commit** the guide.

### Final verification
- Run `python -m unittest discover -s tests -v`.
- Check that importing `esp32_maker` does not open a Tkinter window.
- Inspect generated sketches for each feature combination and confirm no disabled feature's code remains.
- Confirm README instructions and saved extension are accurate.
