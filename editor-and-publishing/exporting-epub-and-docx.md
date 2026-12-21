---
description: Export finished manuscripts to publication-ready EPUB 3 (Kindle, Apple Books, Kobo) and Microsoft Word (DOCX).
---

# Exporting to EPUB 3 & DOCX

When your chapters are proofread and verified in **Book Preview**, open the **Export** dialog from **Contents** to compile your finished edition.

---

## EPUB 3 Export (`.epub`)

RoboEdit builds standards-compliant **EPUB 3** packages ready to upload to Amazon Kindle Direct Publishing (KDP), Apple Books, Kobo, Barnes & Noble Press, or any modern e-reader:

* **Automatic Table of Contents:** Generates both EPUB 3 `nav.xhtml` and legacy NCX navigation from your **H1 (Part)**, **H2 (Chapter)**, and **H3 (Section)** hierarchy.
* **Typography & Structure:** Preserves bold, italics, em dashes, blockquotes, centered ornamental scene breaks (`* * *`), and book-style paragraph indentation (first paragraph after a heading or scene break flush left; subsequent paragraphs cleanly indented).
* **Pop-Up Footnotes:** Emits semantic EPUB 3 `epub:type="noteref"` links paired with `<aside epub:type="footnote">` notes—preserving exact edition symbols (`*`, `†`, `‡`, `§`) even when symbols repeat across pages inside the same chapter.
* **Metadata & Cover:** Embeds your book title, author, language, and cover image cleanly into the OPF package.

---

## Microsoft Word Export (`.docx`)

Need a print-layout manuscript for Vellum, Atticus, InDesign, or an editorial copyedit? Export directly to **`.docx`**:

* **Clean Styled Hierarchy:** Maps Part titles, Chapter titles, Section headings, body paragraphs, blockquotes, and scene breaks to consistent Word styles.
* **Smart Footnote Handling:**
  * **Numbered footnotes (`1`, `2`, `3`…)** export as native Microsoft Word footnotes so they reflow seamlessly at the bottom of printed pages.
  * **Edition-symbol footnotes (`*`, `†`, `‡`, `§`…)** preserve their exact printed superscript symbols linked to clean chapter-end notes so Word never silently overwrites your edition symbols with numbers.

---

## Pre-Export Checklist

Before publishing your final file:

1. Check the **Flagged** count in the OCR Scanner to make sure no uncertain OCR spots remain unresolved.
2. Spot-check your **Table of Contents** in **Contents** to verify every Part (`H1`) and Chapter (`H2`) heading split where expected.
3. Open **Book Preview** on a chapter with footnotes and scene breaks to confirm markers and spacing look right in both **E-Reader** and **Paperback** views.
