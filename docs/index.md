# Raspberry Pi 3B+ Voice-Controlled AI Assistant

A complete, beginner-friendly guide to building a voice-controlled AI assistant on a Raspberry Pi 3 Model B+, using the Claude API for the "thinking" and progressively more hardware for sensing and acting on the real world.

This site has three parts:

<div class="grid cards" markdown>

-   :material-hammer-wrench:{ .lg .middle } **Build Guide**

    ---

    The full step-by-step project, from flashing the OS to a voice-controlled assistant that senses its environment and controls physical hardware. Six phases, each with wiring diagrams, full code, and troubleshooting.

    [:octicons-arrow-right-24: Start with the Overview](build-guide/00-overview.md)

-   :material-brain:{ .lg .middle } **GenAI Concepts Guide**

    ---

    Plain-language explanations of every AI concept used in the build — LLMs, prompts, tokens, structured output, speech-to-text, and more. No coding background needed.

    [:octicons-arrow-right-24: Read the concepts](genai-concepts.md)

-   :material-chip:{ .lg .middle } **Hardware & Computer Basics**

    ---

    The electronics and computer fundamentals the build guide assumes you already know — GPIO pin numbering, resistors, voltage, virtual environments, and more.

    [:octicons-arrow-right-24: Read the basics](hardware-basics.md)

</div>

## Suggested order

If you're new to both AI and electronics, read the two concept guides first, then work through the build guide phase by phase. Each phase in the build guide ends in something demoable, so you'll have a working result at every step rather than a pile of parts and no idea if it's working.

| Phase | Focus | Duration |
|---|---|---|
| [Phase 0](build-guide/01-phase-0-setup.md) | Setup & Environment | 3–5 days |
| [Phase 1](build-guide/02-phase-1-chatbot.md) | Terminal Chatbot (Pure Python) | 1–2 weeks |
| [Phase 2](build-guide/03-phase-2-led-gpio.md) | First Hardware: LED + GPIO | 1 week |
| [Phase 3](build-guide/04-phase-3-voice.md) | Voice In, Voice Out | 1–2 weeks |
| [Phase 4](build-guide/05-phase-4-sensors.md) | Add Sensors (AI That Perceives) | 1–2 weeks |
| [Phase 5](build-guide/06-phase-5-actuators.md) | Add Actuators (AI That Acts) | 2 weeks |

Total estimated cost for the core build (Phases 0–4): **~$98.50**. See the [full bill of materials](build-guide/07-appendix-bom.md) for a phase-by-phase breakdown.
