---
description: How RoboEdit tokens work, per-page OCR and AI model rates, Text-to-Speech costs, and subscription plans.
---

# Pricing & Tokens

RoboEdit uses a simple **token** system to cover OCR scanning, AI proofreading, AI footnote generation, and Premium Text-to-Speech (TTS).

{% hint style="tip" %}
**Your tokens never expire.** Unused monthly tokens and top-up token packs roll over month-to-month—so you only pay for what you actually use.
{% endhint %}

---

## Subscription Plans

| Plan | Monthly Token Allotment | Best For |
| :--- | :--- | :--- |
| **Free** | Starter trial tokens | Testing OCR scanning and proofreading on sample pages |
| **Standard** | **150,000** tokens / month | Occasional digitization, short books, and memoirs |
| **Pro** | **500,000** tokens / month | Active authors and publishers digitizing full novels |
| **Institution** | **1,000,000+** tokens / month | Presses, libraries, archives, and high-volume catalogs |

You can upgrade, downgrade, update billing details, or cancel anytime through the Stripe billing portal from **Manage Subscription** inside RoboEdit.

---

## What Consumes Tokens?

### 1. Document AI OCR

* **300 tokens per scanned page** (layout-aware OCR with paragraph bounding boxes for PDF highlighting, Paragraph Mode, and split-paragraph crops).

### 2. AI Proofreading & Cloud Whole-Book Processing

AI proofreading cost is based on the raw tokens processed by the model (roughly **~1,100 raw tokens per standard book page**) multiplied by the model's rate:

| Provider | Model | Multiplier | Notes |
| :--- | :--- | :---: | :--- |
| **Gemini** | **Gemini 3.5 Flash** *(Recommended)* | **1×** | Fast, accurate everyday OCR cleanup |
| **Gemini** | Gemini 3.1 Flash-Lite | **1×** | Ultra-fast and economical for long manuscripts |
| **Gemini** | Gemini 3.1 Pro / Gemini 2.5 Pro | **2×** | Deep reasoning for archival scans & dense footnotes |
| **OpenAI** | **GPT-6.1 Terra** *(Recommended)* | **1×** | Fast, natural book proofreading |
| **OpenAI** | GPT-6 Luna | **1×** | High-volume economy model |
| **OpenAI** | GPT-6.2 Sol | **2×** | Balanced flagship for nuanced edits |
| **OpenAI** | GPT-6.3 Astra | **4×** | Maximum reasoning depth for degraded texts |
| **Claude** | Claude Haiku 5.5 | **1×** | Fastest, lowest-cost Claude for clean print |
| **Claude** | **Claude Sonnet 5.5** *(Recommended)* | **2×** | Strong literary voice preservation |
| **Claude** | Claude Opus 5.5 / Fable 5.2 | **5×** | Flagship nuance for historical & archaic works |

* **Estimate before you run:** The **Process Entire Book (Cloud)** dialog always calculates and displays your exact estimated OCR + AI token cost for your chosen page range and model before starting.
* **Prompt Caching Savings:** When running Cloud Processing with Claude models, RoboEdit automatically caches the Book Bible system prompt so cached input reads are billed at **0.1×** instead of full input cost.
* **Safe Pause on Zero Balance:** If a Cloud job runs out of tokens partway through a book, every completed page is saved and the job pauses cleanly—top up tokens anytime to continue from where it left off.

### 3. Right-Click AI Tools & Book Bible

* **Look up in Book** (searching Book Bible + all scanned pages/chapters): **Free** (0 tokens).
* **Add to Book Bible** / manual editing: **Free** (0 tokens).
* **AI Generate Footnote** & **Auto-Build Book Bible:** Billed at standard AI model token rates for the short prompt and response.

### 4. Text-to-Speech (TTS)

| TTS Engine | Cost | Details |
| :--- | :--- | :--- |
| **Browser Default** | **Free** (0 tokens) | Uses your browser's built-in speech engine (Chrome, Edge, Firefox, Safari). |
| **Premium TTS** | **8 tokens per character** | Studio-quality neural voice audio with synchronized word-level highlighting. Every character (including spaces and punctuation) counts toward the character total. |
