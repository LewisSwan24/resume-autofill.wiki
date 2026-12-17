<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-ai-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-ai-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-ai-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-ai-light.webp" width="880" alt="Local AI. Optional writing help that stays on your computer."></picture>

**English** · [简体中文](本机AI)

The AI features are **all optional** and off the critical path. Recognising and filling fields uses no model at all: it runs on dictionaries, rules and site adapters.

## Three layers, lightest first

| Layer | What it is | What it needs |
|---|---|---|
| 1. Local retrieval | Finds the closest text in your resume and saved answers (BM25) | Nothing |
| 2. Chrome built-in AI | The model behind Chrome's Prompt API | Chrome has downloaded its built-in model |
| 3. Local Ollama | Ollama running on your own computer | Ollama installed, and switched on in the settings |

Pick one of three in the settings: **Local BM25 memory retrieval only** uses layer 1; **BM25 + Chrome Built-in AI (auto)** uses the first two; **Enable local loopback Ollama (127.0.0.1)** uses all three. A layer is used only when the one before it is not enough. Ollama must be `http://127.0.0.1:11434` or `http://localhost:11434`, the only two addresses the extension's CSP allows; any other address is refused.

## What it does

- **Drafting open questions.** For questions like "Why do you want to join us?", the side panel drafts an answer for you to edit. It is never written into the form on its own.
- **Tailoring to a job ad.** Paste a job description to rewrite your self-introduction and experience bullets. Every rewrite goes through a fact guard: a number or year that is not in your resume is flagged, so nothing gets invented.
- **Interview prep.** Builds STAR (situation, task, action, result) outlines from your experience.

## Turning it off

Choose **Local BM25 memory retrieval only** in the settings and no model is called. With Ollama off, the extension contacts no address on the internet or on your computer. The one connection left is a sync you start yourself, straight to your other device.
