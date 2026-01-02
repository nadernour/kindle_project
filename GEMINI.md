# Kindle for Toddler Project - Gemini Context

## Project Overview
This project is dedicated to repurposing a jailbroken Amazon Kindle into an educational and entertainment device for a 3-year-old child. It involves a mix of **resource curation** (books, games) and **software development** (custom scripts, KUAL extensions) to create a simplified, child-friendly user experience.

## Key Technologies & Platform
*   **Hardware:** Amazon Kindle (AdBreak Jailbreak method).
*   **OS:** Linux (Kindle Firmware).
*   **Launcher:** KUAL (Kindle Unified Application Launcher).
*   **Languages:**
    *   **Shell:** Primary method for KUAL extensions (`.sh`).
    *   **Python:** Planned for more complex logic (requires installation via MobileRead packages).
    *   **Lua:** Used for customizing KOReader.
    *   **C++:** Potential for native binary development.

## Directory Structure
*   **`Apps/`**: Destination for educational tools and drawing applications.
*   **`Books/`**: Storage for DRM-free picture books and stories (EPUB, MOBI, PDF).
*   **`DevTools/`**: Documentation and setup guides for the development environment (Cross-compilers, Python).
*   **`Docs/`**: General documentation notes.
*   **`Games/`**: Destination for simple homebrew games (KUAL extensions).
*   **`Resources_List.md`**: A curated list of sources for books, games, and tools.

## Development & Usage Guide

### 1. Development Workflow
Development primarily targets the **KUAL** launcher.
*   **Extensions:** Apps and scripts are packaged as "Extensions" which are folders containing a `menu.json` and shell scripts.
*   **Python:** To run Python scripts, the Python package must be installed on the device (see `DevTools/README.md`).
*   **Native Code:** Compiling C/C++ requires an ARM cross-compiler targeting the Kindle's glibc version. Static linking is recommended.

### 2. Content Management
*   **Formats:** Focus on **DRM-free** content.
*   **Policy:** **STRICT**. Content must align with Arabic Islamic culture or be neutral (Logic, Math, Science). No Christian or secular belief systems (evolution, magic, etc.).
*   **KOReader:** This is the recommended reader application due to its high customizability (kiosk mode, folder locking), making it ideal for toddlers.

## Action Items (Current Status)
The project is currently in the **Initialization Phase**.
*   [x] Directory structure created.
*   [ ] Sourcing and populating `Books/` and `Games/`.
*   [ ] Development environment setup (Python/Toolchain acquisition).
*   [ ] Testing "AdBreak" capabilities.

## Resources
Refer to **`Resources_List.md`** for external links to:
*   Project Gutenberg (Children's Bookshelf).
*   MobileRead Forums (for Jailbreak tools, KUAL, Python packages).
*   KOReader documentation.
