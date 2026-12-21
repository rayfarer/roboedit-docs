---
description: Keep character names, places, and archaic spelling consistent across hundreds of pages—and look up or annotate any word with a right-click.
---

# Book Bible & Right-Click AI Tools

Long books—especially historical fiction, translations, memoirs, and archival works—are full of recurring names, places, and domain terms that OCR can easily misspell inconsistently from page to page (`Golitsin` vs. `Golitsln`, `streltsi` vs. `streltsy`).

RoboEdit solves this with the **Book Bible** and a built-in **Right-Click / Selection Menu** available across both the **OCR Scanner** and the **Chapter Document Editor**.

---

## What Is the Book Bible?

Your book's **Book Bible** is a structured, editable reference sheet stored with your book:

* **Characters:** Canonical spellings of character names and titles.
* **Places:** Cities, estates, rivers, and geographic names.
* **Glossary & Terms:** Historical terms, foreign words, ranks, currency, and recurring vocabulary.
* **Style & Spelling Rules:** Dialect preferences (British vs. American spelling, transliteration rules, punctuation conventions) and era notes.

### How It's Built & Kept Up to Date

1. **Automatic during Cloud Processing:** Stage 2 of Cloud Whole-Book Processing harvests proper nouns across the entire book, detects likely OCR typo clusters, and distills a Book Bible automatically before AI proofreading begins.
2. **One-Click Build from Settings:** Open **OCR Settings** or **Editor Settings → Book Bible** and click **Auto-Build Book Bible** at any time to generate or refresh it from your scanned pages.
3. **Zero-Cost Rolling Context:** As you scan pages interactively, RoboEdit promotes recurring proper nouns and shares the previous page's final two paragraphs as read-only continuity context.
4. **Edit Anytime:** Add, edit, or delete entries manually in **Book Bible** settings—or add words on the fly directly from the right-click menu.

{% hint style="tip" %}
When proofreading with Claude models in Cloud Processing, RoboEdit automatically caches the Book Bible prompt prefix so repeated reads cost a fraction of standard input tokens.
{% endhint %}

---

## Right-Click & Selection Menu

Highlight any word or short phrase in the **OCR Scanner** or **Chapter Document Editor**:

* **Desktop:** **Right-click** the highlighted text to open RoboEdit's selection menu.
  * Right-clicking *without* a selection keeps your browser's normal spellcheck menu.
  * Hold **`Shift + Right-Click`** while text is selected if you ever want to bypass straight to the native browser menu.
* **iPad / Mobile / Toolbar:** Whenever text is highlighted, a glowing **`✨ Word`** (or **`✨`**) button appears right in the editor toolbar so you can open the exact same menu without fighting iOS's native Copy/Paste callout bar.

### Actions in the Selection Menu

| Action | What It Does |
| :--- | :--- |
| **Look up in Book** | Opens the **Book Context** modal showing matching **Book Bible** entries plus **every mention of that word across your scanned pages or chapters**, with highlighted context snippets and one-click **Jump** to any page/chapter. |
| **AI Generate Footnote** | Uses your book title, author, Book Bible, and surrounding paragraph to write a concise scholarly/edition footnote—then inserts the inline superscript and bottom footnote card in exact reading order. |
| **Add to Book Bible (`Char` / `Place` / `Term`)** | One-click chips to save the highlighted word straight into your Book Bible without leaving the page. |
| **Quick Format & Copy** | One-click **Italic**, **Bold**, and **Copy**. |

### Inside the Book Context Modal

When you click **Look up in Book**, you also get:

* **Instant Book Bible matches** for the selected term.
* **Cross-book occurrences** with highlighted snippets and a **Jump** button on every match.
* **Generate AI Context:** Drafts a quick explanation right inside the modal, with a one-click **Insert as Footnote** button if you want to turn it into a reader footnote.
