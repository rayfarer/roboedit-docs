---
description: Compare Single Page scanning, in-browser Autoscan, and unattended Cloud Whole-Book Processing.
---

# Scanning Modes & Cloud Processing

RoboEdit offers three ways to run OCR and AI proofreading on your book, depending on whether you're testing settings on one page or digitizing an entire 800-page volume.

---

## Choosing the Right Mode

| Mode | Best For | Tab Must Stay Open? | Auto Book Bible & Global Context? | Auto Split-Paragraph Stitching? |
| :--- | :--- | :---: | :---: | :---: |
| **Scan Page** | Spot-checking settings, rescanning a single tricky page | Yes | Uses your saved Book Bible + previous page context | Manual (`Consolidate` buttons) |
| **Autoscan (in browser)** | Scanning a short range of pages interactively | Yes | Uses your saved Book Bible + rolling context | Optional split handling |
| **Process Entire Book (Cloud)** | Full books & long chapters (10–800+ pages) | **No — safe to close tab** | **Yes — built automatically from the full book** | **Yes — automatic (`Prev` / `Next` / `Off`)** |

---

## 1. Single Page Scan

Click **Scan Page** in the top-left of the OCR Scanner (or press `Ctrl`/`Cmd + Enter`).

RoboEdit runs layout-aware OCR on the current PDF page, optionally proofreads it with your selected AI model using your **Book Bible** and the previous page's final two paragraphs for continuity, and saves the result immediately to your book.

---

## 2. Autoscan (In Browser)

Open the dropdown arrow next to **Scan Page** and choose **Autoscan (in browser)**.

Autoscan steps forward page by page inside your browser tab, letting you watch results appear live and stop at any page. Keep the tab open and awake while it runs.

---

## 3. Cloud Whole-Book Processing (Recommended)

Open the dropdown arrow next to **Scan Page** and choose **Process Entire Book (Cloud)**.

Cloud processing runs a four-stage editorial pipeline on RoboEdit's servers so you can close your laptop or switch tabs and come back to a finished manuscript:

1. **Stage 1 — Batch OCR:** Runs Google Document AI layout OCR across every page in your chosen range, capturing exact paragraph bounding boxes so PDF paragraph highlighting and split-paragraph crops work automatically.
2. **Stage 2 — Style Sheet & Book Bible:** Scans all pages to harvest recurring proper nouns, clusters likely OCR spelling variants (for example, `Golitsin` vs. `Golitsln`), and distills a compact **Book Bible** (characters, places, archaic terms, spelling rules, and chapter-heading conventions).
3. **Stage 3 — AI Proofreading (with Prompt Caching):** Proofreads every page in parallel with your chosen AI provider (**Gemini**, **OpenAI**, or **Claude**) using the Book Bible for book-wide consistency and preserving exact printed footnote symbols (`*`, `†`, `‡`, numbers, etc.).
4. **Stage 4 — Stitch & Flag:** Automatically consolidates split paragraphs across page breaks (according to your chosen direction: **Prev**, **Next**, or **Off**), detects chapter headings, and flags any uncertain spots for quick human review.

### Cloud Processing Options

* **AI Provider & Model:** Choose between **Gemini**, **OpenAI**, and **Claude** models—the dialog shows the exact estimated token cost for your page range before you start.
* **Page Range:** Process the **Entire book** or a **Custom page range** (for example, pages `12–45`), with **Skip already-scanned pages** enabled by default so you never pay twice for completed pages.
* **Split Paragraphs (`Prev` / `Next` / `Off`):**
  * **Prev (default):** Pulls a continued paragraph's second half onto the **previous** page so the complete paragraph stays where it began.
  * **Next:** Pulls the first half forward onto the **next** page.
  * **Off:** Keeps `[...]` markers intact without stitching pages automatically.
* **Two-Column Layout:** Enable for two-column journals, reference works, or archival editions.
* **Custom Instructions:** Add book-specific guidance (for example, *"Preserve British spelling and 19th-century Russian transliterations"*).

{% hint style="info" %}
**Low token balance?** If your token balance is below the full-book estimate, RoboEdit lets you top up directly via **Purchase More Tokens** inside the Cloud Processing dialog. If you start anyway, Cloud Processing saves every completed page as it goes and pauses cleanly if your balance reaches 0—nothing is lost.
{% endhint %}

### Reviewing Cloud Results

When a Cloud job finishes, a completion banner appears at the top of the OCR Scanner showing total pages processed, detected headings/chapters, and any flagged spots:

* Click **Review Flagged** (or the amber **Flagged** button in the top bar) to step through every uncertain item directly against its PDF page.
* Click **Complete & Export** (or **Complete Scan**) whenever you're ready to assemble chapters and export.
