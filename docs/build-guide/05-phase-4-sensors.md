# Phase 4 — Add Sensors (AI That Perceives)

**Duration:** 1–2 weeks
**Goal:** Feed live sensor data into the AI's context so it can answer questions about the real world.

### Parts needed
- DHT22 temperature/humidity sensor
- PIR motion sensor (HC-SR501)
- Extra jumper wires
- 10kΩ pull-up resistor is NOT needed for DHT22 if using a breakout board with one built in — check your specific module; bare DHT22 chips need a 10kΩ resistor between VCC and DATA.

### Step 1: Wire the DHT22

```
DHT22 VCC  ──── Pi 3.3V (pin 1)
DHT22 DATA ──── Pi GPIO4 (pin 7)
DHT22 GND  ──── Pi GND (pin 6)
```

(If using a bare DHT22 without a breakout board, add a 10kΩ resistor between VCC and DATA.)

### Step 2: Wire the PIR sensor

```
PIR VCC ──── Pi 5V (pin 2)
PIR OUT ──── Pi GPIO23 (pin 16)
PIR GND ──── Pi GND (pin 14)
```

### Step 3: Install sensor library

The classic `Adafruit_DHT` library is unmaintained; use `adafruit-circuitpython-dht`, which works well on Bookworm:

```bash
piassistant
pip install adafruit-circuitpython-dht
sudo apt install -y libgpiod2
```

### Step 4: Read the DHT22

Create `dht_test.py`:

```python
import time
import board
import adafruit_dht

dht = adafruit_dht.DHT22(board.D4)  # GPIO4

while True:
    try:
        temp_c = dht.temperature
        humidity = dht.humidity
        print(f"Temp: {temp_c:.1f}C  Humidity: {humidity:.1f}%")
    except RuntimeError as e:
        # DHT sensors are chatty about read errors - just retry
        print(f"Read error: {e}")
    time.sleep(2)
```

### Step 5: Read the PIR sensor

Create `pir_test.py`:

```python
from gpiozero import MotionSensor
from time import sleep

pir = MotionSensor(23)  # GPIO23

print("Watching for motion...")
while True:
    if pir.motion_detected:
        print("Motion detected!")
    sleep(0.5)
```

### Step 6: Feed sensor data into Claude's context

Create `sensor_assistant.py`:

```python
import os
import time
import board
import adafruit_dht
import anthropic
from gpiozero import MotionSensor

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
dht = adafruit_dht.DHT22(board.D4)
pir = MotionSensor(23)


def read_sensors() -> dict:
    try:
        temp_c = dht.temperature
        humidity = dht.humidity
    except RuntimeError:
        temp_c, humidity = None, None
    return {
        "temperature_c": temp_c,
        "humidity_pct": humidity,
        "motion_detected": pir.motion_detected,
    }


def ask_with_context(user_question: str) -> str:
    sensors = read_sensors()
    context = (
        f"Current sensor readings: temperature is {sensors['temperature_c']}C, "
        f"humidity is {sensors['humidity_pct']}%, "
        f"motion detected: {sensors['motion_detected']}."
    )
    response = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=200,
        system="You are a home assistant. Use the sensor context provided to answer "
               "the user's question naturally and briefly. Don't mention 'sensor readings' explicitly, "
               "just answer like you sensed it yourself.",
        messages=[{"role": "user", "content": f"{context}\n\nUser question: {user_question}"}]
    )
    return response.content[0].text


if __name__ == "__main__":
    while True:
        q = input("You: ")
        if q.lower() in ("quit", "exit"):
            break
        print(f"Claude: {ask_with_context(q)}")
```

Try asking "is anyone in the room?" or "how warm is it in here?" — Claude answers using the live sensor values you injected into the prompt.

### Stretch goal: logging + trend summary

Append each reading with a timestamp to a CSV file, then periodically ask Claude to summarize the last N rows:

```python
import csv
from datetime import datetime

def log_reading(sensors: dict, filepath: str = "sensor_log.csv"):
    with open(filepath, "a", newline="") as f:
        writer = csv.writer(f)
        writer.writerow([datetime.now().isoformat(), sensors["temperature_c"],
                          sensors["humidity_pct"], sensors["motion_detected"]])
```

**Deliverable:** the assistant answers questions about temperature, humidity, and motion using live data, not guesses.

### Troubleshooting

| Symptom | Fix |
|---|---|
| DHT22 `RuntimeError: Checksum did not validate` | Normal occasionally — DHT sensors are noisy over long wires; just retry, and keep wires under ~20cm |
| PIR always reads motion / never triggers | Most PIR modules have onboard sensitivity and delay trim pots — adjust with a small screwdriver; also allow ~30-60s warm-up after power-on |
| `ModuleNotFoundError: board` | Make sure `adafruit-circuitpython-dht` installed correctly and you're in the venv |
