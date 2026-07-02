# Phase 2 — First Hardware: LED + GPIO

**Duration:** 1 week
**Goal:** Have the AI's decision flip a physical LED.

### Parts needed
- Breadboard
- 1 LED (any color)
- 1× 220Ω resistor
- 2 jumper wires (M-M)

### Step 1: Wiring

The Pi 3B+ GPIO header (40-pin) — we'll use **GPIO17** (physical pin 11) and a ground pin (physical pin 9 or 6).

```
GPIO17 (pin 11) ──── [220Ω resistor] ──── LED anode (long leg)
LED cathode (short leg) ──── GND (pin 9)
```

Steps:
1. Place the LED on the breadboard, straddling the center gap.
2. Connect the long leg (anode) through the 220Ω resistor to a breadboard row.
3. Jumper that row to GPIO17 (physical pin 11) on the Pi.
4. Jumper the LED's short leg (cathode) directly to a GND pin (physical pin 9).
5. Double check polarity and resistor placement before powering on — an LED without a resistor can burn out almost instantly.

### Step 2: Install GPIO library

Raspberry Pi OS Bookworm's GPIO stack moved to `lgpio` under the hood. `gpiozero` is the recommended high-level library and handles this automatically:

```bash
piassistant
pip install gpiozero
sudo apt install -y python3-lgpio   # backing library gpiozero uses on Bookworm
```

### Step 3: Basic LED test

Create `led_test.py`:

```python
from gpiozero import LED
from time import sleep

led = LED(17)  # GPIO17

for _ in range(3):
    led.on()
    sleep(0.5)
    led.off()
    sleep(0.5)

print("LED test complete.")
```

Run it:

```bash
python led_test.py
```

You should see the LED blink 3 times.

### Step 4: Wire the AI decision to the LED

Create `ai_led_control.py`, reusing the structured-output pattern from Phase 1:

```python
import os
import json
import anthropic
from gpiozero import LED

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
led = LED(17)

SYSTEM_PROMPT = """You are a home assistant that controls a single LED light.
Respond with ONLY a JSON object, no other text, in this exact format:
{"action": "<action_name>", "message": "<short reply to speak to the user>"}

Valid actions: "led_on", "led_off", "none"
Use "none" for anything that isn't a light command, and just chat in the message field."""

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

def execute_action(action: str):
    if action == "led_on":
        led.on()
    elif action == "led_off":
        led.off()
    # "none" -> no hardware change

if __name__ == "__main__":
    print("AI LED controller ready. Type 'quit' to exit.")
    while True:
        user_input = input("You: ")
        if user_input.lower() in ("quit", "exit"):
            break
        result = get_structured_response(user_input)
        execute_action(result["action"])
        print(f"Claude: {result['message']}")
```

Type "turn on the light" — the LED should physically light up, and "turn it off" should turn it off. Claude is doing the intent recognition; Python is just executing whatever action comes back.

### Stretch goal: 3 LEDs (red/yellow/green)

Wire two more LEDs to GPIO27 (pin 13) and GPIO22 (pin 15), each with their own 220Ω resistor and shared GND. Extend the system prompt's valid actions to `red_on`, `red_off`, `yellow_on`, etc., and extend `execute_action` with an `LED` object per color.

**Deliverable:** saying/typing "turn on the light" causes a real LED to turn on, driven by Claude's JSON decision, not keyword matching in Python.

### Troubleshooting

| Symptom | Fix |
|---|---|
| LED doesn't light | Check polarity (flat side / short leg = cathode = toward GND); verify GPIO pin number matches code |
| `lgpio.error: GPIO busy` | Another process holds the pin — reboot, or check for a stray running script with `ps aux \| grep python` |
| LED very dim | Resistor value too high, or wrong GPIO pin selected |
| Permission errors on GPIO | On Bookworm this is normally not needed, but if it appears, add your user to the `gpio` group: `sudo usermod -aG gpio $USER`, then log out/in |
