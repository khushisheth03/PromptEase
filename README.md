# PromptEase

> A Chrome extension that turns vague inputs into structured, high-quality AI prompts, built for everyone, especially those who find prompting frustrating, cognitively demanding or unfamiliar.

## The problem

A survey of 50+ users found that nearly 4 in 5 people felt that using AI was *more work than the task itself.* A majority of respondents responded that using LLMs was frustrating and that multiple prompts were needed to get the desired output.

The research behind this tool shows that **LLMs are highly sensitive to input morphology** and the way a prompt is structured determines output quality. PromptEase attempts to provide a framework for this, while still under R&D.

## What it does

PromptEase is a Chrome sidebar extension. It works on any webpage alongside any AI tool.

**Flow:**
1. Open the PromptEase sidebar
2. Type your rough idea or question (no formatting needed)
3. The backend extracts key fields: task type, topic, tone, audience, word limit, constraints, desired output
4. If fields are missing or vague, clarification cards appear
5. A structured, refined prompt is generated
6. Copy and paste into any AI tool

**No account. No data stored. Free.**

---

## Architecture

```
Chrome Extension (sidebar)
        │
        ▼
   FastAPI Backend  ←──── Gemini 2.5 Flash (field extraction)
        │
    Rule Engine (context-aware rules per task type)
        │
    Prompt Builder (structured output with role, task, tone, constraints)
```

- Frontend: HTML/CSS/JS Chrome extension with dynamic clarification UI
- Backend: Python FastAPI deployed on Render
- AI model: Google Gemini 2.5 Flash via `google-genai` SDK
- Field extraction returns structured JSON; missing/vague fields trigger a clarification step before the final prompt is built

---

## Installation (Developer Mode)

PromptEase is not yet on the Chrome Web Store. You can install it manually in under 2 minutes.

1. Download or clone this repository
2. Open Chrome → go to `chrome://extensions`
3. Toggle **Developer mode** on (top right)
4. Click **Load unpacked**
5. Select the extension folder (the one containing `manifest.json`)
6. Pin the extension to your toolbar

> Chrome Web Store listing coming soon.

## Research context

PromptEase is the applied output of original research on **how input morphology affects LLM output quality** — including study on prompting behaviour and cognitive load.

Current research directions:
- Sensitivity of different LLMs to structural variations in input
- Bridging the prompting gap by scaffolding (cognitive load reduction)
- Why specific prompts reduce hallucinations: when prompts are precise, the model has less room to assume

> Full paper under progress. It will be linked here on publication.

---

## Features to Add (Roadmap)

- [ ] One-click auto-inject into ChatGPT / Claude / Gemini (remove copy-paste friction)
- [ ] Prompt templates by use case: research, coding, creative writing, emails, academic tasks
- [ ] Chrome Web Store public listing

---

## About

**Khushi Vivek Sheth**
Class XII, Science stream, PCM + CS

- LinkedIn: [linkedin.com/in/khushisheth3](https://linkedin.com/in/khushisheth3)
- GitHub: [github.com/khushisheth03](https://github.com/khushisheth03)
