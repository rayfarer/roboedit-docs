---
description: How RoboEdit stitches sentences that break across PDF pages—automatically in the cloud or interactively in the OCR Scanner.
---

# Split-Paragraph Consolidation

In printed books, paragraphs routinely start at the bottom of one page and finish at the top of the next. RoboEdit handles cross-page paragraphs cleanly so your final EPUB and DOCX never have awkward mid-sentence breaks.

---

## Automatic Consolidation (Cloud Processing)

When you run **Process Entire Book (Cloud)**, you can choose how split paragraphs should be stitched:

| Setting | Behavior |
| :--- | :--- |
| **Prev** *(Recommended)* | Merges the continued text onto the **previous page** (where the paragraph started), leaving a synced **Consolidated to page N** view on the source page. |
| **Next** | Merges the opening half forward onto the **next page**. |
| **Off** | Leaves `[...]` continuation markers untouched so you can review and consolidate manually. |

---

## How Consolidated Paragraphs Look in the OCR Scanner

When a paragraph spans pages (for example, starting on page 14 and finishing on page 15):

* **On the destination page (e.g., Page 14):** You'll see a **Consolidated Here** chip paired with cropped PDF views of both the bottom of Page 14 and the top of Page 15, right beside the unified paragraph editor.
* **On the source page (e.g., Page 15):** You'll see a **Consolidated to page 14** header above the page editor—expanded by default so you can verify or edit the joined paragraph right in place, with a **Hide / Show** toggle if you want to tuck it away while working on the rest of Page 15.

{% hint style="info" %}
Edits made inside a **Consolidated to page N** editor automatically sync back to the destination page, so both pages always stay consistent.
{% endhint %}

---

## Manual Consolidation (Consolidate Paragraph Modal)

If a split paragraph wasn't stitched automatically (for example, during single-page scanning):

1. Place your cursor in the split paragraph (or ensure it starts/ends with the **`…`** continuation marker).
2. Click **Consolidate onto previous page (`⇤`)** or **Consolidate onto current page (`⇥`)** in the editor toolbar.
3. The **Consolidate paragraph** modal opens full-screen:
   * **Left column:** Cropped PDF images of both halves of the paragraph across the page break, plus clean formatted text of the paragraph being moved.
   * **Top right (Preview):** Live formatted preview of the joined paragraph with the exact join seam highlighted in yellow—footnotes (`*`, `†`, `1`) and italics render cleanly rather than as raw markup.
   * **Bottom right (Editor):** Full **Manuscript Editor** where any edits update the preview live (including right-click Book Bible lookup and footnote controls).
4. Press `Ctrl`/`Cmd + Enter` (or click **Consolidate**) to save, or press `Esc` to cancel.
