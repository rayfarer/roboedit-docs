---
description: Proofread one paragraph at a time with cropped PDF views, listen with Read-Aloud TTS, and speed through pages with keyboard shortcuts.
---

# Paragraph Mode, TTS & Keyboard Shortcuts

Proofreading an entire book goes dramatically faster when you pair visual scanning with focused paragraph views, audio read-aloud, and keyboard navigation.

---

## Paragraph Mode

When a page has stored OCR paragraph geometry (captured automatically by Document AI OCR and Cloud Processing), a **PDF | Paragraph** toggle appears in the OCR Scanner header:

* **PDF (Full Page):** Shows the full PDF page beside the full-page Manuscript Editor. Clicking any paragraph in the editor highlights the matching paragraph on the PDF in yellow so you can verify lines at a glance.
* **Paragraph Mode:** Zooms the top half directly onto the **single paragraph crop** from the original PDF, paired with an editor scoped to just that paragraph underneath.
  * Step cleanly paragraph-by-paragraph across the page (and smoothly onto the next page).
  * Merge an accidentally split paragraph up into the previous paragraph with `Ctrl`/`Cmd + Alt + ↑`.
  * Run paragraph-scoped AI formatting with `Ctrl`/`Cmd + Alt + E`.

---

## Read-Aloud Text-to-Speech (TTS)

Listening to your proofread text while watching the original PDF scan is one of the fastest ways to catch dropped words, OCR swaps (`rn` vs. `m`, `he` vs. `be`), and awkward punctuation.

* Click the **Play (`▶`)** button in the top bar (or press `Ctrl`/`Cmd + Alt + R`) to enter **Reading Mode** with word-by-word highlighting.
* Choose between two TTS engines in **OCR Settings**:
  * **Browser Default (Free):** Uses your browser's native speech synthesis at zero token cost. Works in Chrome, Edge, Firefox, and Safari with adjustable playback rate.
  * **Premium TTS (Paid):** High-clarity neural voice audio with synchronized word-level timestamps (**8 tokens per character**).

---

## Keyboard Shortcuts

### Formatting & Editing (Manuscript Editor)

| Shortcut | Action |
| :--- | :--- |
| `Ctrl`/`Cmd + B` | Bold selected text |
| `Ctrl`/`Cmd + I` | Italicize selected text |
| `Ctrl`/`Cmd + Alt + -` | Insert em dash (`—`) |
| `Ctrl`/`Cmd + Z` | Undo (atomically undoes footnote inserts, renames, and deletes) |
| `Ctrl`/`Cmd + Y` / `Ctrl`/`Cmd + Shift + Z` | Redo |
| `Right-click` *(with text selected)* | Open RoboEdit Selection Menu (Look up in Book, AI Footnote, Book Bible) |
| `Shift + Right-click` | Bypass directly to browser native context menu |

### Navigation & Scanning (OCR Scanner)

| Shortcut | Action |
| :--- | :--- |
| `Ctrl`/`Cmd + Enter` | Scan current page (or confirm inside the Consolidate modal) |
| `Ctrl`/`Cmd + E` | Focus the Manuscript Editor |
| `Ctrl`/`Cmd + Alt + R` | Toggle Read-Aloud / Reading Mode |
| `Ctrl`/`Cmd + Alt + ←` / `→` | Previous / Next page (Full Page view) or Previous / Next paragraph (Paragraph Mode) |
| `Ctrl`/`Cmd + Alt + P` | Toggle between Full Page and Paragraph Mode |
| `Ctrl`/`Cmd + Alt + ↑` | Merge current paragraph with previous paragraph *(Paragraph Mode)* |
| `Ctrl`/`Cmd + Alt + E` | Run AI formatting on current paragraph *(Paragraph Mode)* |
| `Esc` | Cancel / close active dialog or popover |
