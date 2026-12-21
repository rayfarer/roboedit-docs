---
description: How formatting, structural headings, footnotes, page continuations, and proofreading conventions work in RoboEdit's WYSIWYG Manuscript Editor.
---

# Proofreading & Formatting Guide

RoboEdit's **Manuscript Editor** is a WYSIWYG (What You See Is What You Get) book editor built specifically for proofreading digitized books. Instead of typing raw Markdown syntax by hand, you format directly with the toolbar or standard keyboard shortcuts—while RoboEdit stores clean, portable Markdown underneath for chapter assembly and EPUB 3 / DOCX export.

{% hint style="info" %}
**Looking for the old Markdown editor?** RoboEdit has retired the raw Markdown editor in favor of the unified WYSIWYG Manuscript Editor across Full Page view, Paragraph Mode, Consolidated Paragraphs, and the Chapter Document Editor. All headings, italics, blockquotes, scene breaks, continuation markers, and edition footnotes render cleanly right on the page.
{% endhint %}

---

## Structural Headings (Book Hierarchy)

Use the **H1**, **H2**, and **H3** toolbar buttons (or type `# `, `## `, `### ` at the start of a line) to mark your book's structure. When you click **Complete Scan**, RoboEdit uses these headings to build your Table of Contents and split your manuscript into chapters.

| Toolbar Button | Structural Role | Example | Export Behavior |
| :--- | :--- | :--- | :--- |
| **H1** | Book / Volume / Part Title | `BOOK ONE` | Top-level Part / Volume divider in TOC & EPUB/DOCX |
| **H2** | Chapter Title | `CHAPTER I` or `I. The Courtyard` | Starts a new chapter in **Contents** and EPUB/DOCX |
| **H3** | Section / Sub-chapter Heading | `1` or `Scene II` | Centered section subheading inside the current chapter |

{% hint style="tip" %}
You can also type `# `, `## `, or `### ` followed by a space at the start of any paragraph and the editor automatically converts that line into a formatted heading.
{% endhint %}

---

## Text Formatting & Typography

| Element | Toolbar / Shortcut | Notes |
| :--- | :--- | :--- |
| **Bold** | **B** button or `Ctrl`/`Cmd + B` | Preserved in EPUB 3 and DOCX export. |
| **Italic** | **I** button or `Ctrl`/`Cmd + I` | Ideal for foreign phrases, book titles, emphasis, and thoughts. |
| **Em Dash (`—`)** | **—** button or `Ctrl`/`Cmd + Alt + -` | Preferred over double hyphens (`--`) for clean book typesetting. |
| **Blockquote** | **Quote** button (or type `> `) | Use for letters, epigraphs, poetry, and long quoted passages. |
| **Scene Break (`* * *`)** | **⋯** button | Inserts an ornamental centered scene break (`* * *`) between scenes. |
| **Undo / Redo** | Toolbar arrows or `Ctrl`/`Cmd + Z` / `Ctrl`/`Cmd + Y` | Full multi-step undo, including atomic footnote inserts and deletes. |

### Quotes & Punctuation

* RoboEdit normalizes inconsistent OCR quotation marks cleanly during proofreading and export.
* Prefer true **em dashes (`—`)** for dialogue interruptions and parenthetical breaks rather than `--` or stray hyphens.

---

## Page Continuations (`…` / `[...]`)

When a paragraph begins in the middle of a sentence from the previous page—or cuts off at the bottom of a page and continues onto the next—RoboEdit represents that page break with a **Page Continuation pill (`…`)**:

* Click the **Page Continuation (`↳`)** button in the toolbar to insert a continuation marker manually.
* You can consolidate split paragraphs automatically during **Cloud Whole-Book Processing**, or manually at any time using the **Consolidate to previous / current page** toolbar buttons.

For the full split-paragraph workflow, see [Split-Paragraph Consolidation](ocr-scanner/split-paragraphs.md).

---

## Footnotes & Edition Symbols

RoboEdit supports both **numbered footnotes** (`1`, `2`, `3`…) and **traditional print-edition symbols** (`*`, `†`, `‡`, `§`, `‖`, `¶`, `**`, `††`), letters (`a`, `b`, `c`…), Roman numerals, or any custom marker.

* **Insert a footnote:** Click the **Superscript (`x²`)** button in the toolbar to pick the next suggested marker, an edition symbol, a number, a letter, or a custom symbol.
* **Change an existing marker:** Click any inline superscript pill or bottom footnote badge to change its symbol/number—both ends update together automatically.
* **Delete a footnote:** Click the **Trash** icon on any footnote card, click **Delete footnote** inside the marker popover, or press **Backspace/Delete** on the inline superscript—both the marker and its footnote card are removed together and remaining footnotes re-sequence automatically.
* **AI Generate Footnote:** Highlight any word or phrase and **right-click** (or tap **`✨`** in the toolbar) to draft a scholarly footnote using your book's context and Book Bible.

See [Footnotes & Edition Symbols](ocr-scanner/footnotes.md) for full details.

---

## Uncertain & Illegible Passages

When RoboEdit's OCR or Cloud Proofreading encounters damaged print, smudged ink, or ambiguous characters:

* **Cloud Flagged Spots:** Cloud Whole-Book Processing automatically flags low-confidence words or passages in the **Flagged** review drawer (`Flag` button in the top bar) so you can inspect them directly against the scanned PDF crop.
* **Manual Markers:** If a word is completely unreadable in the source scan, you can mark it clearly (for example `[illegible]`) and review it later in the Chapter Document Editor.

---

## Typography Controls (Reading Comfort)

Adjust your proofreading view without altering the exported book's formatting:

* **Font Family:** Switch between **System Sans**, **Georgia**, **Merriweather**, **Libre Baskerville**, **Lora**, **Literata**, and **Inter** from the toolbar font picker (or the **`Aa`** menu on mobile). Your choice syncs across the OCR Scanner, Chapter Document Editor, and Book Preview.
* **Font Size & Line Height:** Use **A- / A+** and the **Line Spacing** controls in the toolbar (or **`Aa`** sheet on mobile). Preferences are saved automatically.
