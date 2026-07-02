# Phase 1 — Terminal Chatbot (Pure Python)

**Duration:** 1–2 weeks
**Goal:** Build core Python and API skills. No hardware yet.

### Step 1: Basic single-turn chat

Create `chatbot_v1.py`:

```python
import os
import anthropic

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

def ask_claude(message: str) -> str:
    response = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=300,
        messages=[{"role": "user", "content": message}]
    )
    return response.content[0].text

if __name__ == "__main__":
    while True:
        user_input = input("You: ")
        if user_input.lower() in ("quit", "exit"):
            break
        reply = ask_claude(user_input)
        print(f"Claude: {reply}")
```

This works, but it has no memory between turns — each call is independent.

### Step 2: Add conversation memory

Create `chatbot_v2.py`:

```python
import os
import anthropic

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

conversation_history = []

def ask_claude(message: str) -> str:
    conversation_history.append({"role": "user", "content": message})

    response = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=300,
        messages=conversation_history
    )

    reply_text = response.content[0].text
    conversation_history.append({"role": "assistant", "content": reply_text})
    return reply_text

if __name__ == "__main__":
    print("Chatbot ready. Type 'quit' to exit.")
    while True:
        user_input = input("You: ")
        if user_input.lower() in ("quit", "exit"):
            break
        print(f"Claude: {ask_claude(user_input)}")
```

Now Claude remembers earlier turns because the full `conversation_history` list is sent every time.

### Step 3: Error handling

Networks drop, APIs rate-limit. Wrap the call:

```python
import os
import time
import anthropic

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
conversation_history = []

def ask_claude(message: str, retries: int = 3) -> str:
    conversation_history.append({"role": "user", "content": message})

    for attempt in range(retries):
        try:
            response = client.messages.create(
                model="claude-haiku-4-5",
                max_tokens=300,
                messages=conversation_history
            )
            reply_text = response.content[0].text
            conversation_history.append({"role": "assistant", "content": reply_text})
            return reply_text
        except anthropic.RateLimitError:
            wait = 2 ** attempt
            print(f"Rate limited, retrying in {wait}s...")
            time.sleep(wait)
        except anthropic.APIConnectionError:
            print("Network issue — check WiFi. Retrying...")
            time.sleep(2)
        except anthropic.APIStatusError as e:
            conversation_history.pop()  # remove the failed user turn
            return f"[API error {e.status_code}, not retrying: {e.message}]"

    conversation_history.pop()
    return "[Failed after retries — check your connection.]"

if __name__ == "__main__":
    print("Chatbot ready. Type 'quit' to exit.")
    while True:
        user_input = input("You: ")
        if user_input.lower() in ("quit", "exit"):
            break
        print(f"Claude: {ask_claude(user_input)}")
```

### Step 4: Structured JSON output

This is the pattern every later phase depends on: instead of free text, ask Claude to return a small JSON object your Python code can act on.

Create `structured_output.py`:

```python
import os
import json
import anthropic

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

SYSTEM_PROMPT = """You are a home assistant that controls devices.
When the user asks you to control something, respond with ONLY a JSON object,
no other text, in this exact format:
{"action": "<action_name>", "message": "<short reply to speak to the user>"}

Valid actions: "led_on", "led_off", "none"
If the request doesn't match a valid action, use "none" and just chat normally in the message field."""

def get_structured_response(user_message: str) -> dict:
    response = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=200,
        system=SYSTEM_PROMPT,
        messages=[{"role": "user", "content": user_message}]
    )
    raw_text = response.content[0].text.strip()
    try:
        return json.loads(raw_text)
    except json.JSONDecodeError:
        return {"action": "none", "message": raw_text}

if __name__ == "__main__":
    while True:
        user_input = input("You: ")
        if user_input.lower() in ("quit", "exit"):
            break
        result = get_structured_response(user_input)
        print(f"Action: {result['action']}")
        print(f"Claude: {result['message']}")
```

Try typing "turn on the light" — you should see `Action: led_on` printed even though nothing is wired yet. This is the exact pattern Phase 2 hooks up to real hardware.

**Deliverable:** a multi-turn chatbot with error handling, plus a script that reliably returns structured JSON actions.

### Troubleshooting

| Symptom | Fix |
|---|---|
| `json.JSONDecodeError` frequently | Claude sometimes wraps JSON in markdown fences — strip ```` ```json ```` / ```` ``` ```` before parsing, or add "Do not use markdown code fences" to the system prompt |
| Responses feel slow | Haiku is already the fastest tier; also check WiFi signal strength with `iwconfig` |
| Conversation gets confused over long sessions | Trim `conversation_history` to the last N turns to control both cost and context drift |
