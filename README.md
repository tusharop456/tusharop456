<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/banner-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="./assets/banner-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Tushar Prasad — Cybersecurity, Artificial Intelligence and Software Engineering">
</picture>

I'm **Tushar Prasad**, a cybersecurity student and developer. I build defensive tools, AI assistants and browser applications that automate everyday tasks.

## Featured projects

### [VoiceOps](https://github.com/tusharop456/VoiceOps) · Voice support with retrieval-augmented generation

**Python · Gemini · Sentence Transformers · Gnani**

I built a voice assistant that retrieves support policies and verifies fictional orders. The order tool removes names, contact details and delivery PINs before sending results to the model.

On 52 saved practice questions, the decision matched an accepted label **14/52 (26.92%)** with the baseline and **48/52 (92.31%)** with retrieval. This metric measures neither answer quality nor speech recognition.

<a href="https://github.com/tusharop456/VoiceOps/blob/dd74c41652834acbbd9e5aa5c0b20f251f18bdf1/demo.mp4"><img src="./assets/voiceops.png" width="640" alt="Baseline and retrieval decision matches on the same 52 questions"></a>

[43-second demo](https://github.com/tusharop456/VoiceOps/blob/dd74c41652834acbbd9e5aa5c0b20f251f18bdf1/demo.mp4) · [Baseline](https://github.com/tusharop456/VoiceOps/blob/dd74c41652834acbbd9e5aa5c0b20f251f18bdf1/sample_outputs/benchmarks/revised_final/baseline/summary.json) · [Retrieval](https://github.com/tusharop456/VoiceOps/blob/dd74c41652834acbbd9e5aa5c0b20f251f18bdf1/sample_outputs/benchmarks/revised_final/rag/summary.json)

### [OnionIntel](https://github.com/tusharop456/OnionIntel) · Defensive threat research

**Python · SQLite · pytest**

A missing page can look like a removed threat indicator. I built a comparison that keeps the last usable snapshot when extraction fails. It sanitizes HTML before analysis and stores observations locally for structured reporting.

<a href="https://github.com/tusharop456/OnionIntel/blob/e0cb1d74fb3fe0531fd81a75cc804bdd96b4bc02/docs/assets/walkthrough.mp4"><img src="./assets/onionintel.png" width="640" alt="Synthetic snapshot report separating new, removed, unchanged and inconclusive evidence"></a>

[Offline demonstration](https://github.com/tusharop456/OnionIntel/blob/e0cb1d74fb3fe0531fd81a75cc804bdd96b4bc02/docs/assets/walkthrough.mp4) · [Snapshot tests](https://github.com/tusharop456/OnionIntel/blob/e0cb1d74fb3fe0531fd81a75cc804bdd96b4bc02/tests/test_snapshots.py)

### [Chess Analyzer](https://github.com/tusharop456/chess-analyzer) · Offline game review

**TypeScript · React · WebAssembly · IndexedDB**

Players can import a game, review a blunder and retry the position. Stockfish runs in a browser worker and works offline once the app and engine are cached. I included move history in the evaluation cache so identical boards with different repetition histories stay separate.

<a href="https://github.com/tusharop456/chess-analyzer/blob/584d4ee458512a45682b3a5f06957f48dd22af77/docs/assets/demos/walkthrough.mp4"><img src="./assets/chess-analyzer.webp" width="640" alt="Stockfish highlights the knight capture on f7 and offers a retry drill"></a>

[Game walkthrough](https://github.com/tusharop456/chess-analyzer/blob/584d4ee458512a45682b3a5f06957f48dd22af77/docs/assets/demos/walkthrough.mp4) · [Draw-history tests](https://github.com/tusharop456/chess-analyzer/blob/584d4ee458512a45682b3a5f06957f48dd22af77/src/core/__tests__/searchHistory.test.ts)

### [GatherWise](https://github.com/tusharop456/GatherWise) · Event budgets and timelines

**React · TypeScript · Express · Vitest**

I built a planner that turns event details into a proposed budget and task list. The server validates structured Gemini responses and handles timeouts and malformed replies before a plan can be applied. **The demo uses deterministic sample data.**

<a href="https://github.com/tusharop456/GatherWise/blob/fa7f6592cc809f5161361652427ce605bad918c8/docs/assets/demos/walkthrough.mp4"><img src="./assets/gatherwise.webp" width="640" alt="Sample wedding plan showing planned costs, spending and upcoming tasks"></a>

[Sample walkthrough](https://github.com/tusharop456/GatherWise/blob/fa7f6592cc809f5161361652427ce605bad918c8/docs/assets/demos/walkthrough.mp4) · [Failure tests](https://github.com/tusharop456/GatherWise/blob/fa7f6592cc809f5161361652427ce605bad918c8/tests/liveAiFailure.test.ts)

## Also exploring

- [TechExpo — Child Safety Monitor](https://github.com/tusharop456/techexpo) · A Flutter and FastAPI prototype for reviewing screen time and alerts with synthetic family data.
- [Stadium Companion](https://github.com/tusharop456/stadium-companion) · A React and Firestore prototype with simulated match events, food orders and delivery estimates.

## Technical skills

- **Languages** · Python, TypeScript, JavaScript, Dart, SQL
- **Defensive engineering** · HTML sanitization, indicator extraction, access control
- **AI and retrieval** · Retrieval-augmented generation (RAG), Gemini, Sentence Transformers
- **Backend** · Node.js, Express, FastAPI
- **Web and mobile** · React, Flutter
- **Persistence** · SQLite, IndexedDB, Firestore
- **Testing and tools** · Git, pytest, Vitest, Playwright, Firebase Emulator Suite

## How I work

I turn failures into regression tests, from [invalid proposal inputs](https://github.com/tusharop456/GatherWise/blob/fa7f6592cc809f5161361652427ce605bad918c8/tests/aiSchema.test.ts) to [stale order updates](https://github.com/tusharop456/stadium-companion/blob/b13f5af889e35da725db08b2ca80c318ef857894/tests/rules.mjs). I use [offline fixtures](https://github.com/tusharop456/VoiceOps/blob/dd74c41652834acbbd9e5aa5c0b20f251f18bdf1/tests/test_demo.py) to check which fields leave an order lookup and keep [evaluation methods and limitations](https://github.com/tusharop456/VoiceOps/blob/dd74c41652834acbbd9e5aa5c0b20f251f18bdf1/docs/FINAL_RESULTS_REVIEW.md) alongside the results.

## Connect

For a question or contribution, open an issue on the relevant [project](https://github.com/tusharop456?tab=repositories).
