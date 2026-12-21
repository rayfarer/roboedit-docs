---
description: Digitizing numbered footnotes and traditional print-edition symbols (*, †, ‡, §, ‖, ¶), editing markers, auto-ordering, and paired deletion.
---

# Footnotes & Edition Symbols

Printed books use a wide variety of footnote styles—especially classic, historical, and scholarly editions that mark notes with typographic symbols (`*`, `†`, `‡`, `§`) rather than sequential numbers. RoboEdit preserves the **exact footnote markers** of the edition you're digitizing all the way from OCR through EPUB 3 and DOCX export.

---

## Supported Footnote Styles

* **Edition Symbols:** `*`, `†`, `‡`, `§`, `‖`, `¶`, `**`, `††`
* **Numbered:** `1`, `2`, `3`, …
* **Lettered:** `a`, `b`, `c`, …
* **Custom Markers:** Roman numerals (`i`, `ii`, `iii`), double daggers (`‡‡`), or any custom short marker up to 6 characters.

During **Cloud Processing**, **Single Page Scan**, and **Autoscan**, RoboEdit automatically detects and preserves the printed marker used on each page (including normalizing OCR bullet artifacts like `•` into `*`).

---

## Inserting a Footnote

1. Place your cursor where the inline superscript should appear.
2. Click the **Superscript (`x²`)** button in the toolbar to open the **Insert Footnote** picker:
   * **Next:** Automatically suggests and sequences the next marker matching the style already on the page/chapter.
   * **Edition Symbols:** One-click buttons for `*`, `†`, `‡`, `§`, `‖`, `¶`, `**`, `††`.
   * **Number / Letter:** Quick-insert the next number or lowercase letter.
   * **Custom:** Type any custom marker (such as `i`, `ii`, `‡‡`) and click **Add**.
3. Type your footnote text in the editable footnote card at the bottom of the page or chapter.

### Automatic Reading-Order Placement

If you insert a footnote **before** existing footnotes on a page or chapter (either via **AI Generate Footnote** or the **`Next`** button):

* Its bottom footnote card is inserted in the **exact matching reading-order slot** in the footnote list—never blindly appended to the end.
* Uniform numbered footnotes (`1, 2, 3…`), non-repeating page symbols (`*, †, ‡…`), and letters (`a, b, c…`) automatically re-sequence in reading order so markers stay aligned from top to bottom.
* In multi-page chapters where per-page edition symbols repeat (`*`, `†`, `*`, `†`), other pages' symbols are left intact while the new footnote card still slots into the exact right position.

---

## Editing an Existing Footnote Marker

Need to change a footnote from `1` to `*` or from `*` to `†`?

1. Click **either** the inline superscript marker in the text **or** the colored badge on the left of the bottom footnote card.
2. Pick the new edition symbol, number, letter, or custom marker in the popover.
3. **Both** the inline superscript and its paired bottom footnote card update atomically in a single undoable step.

When clicking an inline superscript, you can also click **Jump ↓** in the popover header to scroll straight to its bottom footnote card.

---

## Deleting a Footnote

You can delete a footnote in **three** ways—all of them remove **both** the inline superscript and its paired bottom footnote card together, re-sequence remaining uniform footnotes, and undo cleanly with `Ctrl`/`Cmd + Z`:

1. **Trash icon on the footnote card:** Hover over (or tap on touch devices) the right edge of any footnote card at the bottom and click the trash icon.
2. **Marker popover:** Click any inline superscript or bottom badge and click **Delete footnote**.
3. **Keyboard Backspace / Delete:** Delete an inline superscript marker in the text with `Backspace` or `Delete`—its paired footnote card at the bottom is automatically removed too (and vice versa if you delete a footnote card directly).

---

## How Footnotes Export

* **EPUB 3:** Every footnote exports with its exact marker (`*`, `†`, `1`, etc.) using semantic EPUB 3 `epub:type="noteref"` / `<aside epub:type="footnote">` markup for native pop-up footnotes on Kindle, Apple Books, and Kobo—even when symbols like `*` repeat across pages in the same chapter.
* **DOCX (Microsoft Word):** Numbered footnotes export as native Word footnotes; edition-symbol footnotes (`*`, `†`, `‡`, …) preserve their exact superscript symbols linked cleanly to chapter-end notes so Word never overwrites your symbols with numbers.
