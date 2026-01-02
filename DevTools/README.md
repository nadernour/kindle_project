# Development Setup Guide

## 1. Python Environment
To run Python scripts (and potentially PyGame-like simple apps if supported):
1.  **Download:** Search MobileRead for "Python 3.x for Kindle".
    *   *Note:* Ensure you choose the correct version for your firmware (SoftFloat vs HardFloat/HF). Firmware 5.16+ usually needs HF.
2.  **Install:**
    *   Place the downloaded `.bin` file into the `mrpackages` folder on your Kindle USB drive.
    *   Open KUAL on the Kindle -> Helper -> Install MR Packages.
3.  **Usage:**
    *   Python is usually installed to `/mnt/us/python3` or similar.
    *   You can invoke it via shell scripts in KUAL extensions: `/mnt/us/python3/bin/python3 my_script.py`.

## 2. C++ / Native Development
To build custom native apps:
1.  **Toolchain:** You need an ARM cross-compiler.
    *   **Recommended:** `koxtoolchain` (from KOReader project) is robust.
    *   **Alternative:** Generic `arm-linux-gnueabi-gcc`.
2.  **Linking:**
    *   Kindle's OS (Linux) uses an older `glibc`.
    *   **Safest:** Link statically (`-static`) to avoid version mismatches.
    *   **Dynamic:** If linking dynamically, ensure your toolchain targets the specific `glibc` version on the Kindle (check via `ssh` and `ldd --version`).

## 3. KOReader (Lua)
*   KOReader is written mostly in Lua.
*   You can modify it by editing Lua files directly on the device (in `.adds/koreader`).
*   Great for tweaking the UI for your child without recompiling.
