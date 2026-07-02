# Phase 5 — Add Actuators (AI That Acts)

**Duration:** 2 weeks
**Goal:** Move from sensing/responding to controlling motion and higher-power devices.

### Parts needed
- 1-channel relay module
- Micro servo motor (SG90)
- Pi Camera Module (optional stretch goal)

### Security note before wiring a relay

A relay module lets the Pi's low-voltage GPIO switch a **separate, higher-power circuit** (like a lamp on mains power). Do not wire mains voltage (110V/220V) yourself unless you fully understand electrical safety — that side of the circuit is genuinely dangerous. For a learning project, wire the relay to switch something low-voltage and safe, like a battery-powered fan or a 5V/12V device, and treat mains-voltage relay control as a "look but don't touch yet" topic.

### Step 1: Wire the relay module (low-voltage load)

```
Relay VCC ──── Pi 5V (pin 2)
Relay GND ──── Pi GND (pin 6)
Relay IN  ──── Pi GPIO24 (pin 18)
```

The relay's separate output terminals (COM/NO/NC) connect to your low-voltage load and its own power source — not to the Pi's power rail.

### Step 2: Control the relay from Python

```python
from gpiozero import OutputDevice
from time import sleep

relay = OutputDevice(24, active_high=True)  # GPIO24; flip active_high if your relay is active-low

relay.on()
sleep(2)
relay.off()
```

Most cheap relay modules are **active-low** (a LOW signal energizes the relay). If `relay.on()` doesn't do what you expect, try `OutputDevice(24, active_high=False)`.

### Step 3: Wire and control the servo

```
Servo signal (orange/yellow) ──── Pi GPIO18 (pin 12)  [hardware PWM pin]
Servo VCC (red)               ──── Pi 5V (pin 4)
Servo GND (brown/black)       ──── Pi GND (pin 14)
```

A single SG90 can usually be powered directly from the Pi's 5V pin for testing. If you add more servos or a load-bearing project, power them from a separate 5V supply sharing a common ground with the Pi — the Pi's 5V rail isn't meant to drive multiple servos.

Create `servo_test.py`:

```python
from gpiozero import Servo
from time import sleep

# min_pulse_width/max_pulse_width tuned for SG90; adjust if movement is jittery
servo = Servo(18, min_pulse_width=0.0005, max_pulse_width=0.0024)

servo.min()   # roughly 0 degrees
sleep(1)
servo.mid()   # roughly 90 degrees
sleep(1)
servo.max()   # roughly 180 degrees
sleep(1)
servo.detach()  # stop sending pulses so the servo doesn't jitter/hum
```

### Step 4: Extend the AI's structured output for richer actions

Create `full_assistant.py` — this combines everything from Phases 1-5:

```python
import os
import json
import anthropic
from gpiozero import LED, OutputDevice, Servo, MotionSensor

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

led = LED(17)
relay = OutputDevice(24, active_high=True)
servo = Servo(18, min_pulse_width=0.0005, max_pulse_width=0.0024)
pir = MotionSensor(23)

SYSTEM_PROMPT = """You are a home assistant controlling an LED, a relay-switched device, and a servo.
Respond with ONLY a JSON object, no other text, in this exact format:
{"action": "<action_name>", "angle": <0-180 or null>, "message": "<short spoken reply>"}

Valid actions: "led_on", "led_off", "relay_on", "relay_off", "servo_set", "none"
Only include a non-null "angle" when action is "servo_set" (0-180 degrees).
Use "none" for anything that isn't a device command."""


def get_structured_response(user_message: str) -> dict:
    context = f"Motion currently detected: {pir.motion_detected}."
    response = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=200,
        system=SYSTEM_PROMPT,
        messages=[{"role": "user", "content": f"{context}\n\n{user_message}"}]
    )
    raw_text = response.content[0].text.strip()
    try:
        return json.loads(raw_text)
    except json.JSONDecodeError:
        return {"action": "none", "angle": None, "message": raw_text}


def execute_action(result: dict):
    action = result.get("action")
    if action == "led_on":
        led.on()
    elif action == "led_off":
        led.off()
    elif action == "relay_on":
        relay.on()
    elif action == "relay_off":
        relay.off()
    elif action == "servo_set":
        angle = result.get("angle")
        if angle is not None:
            # map 0-180 degrees to gpiozero's -1..1 servo value range
            servo.value = (float(angle) / 90.0) - 1.0


if __name__ == "__main__":
    print("Full assistant ready. Type 'quit' to exit.")
    while True:
        user_input = input("You: ")
        if user_input.lower() in ("quit", "exit"):
            break
        result = get_structured_response(user_input)
        execute_action(result)
        print(f"Claude: {result['message']}")
```

This is a good point to combine it with the voice pipeline from Phase 3 (`listen()` / `speak()`) if you want a fully voice-driven version — swap `input()`/`print()` for the `listen()`/`speak()` functions from `voice_assistant.py`.

### Example mini-project: AI pet feeder

Combine a servo (tips a container to dispense food) with the PIR sensor (detects the pet approaching) and voice command ("feed the cat"):

```python
def feed_pet():
    servo.value = 1.0   # rotate to dispense position
    from time import sleep
    sleep(1)
    servo.value = -1.0  # rotate back
    servo.detach()
```

Wire this into `execute_action` under a new `"feed_pet"` action, and add it to the system prompt's valid actions list.

### Optional: Pi Camera Module for basic vision

```bash
sudo apt install -y python3-picamera2
```

```python
from picamera2 import Picamera2
import time

picam2 = Picamera2()
picam2.start()
time.sleep(2)  # let auto-exposure settle
picam2.capture_file("snapshot.jpg")
picam2.stop()
```

A simple "is the door open?" vision task without a full ML model is genuinely hard to do reliably — the practical beginner approach is to capture a still and send it to Claude directly, since Claude models accept images:

```python
import base64

with open("snapshot.jpg", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

response = client.messages.create(
    model="claude-haiku-4-5",
    max_tokens=100,
    messages=[{
        "role": "user",
        "content": [
            {"type": "image", "source": {"type": "base64", "media_type": "image/jpeg", "data": image_data}},
            {"type": "text", "text": "Is the door in this image open or closed?"}
        ]
    }]
)
print(response.content[0].text)
```

This offloads the vision task to the cloud model too, consistent with the project's overall approach.

**Deliverable:** a combined demo — voice or text command triggers the AI to decide an action, which then controls an LED, a relay-switched device, and/or a servo, optionally grounded in live sensor/camera data.

### Troubleshooting

| Symptom | Fix |
|---|---|
| Servo jitters constantly | Call `servo.detach()` when not actively moving it; also try adjusting `min_pulse_width`/`max_pulse_width` — SG90 units vary slightly |
| Relay clicks but load doesn't switch | Check COM/NO/NC wiring on the load side — NO (normally open) is usually what you want for "on when triggered" |
| Relay behaves backwards (on device off, off turns it on) | Set `active_high=False` on the `OutputDevice` |
| `picamera2` import fails | Confirm the camera ribbon cable is seated correctly and enabled via `sudo raspi-config` → Interface Options |
