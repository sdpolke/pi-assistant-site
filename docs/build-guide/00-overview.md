# Raspberry Pi 3B+ Voice-Controlled AI Assistant
## Technical Execution Guide — Phases 0 through 5

Cloud LLM (Claude API) · Python · Progressive Hardware Build

---

## How to use this document

Each phase below is self-contained: goal, parts needed, step-by-step setup, full code listings, wiring notes, how to run it, and troubleshooting. Copy each code block into a file with the given filename on the Pi. Run phases in order — later phases reuse code from earlier ones.

A note on the Claude API: model names change over time. As of mid-2026 the current generation is Haiku 4.5 (`claude-haiku-4-5`), Sonnet 4.6 (`claude-sonnet-4-6`), and Opus 4.7/4.8. This guide uses Haiku by default since it's the cheapest and fast enough for a hobby assistant. If a model string in this guide returns a "model not found" error by the time you build this, check https://docs.claude.com for the current model ID and swap it in — everything else stays the same.
