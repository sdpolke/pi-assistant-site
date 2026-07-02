# GenAI Concepts Guide
## The AI ideas behind your Raspberry Pi assistant, explained simply

This guide explains every AI-related concept used in the main build guide. No coding background needed — if you understand these, you'll understand *why* the code works, not just *how* to type it.

---

### 1. What is an LLM (Large Language Model)?

An LLM is a computer program trained on huge amounts of text — books, websites, conversations — so it gets really good at predicting what words should come next in a sentence. That's it, at its core. But because it's seen so much text, this simple skill turns into something that looks a lot like understanding: it can answer questions, write stories, explain code, and hold a conversation. Claude (the AI you're using in this project) is an LLM. When you send it a message, it isn't "thinking" the way a person does — it's using patterns learned from training to generate a reply that makes sense.

### 2. What is the Claude API?

An API (Application Programming Interface) is basically a way for one piece of software to ask another piece of software to do something. The Claude API is Anthropic's way of letting your Python code "talk" to Claude over the internet. Your Raspberry Pi doesn't have Claude installed on it — instead, it sends your message to Anthropic's servers, Claude thinks about it there, and sends the answer back. This is why your Pi can run a powerful AI assistant even though it's a small, cheap computer — all the heavy thinking happens in the cloud, not on the Pi itself.

### 3. What is an API key?

An API key is like a password that proves you're allowed to use the Claude API — and it's also how Anthropic tracks how much you've used, so they can bill you correctly. Think of it like a subscription code: without it, the door stays locked. It's important to keep this key secret, the same way you'd keep a bank PIN secret, because anyone who has it could rack up charges on your account.

### 4. What is a "prompt"?

A prompt is just the message you send to the AI. If you type "turn on the light," that's your prompt. The quality of your prompt affects the quality of the answer — vague prompts get vague answers, and specific prompts get specific answers. A lot of "prompt engineering" (a real skill people get paid for) is just learning how to phrase requests so the AI understands exactly what you want.

### 5. What is a "system prompt"?

A system prompt is a special, hidden instruction you give the AI before the conversation even starts — it's like handing an actor a character description before they go on stage. In this project, the system prompt tells Claude something like "you are a home assistant that controls an LED, only respond in this exact JSON format." The user never sees this instruction, but it shapes every single response Claude gives during that conversation.

### 6. What are "tokens"?

AI models don't read text letter by letter — they break it into chunks called tokens, which are roughly pieces of words (sometimes a whole word, sometimes just part of one). This matters for two reasons: first, you're billed per token, not per message, so shorter conversations cost less. Second, every model has a limit on how many tokens it can "see" at once (called the context window) — that's the AI's short-term memory limit for a single conversation.

### 7. What is "context" or conversation memory?

By default, an AI has no memory between messages — each request is like meeting a stranger for the first time. To make it remember earlier parts of a conversation, your code has to resend the entire conversation history every time you ask something new. That's what `conversation_history` does in the code: it's a growing list of everything said so far, sent back to Claude each time so it can "remember" what you talked about earlier in the session.

### 8. What is "structured output" (JSON)?

Normally, an AI replies in regular sentences, which is great for talking to a human but terrible for a computer program trying to make a decision. Structured output means asking the AI to reply in a strict, predictable format instead — like a fill-in-the-blank form — usually using something called JSON (a simple way to organize data as labeled pairs, like `{"action": "led_on"}`). This is the trick that lets a fuzzy, creative AI control precise hardware: Claude decides *what* should happen in plain JSON, and your Python code just reads that JSON and flips the right switch.

### 9. Why JSON instead of just keyword matching?

You could write code that just checks "does the message contain the word 'light'?" but that's brittle — it breaks the moment someone phrases things differently, like "can you brighten the room" or "lights please." By letting the AI understand the *intent* behind a sentence and translate it into structured output, your assistant understands many different ways of asking for the same thing, without you having to write a rule for every possible phrasing.

### 10. What is speech-to-text (STT)?

Speech-to-text is technology that listens to spoken audio and converts it into written text. In this project, when you talk into the microphone, the Pi records your voice and sends it to a speech recognition service, which returns text like `"turn on the light"`. That text is then treated exactly the same way as if you'd typed it — voice is really just a different "front door" into the same chatbot pipeline.

### 11. What is text-to-speech (TTS)?

Text-to-speech is the reverse: it takes written text and turns it into spoken audio. Once Claude decides what to say back to you, TTS software converts that reply into a voice through the speaker, so the assistant can "talk" instead of just printing text on a screen. In this guide, that's handled offline on the Pi itself (no internet needed), which keeps things fast and free.

### 12. What is a "model" and why are there different ones (Haiku, Sonnet, Opus)?

Anthropic offers several versions of Claude, sized differently — like ordering a small, medium, or large. Haiku is the smallest and fastest, and also the cheapest to use — perfect for a hobby project like this one, where you don't need deep, complex reasoning, just quick and reliable decisions. Sonnet is a balanced mid-tier option, and Opus is the largest and most capable, best saved for genuinely hard problems. Picking the smallest model that gets the job done is generally the smart move, both for cost and for speed.

### 13. What does "cloud AI" vs "local/offline AI" mean, and why does it matter for a Pi?

"Cloud AI" means the actual AI processing happens on powerful remote servers over the internet, and your device just sends and receives messages. "Local AI" means the model runs directly on your own device's hardware. Big models like Claude need far more computing power and memory than a Raspberry Pi has, so running one locally isn't realistic on this hardware. By using the cloud API instead, a tiny $35 computer can tap into an AI system that would otherwise need a powerful, expensive computer to run — that's the whole reason this project design works.

### 14. What is a "rate limit," and why does the code handle it?

To keep their servers stable and fair for everyone, Anthropic limits how many requests you can send in a short period of time — this is the rate limit. If you send too many messages too quickly, the API will briefly say "slow down" instead of answering. The code handles this by waiting a moment and automatically trying again, so a temporary limit doesn't crash your whole assistant.

### 15. What is "grounding" (used in the sensor phase)?

Grounding means feeding an AI real, current facts before asking it a question, so its answer is based on actual data instead of a guess. In Phase 4, before asking Claude "is it warm in here?", the code first reads the real temperature from a sensor and quietly includes it in the message. Claude then answers using that real number, rather than making something up — this is a simple, small-scale version of a technique used in much bigger AI systems to keep answers accurate and trustworthy.

### 16. What is a multimodal model, and how does it relate to the camera phase?

"Multimodal" means an AI can understand more than one type of input — not just text, but also images, and sometimes audio or video. Claude is multimodal, which is why the optional camera phase can send a photo directly to Claude and ask "is the door open or closed?" The same AI that chats with you in text can also "look" at a picture and describe or reason about what's in it.

### 17. Putting it all together: what's actually happening when you talk to your assistant?

Here's the full chain, in order: you speak → speech-to-text turns your voice into written words → those words get sent to Claude's cloud servers through the API, along with a system prompt telling Claude how to behave and (optionally) real sensor data for context → Claude generates a structured JSON reply describing what should happen → your Python code reads that JSON and controls the actual hardware (LED, servo, relay) → Claude's message gets converted back into speech through text-to-speech → you hear the assistant respond. Every phase of the build guide adds one more link to this chain, which is why building it step by step makes the whole system much easier to understand than trying to build it all at once.
