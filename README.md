<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/banner-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="./assets/banner-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Tushar Prasad — Cybersecurity, Artificial Intelligence and Software Engineering">
</picture>

I'm Tushar, a **cybersecurity student and developer**. I build defensive security tools, AI assistants and software that automates repetitive work.

I'm learning how to evaluate retrieval-augmented generation (RAG) and design backend services that keep sensitive data out of model prompts.

## Featured projects

### [VoiceOps](https://github.com/tusharop456/VoiceOps) · Voice support assistant

A Python assistant that answers customer questions using Gemini and policy documents. It checks order details against a synthetic dataset and removes personal fields before the model sees the results.

On [52 support questions](https://github.com/tusharop456/VoiceOps/blob/9958bff18627af2e298ab7e271437f718d877290/docs/FINAL_RESULTS_REVIEW.md), the RAG system matched the expected decision **48 times (92.31%)** versus **14 (26.92%)** for the baseline. This measures decision labels only. Answer quality and speech recognition need separate evaluation.

[Download the 43-second demo (MP4)](https://raw.githubusercontent.com/tusharop456/VoiceOps/9958bff18627af2e298ab7e271437f718d877290/demo.mp4)

### [OnionIntel](https://github.com/tusharop456/OnionIntel) · Defensive threat research

A Python tool for tracking changes in threat indicators across sources. It sanitizes HTML before parsing, stores observations locally in SQLite and generates Markdown reports. [Network policy tests](https://github.com/tusharop456/OnionIntel/blob/0260abfe983ade7e2d0dcb3e0f2f9973b304cd1a/tests/test_security.py) check that a failed Tor connection stops the request.

### [GatherWise](https://github.com/tusharop456/GatherWise) · Event planning

A React and TypeScript planner that turns event details into a budget and task list. The Express backend validates Gemini proposals before users can apply them. [Failure tests](https://github.com/tusharop456/GatherWise/blob/922e66e4c57bd57e0a79f0ab91b8fb1a4bd8e8f4/tests/liveAiFailure.test.ts) cover truncated replies, malformed JSON and timeouts.

### [Chess Analyzer](https://github.com/tusharop456/chess-analyzer) · Local game review

Players can review games offline with Stockfish running in a browser worker and games saved in IndexedDB. The TypeScript controller [discards late engine results](https://github.com/tusharop456/chess-analyzer/blob/261abac32104144cd9c07c70a2adf1e3424be039/src/core/__tests__/engineController.test.ts) when a player switches positions mid-search.

## Tools I use

- **Languages** · Python, TypeScript, JavaScript, SQL, Dart
- **Defensive security** · URL validation, HTML sanitization, indicator extraction
- **AI and retrieval** · Gemini, Sentence Transformers, NumPy
- **Backend** · Node.js, Express, FastAPI
- **Web and mobile** · React, Flutter
- **Data storage** · SQLite, IndexedDB, Firestore
- **Development tools** · Git, Vite, npm
- **Testing** · unittest, pytest, Vitest, Playwright

## How I work

I write regression tests for failures such as duplicate support tickets and stale analysis results. I keep evaluation summaries alongside the code so readers can check what each score measures.

## Connect

For questions or a contribution, open an issue on the relevant [GitHub project](https://github.com/tusharop456?tab=repositories).
