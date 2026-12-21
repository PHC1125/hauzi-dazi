# Hauzi Dazi

A Monkeytype-inspired Putonghua (Mandarin) Pinyin typing practice app with a clean dark-blue interface.

**Live site:** https://phc1125.github.io/hauzi-dazi/

## Features

- **Multiple practice modes:** `characters` (single character), `words`, `phrases`, `sentences`, `paragraphs`, and a personal `mistakes` review mode.
- **Simplified & Traditional toggle:** Switch displayed Chinese characters instantly without losing your place.
- **Flexible Pinyin validation:**
  - Default **no tones** mode (`nihao`) and optional **tones (1-5)** mode (`ni3hao3`).
  - Accepts `v` or `u:` for `ü` (e.g., `lvse` for 绿色, `nv3er2` for 女儿).
  - Accepts neutral tone syllables with `5`, `0`, or no digit (e.g., `dong1xi`, `dong1xi5`, or `dong1xi0`).
- **Instant feedback:** Typed Pinyin turns **green** when correct and **red** when incorrect, with the correct Pinyin displayed directly underneath wrong answers (plus hover tooltips with meaning).
- **Show Answer button:** Reveals tone-marked Pinyin, numbered Pinyin, and English meaning (marks the item as hinted).
- **Read Aloud hints:** Uses your browser's built-in Putonghua (`zh-CN`) Web Speech API with `1.0x` / `0.7x` speed toggle and optional Auto-Speak (`After word` / `Before word`).
- **HSK filter:** Filter `characters`, `words`, and `phrases` by `all`, `HSK 1-2`, `HSK 3-4`, or `HSK 5-6`.
- **English Meaning Peek & Strict Mode:** Optional settings to show English definitions or require the right Pinyin before advancing.
- **Results & Mistakes Bank:** View WPM, CPM, Accuracy, a speed-over-time chart, and automatically saved trouble words in `localStorage`.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Space` / `Enter` | Submit current word and advance |
| `Backspace` | Delete last typed character |
| `Alt+A` | Read current Chinese word aloud |
| `Alt+S` | Show answer (Pinyin & meaning) |
| `Tab` | Restart session / start next test |
| `Esc` | Close open modal |

## Local Usage

Hauzi Dazi is a single self-contained HTML file with no build step or dependencies. Simply open `index.html` in any modern web browser.
