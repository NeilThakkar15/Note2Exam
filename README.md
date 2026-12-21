# Note2Exam

## Overview

Most AI study tools shorten long notes into slightly shorter notes. Reading a summary feels productive, but it rarely tests whether you can apply concepts under exam pressure.

**Note2Exam** is a lightweight, browser-first web prototype that takes raw study material and generates three structured study views in one pass:

1. **Scenario-Based Question Bank** (`1M`–`5M`) with **Self-Test Mode** enabled by default
2. **Revision Cheatsheet** with a walkthrough overview, monospace rule/formula cards, and a definitions table
3. **Interactive Mind Map** with a collapsible, 4-level visual hierarchy

Built as a single HTML file with no backend server, no build step, and a bring-your-own Gemini API key stored strictly in your browser's `localStorage`.

---

## Key Features

### 1. Home — Flexible Input & Instant Samples
- **Paste raw text** with a live word/character counter and one-click `Clear`.
- **Attach textbook photos or PDFs** via file picker, drag-and-drop, or `Ctrl+V` clipboard paste.
- **Built-in sample chapters** for one-click testing:
  - *C Pointers & Memory*
  - *Electrostatics & Gauss's Law*
  - *Photosynthesis & Respiration*
- **API & Engine Settings modal** for managing your Gemini API key locally in the browser (`localStorage`).

### 2. Questions — Examination Question Bank
- Generates **real-life scenario questions** instead of generic textbook definitions.
- **Self-Test Mode ON by default** — answers and explanations remain hidden behind `Reveal Answer` until you attempt recall first.
- Live progress tracker (`Reviewed: X / Y`) with `Reveal All` and `Hide All` controls.
- Filter by **marks** (`All`, `1M`, `2M`, `3M`, `4M`, `5M`), **question type** (`All Types` — including Fill in the Blanks, MCQ, Short Answer, Numerical / Practice, Picture / Diagram-Based, and Long Answer), and **keyword search**.
- One-click **Print / Export**.

### 3. Cheatsheet — Revision Cheatsheet
- **Complete Chapter Summary:** Structured Chapter Overview, Key Takeaways, and Study & Practice Action Items.
- **Formula & Rules Cheatsheet:** High-contrast dark monospace cards paired with concise exam explanations.
- **Keywords & Must-Remember Facts:** Two-column table of core terminology and crisp exam definitions.
- Dedicated **Print Cheatsheet** button.

### 4. Mind Map — Interactive Hierarchy
- Concise 4-level tree: **Chapter → Main Topics → Sub-Topics → Key Takeaways**.
- Curved, color-coded SVG branches with short, scannable labels.
- Click any branch node to collapse or expand subtrees.
- Toolbar controls: `Zoom In (+)`, `Zoom Out (-)`, `Reset View`, `Expand All`, `Collapse All`, and `Print Mind Map`.

---

## Demo Walkthrough: Foundations of C Programming & Systems Architecture

In the 40-second demo recording, pasting **1,053 words** of C Programming & Systems Architecture notes produced the following in a single `Gemini 3.8 Flash` request:

| View | Generated Output |
| :--- | :--- |
| **Questions** | **15 scenario-based questions** (`1M`–`5M`, 7 question types), including choosing `calloc()` over `malloc()` in a flight controller, testing bit 3 of a 32-bit hardware status register with bitwise `&`, retaining an interrupt counter with `static`, spotting missing `'\0'` termination in an automotive dashboard formatter, mapping a stack-overflow memory layout, crash-safe `FILE` logging (`"w"` vs. `"wb"` and `fclose()`), and tracing the 4-stage compilation pipeline. |
| **Cheatsheet** | Complete overview, key takeaways, study action items, **5 monospace rule cards** (compilation pipeline, pointer arithmetic scaling, array offset calculation, `struct` size lower bound, `union` footprint), and **12 key terms** (`Compilation Pipeline`, `Static Typing`, `Bitwise Operators`, `Call by Value`, `Stack Segment`, `Heap Segment`, `Storage Class`, `Pointer`, `Memory Leak`, `Dangling Pointer`, `Structure Padding`, `FILE Pointer`). |
| **Mind Map** | **6 collapsible branches**: *Build Pipeline*, *Types and Operations*, *Control and Functions*, *Memory Organization*, *Pointers and Dynamic Memory*, and *Structures and Streams*. |

---

## Tech Stack & Architecture

- **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (single-file prototype)
- **AI Engine:** Google Gemini API (`gemini-3.8-flash` via REST `fetch`)
- **Output Reliability:** Strict JSON `responseSchema` enforcement ensures every tab populates deterministically from one API call without fragile markdown scraping.
- **Key Storage:** Client-side only via browser `localStorage` (`note2exam_gemini_api_key`) — your API key is sent directly from your browser to the Gemini endpoint and never passes through a third-party server.

```text
Text / Image / PDF Input
          │
          ▼
   note2exam.html (Browser)
          │  REST fetch + local API key
          ▼
   Gemini 3.8 Flash API (strict JSON responseSchema)
          │
          ▼
   Structured JSON Payload
     ├──► Questions Tab (Self-Test Bank + Filters)
     ├──► Cheatsheet Tab (Summary + Rule Cards + Terms)
     └──► Mind Map Tab (Interactive 4-Level SVG Tree)
