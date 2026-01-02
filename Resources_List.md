# Resources List

## Children's Books (DRM-Free)
**Criteria:** Focus on Arabic Islamic culture, Logic, Math, and Science. Avoid Christian or secular belief systems.

*   **Hindawi Foundation (Arabic):**
    *   *Search Term:* "Hindawi Children's Books"
    *   *Description:* High-quality Arabic books, often focusing on science, literature, and culture.
*   **Project Gutenberg (filtered):**
    *   *Strategy:* Search for "Science", "Math", "Nature", or specific logic puzzles. Avoid fairy tales with incompatible religious themes.
*   **Archive.org:**
    *   *Search Term:* "Arabic Children Books", "Islamic Children Stories", "Math for Kids".
    *   *Description:* Vast collection of scanned books. Requires careful curation.
*   **Custom Creation:**
    *   *Tool:* Create simple PDF/EPUBs from sourced Islamic stories or educational math/logic materials.

## Games & Apps (KUAL / Homebrew)
*   **KOReader (Highly Recommended):**
    *   *Why:* Best for toddlers. Supports "locking" folders (kiosk mode), disabling menus, and highly customizable text rendering.
    *   *Formats:* EPUB, PDF, CBZ (comics).
*   **MobileRead Forums - KUAL Extensions:**
    *   *Search Term:* "MobileRead KUAL games list"
    *   *Key Collections:*
        *   "25 Simple Puzzle Games" (check MobileRead threads).
        *   "Gnome Chess" port.
        *   "Sudoku" / "TicTacToe" / "Connect 4".
*   **Drawing:**
    *   *Search Term:* "Kindle minimal drawing app MobileRead" or "xtestlab126".
    *   *Note:* Simple drawing apps are rare but exist as shell script wrappers around test binaries.

## Development Tools (To Be Acquired)
*   **Python:**
    *   *Source:* MobileRead Forums (search "Python 3.11 for KUAL").
    *   *Note:* Check firmware version. If > 5.16.x, look for "HF" (Hard Float) builds.
*   **Toolchain (C++):**
    *   *Option 1 (Easiest):* `koxtoolchain` (used by KOReader).
    *   *Option 2 (Generic):* Linaro ARM Toolchain (ensure compatibility with Kindle's glibc).
    *   *Option 3:* Unofficial Kindle SDK (Meson build system).
