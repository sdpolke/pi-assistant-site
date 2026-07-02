# Phase 0 — Setup & Environment

**Duration:** 3–5 days
**Goal:** Get the Pi running, on WiFi, with Python and a working Claude API key.

### Parts needed
- Raspberry Pi 3 Model B+
- MicroSD card, 32GB (Class 10 / A1)
- Official 5V/2.5A micro-USB power supply
- Keyboard, mouse, HDMI monitor (temporary, for first boot)

### Step 1: Flash the OS

1. Download **Raspberry Pi Imager** from https://www.raspberrypi.com/software/
2. Insert the microSD card into your computer.
3. Open Imager → choose **Raspberry Pi OS (64-bit, Bookworm)** — Lite is fine if you're comfortable with the terminal, Desktop if you want a GUI fallback.
4. Click the gear/settings icon before flashing and pre-configure:
   - Hostname (e.g. `piassistant`)
   - Enable SSH, set a username/password
   - WiFi SSID and password
5. Flash the card, then insert it into the Pi and power it on.

### Step 2: Connect and update

From your computer's terminal:

```bash
ssh <username>@piassistant.local
```

Once logged in:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

### Step 3: Install Python tooling

Raspberry Pi OS Bookworm ships with Python 3.11+ and enforces PEP 668 (externally managed environments), so **use a virtual environment** for all project work instead of global pip installs.

```bash
sudo apt install -y python3-venv python3-pip git
mkdir ~/pi-assistant && cd ~/pi-assistant
python3 -m venv venv
source venv/bin/activate
```

Add this to `~/.bashrc` so you don't forget to activate it each session:

```bash
echo 'alias piassistant="cd ~/pi-assistant && source venv/bin/activate"' >> ~/.bashrc
```

### Step 4: Get a Claude API key

1. Go to https://console.anthropic.com and create an account.
2. Under **Settings → Billing**, add a payment method and **set a monthly usage limit** (e.g. $10) — this caps risk if something loops out of control.
3. Under **API Keys**, create a new key. Copy it immediately (it's only shown once).
4. On the Pi, store it as an environment variable rather than hardcoding it in scripts:

```bash
nano ~/.bashrc
```

Add this line at the bottom:

```bash
export ANTHROPIC_API_KEY="sk-ant-your-key-here"
```

Save, exit, then:

```bash
source ~/.bashrc
```

Never commit this key to git or paste it into shared chat logs.

### Step 5: Install the Anthropic SDK and test

```bash
piassistant   # activates the venv
pip install anthropic
```

Create `test_api.py`:

```python
import os
import anthropic

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

response = client.messages.create(
    model="claude-haiku-4-5",
    max_tokens=100,
    messages=[{"role": "user", "content": "Say hello in one short sentence."}]
)

print(response.content[0].text)
```

Run it:

```bash
python test_api.py
```

**Deliverable:** the script prints a short greeting from Claude. If it does, Phase 0 is complete.

### Troubleshooting

| Symptom | Fix |
|---|---|
| `ssh: connect to host ... port 22: Connection refused` | Wait 30–60s after boot; confirm SSH was enabled during imaging |
| `ModuleNotFoundError: No module named 'anthropic'` | Confirm the venv is activated (`which python` should point into `~/pi-assistant/venv`) |
| `AuthenticationError` | Check the key was exported correctly: `echo $ANTHROPIC_API_KEY` |
| Pi randomly reboots under load | Almost always an underpowered supply — use the official one |
