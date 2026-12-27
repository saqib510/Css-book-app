# Fabby 2.0 (Kitab Sathi)

Fabby is a continuously-listening Android AI voice assistant (`com.saqib.kitab`):
say **"Fabby"** or **"Conda"**, then talk — including over a Bluetooth neckband.
It answers from your imported PDF books (multi-book library, page-accurate
sources), keeps notes/word-meanings/revision points, holds a live Gemini voice
conversation, and can research current information online when needed.

## Deliverable

**`KitabSathi.zip`** (repo root) is the complete updated Android project.
The unchanged GitHub Actions workflow (`.github/workflows/build.yml`) extracts
this zip, downloads the Vosk voice model, and builds the debug APK artifact.
Keep exactly one zip at the root; do not edit the workflow.

## Docs

- `AGENT_HANDOFF.txt` — full architecture, prefs-key contract, build/test steps,
  limitations, and safe-modification rules for the next agent/human.
- `FABBY_2_VERIFICATION_REPORT.txt` — what was verified, how, and what still
  needs a real device (wake words, neckband buttons, Live audio, PDFBox build).

Both files are also inside `KitabSathi.zip`.
