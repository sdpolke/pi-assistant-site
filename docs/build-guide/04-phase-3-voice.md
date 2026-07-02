# Phase 3 — Voice In, Voice Out

**Duration:** 1–2 weeks
**Goal:** Replace typing with speech.

### Parts needed
- USB 2.0 mini microphone
- Small USB or 3.5mm speaker

### Step 1: Connect and verify audio hardware

Plug in the mic and speaker, then check the Pi sees them:

```bash
arecord -l    # lists recording (microphone) devices
aplay -l      # lists playback (speaker) devices
```

Note the card/device numbers (e.g. `card 1: Device`). Test recording and playback directly:

```bash
arecord -D plughw:1,0 -f cd -d 5 test.wav   # records 5 seconds
aplay test.wav                               # plays it back
```

If you hear yourself, the hardware is working and you can move to Python.

If the Pi doesn't default to the USB audio devices, set them explicitly in `~/.asoundrc`:

```
pcm.!default {
    type asym
    playback.pcm "plughw:1,0"
    capture.pcm "plughw:1,0"
}
```

(Adjust card numbers to match your `arecord -l` / `aplay -l` output.)

### Step 2: Install audio libraries

```bash
piassistant
sudo apt install -y portaudio19-dev flac
pip install SpeechRecognition pyaudio pyttsx3
```

- `SpeechRecognition` handles capturing audio and sending it to a speech-to-text backend (we'll use Google's free web API, which needs no API key for light use).
- `pyttsx3` is fully offline text-to-speech, good for a Pi since it needs no network round trip to talk back.

### Step 3: Speech-to-text test

Create `stt_test.py`:

```python
import speech_recognition as sr

recognizer = sr.Recognizer()

with sr.Microphone() as source:
    print("Adjusting for ambient noise, stay quiet...")
    recognizer.adjust_for_ambient_noise(source, duration=1)
    print("Listening... say something.")
    audio = recognizer.listen(source)

try:
    text = recognizer.recognize_google(audio)
    print(f"You said: {text}")
except sr.UnknownValueError:
    print("Could not understand audio.")
except sr.RequestError as e:
    print(f"Speech API request failed: {e}")
```

### Step 4: Text-to-speech test

Create `tts_test.py`:

```python
import pyttsx3

engine = pyttsx3.init()
engine.setProperty("rate", 165)   # words per minute, adjust to taste

engine.say("Hello, I am your assistant, ready to help.")
engine.runAndWait()
```

If pyttsx3 sounds robotic and that bothers you, a cloud TTS option (e.g. ElevenLabs or Google Cloud TTS) sounds far more natural at the cost of a network call and a small per-use fee — worth trying once the offline version is working end to end.

### Step 5: Full voice pipeline + LED control

Create `voice_assistant.py`, combining Phase 2's AI+LED logic with speech in/out:

```python
import os
import json
import anthropic
import speech_recognition as sr
import pyttsx3
from gpiozero import LED

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
led = LED(17)
recognizer = sr.Recognizer()
tts_engine = pyttsx3.init()
tts_engine.setProperty("rate", 165)

SYSTEM_PROMPT = """You are a home assistant that controls a single LED light.
Respond with ONLY a JSON object, no other text, in this exact format:
{"action": "<action_name>", "message": "<short reply to speak to the user>"}

Valid actions: "led_on", "led_off", "none"
Use "none" for anything that isn't a light command, and just chat in the message field.
Keep the message field short - one sentence - since it will be spoken aloud."""


def listen() -> str | None:
    with sr.Microphone() as source:
        recognizer.adjust_for_ambient_noise(source, duration=0.5)
        print("Listening...")
        audio = recognizer.listen(source, timeout=5, phrase_time_limit=8)
    try:
        text = recognizer.recognize_google(audio)
        print(f"You said: {text}")
        return text
    except sr.UnknownValueError:
        print("Didn't catch that.")
        return None
    except sr.RequestError as e:
        print(f"Speech recognition service error: {e}")
        return None


def speak(text: str):
    print(f"Claude: {text}")
    tts_engine.say(text)
    tts_engine.runAndWait()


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


if __name__ == "__main__":
    speak("Voice assistant ready.")
    while True:
        heard = listen()
        if heard is None:
            continue
        if heard.lower() in ("quit", "exit", "stop"):
            speak("Goodbye.")
            break
        result = get_structured_response(heard)
        execute_action(result["action"])
        speak(result["message"])
```

**Deliverable:** say "turn on the light" out loud — the Pi transcribes it, Claude decides the action, the LED turns on, and the Pi speaks a confirmation back.

### Troubleshooting

| Symptom | Fix |
|---|---|
| `OSError: No Default Input Device Available` | Set `~/.asoundrc` as above, or pass `device_index` explicitly to `sr.Microphone(device_index=N)` — list indices with `python -m speech_recognition` |
| `recognize_google` frequently returns `UnknownValueError` | Move mic closer, reduce background noise, increase `adjust_for_ambient_noise` duration |
| TTS voice cuts off or garbled | Lower `rate`, or switch to `espeak` backend: `sudo apt install espeak` |
| Long pause before Claude responds | Normal — this pipeline is sequential (STT → API call → TTS); can be optimized later with streaming, not needed for a hobby project |
