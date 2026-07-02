# Hardware & Computer Basics Guide
## The electronics and computer ideas behind your Raspberry Pi assistant, explained simply

The main build guide uses a lot of electronics and computer terms without stopping to explain them — that's normal for a technical guide, but it means some things can feel like magic if nobody's told you how they work. This guide fills in those gaps. Read it alongside the build guide whenever something feels like "wait, why does that work?"

---

### 1. What is GPIO?

GPIO stands for "General Purpose Input/Output." It's a set of pins sticking up out of the Raspberry Pi (40 of them, in two rows) that let the Pi connect to the outside world — LEDs, sensors, motors, anything electronic. Each pin can either send electricity out (output — like turning on an LED) or read whether electricity is coming in (input — like checking if a motion sensor detected something). Basically, GPIO pins are how a computer that normally only deals with screens and keyboards can reach out and touch real, physical things.

### 2. Why does the guide use three different names for the same pin?

This is genuinely one of the most confusing things about the Raspberry Pi, so it deserves a clear explanation. There are three separate numbering systems floating around:

- **Physical pin number** — just counting the pins 1 through 40, left to right, top to bottom, like seats on a bus. "Pin 11" simply means the 11th pin on the header.
- **GPIO (BCM) number** — a separate numbering system based on how the Pi's chip internally labels each pin. "GPIO17" does NOT mean physical pin 17 — it happens to be physical pin 11. These numbers look similar to physical pin numbers but refer to something completely different, which is exactly why it's confusing.
- **Board library names** (like `board.D4`) — some Python libraries, especially ones from Adafruit, use their own naming style that maps to the GPIO number. `board.D4` refers to GPIO4.

Here's the direct translation for every pin used in the build guide:

| What it's used for | Physical pin | GPIO (BCM) number | Board library name |
|---|---|---|---|
| LED | 11 | GPIO17 | — |
| DHT22 temperature sensor | 7 | GPIO4 | board.D4 |
| PIR motion sensor | 16 | GPIO23 | — |
| Relay | 18 | GPIO24 | — |
| Servo | 12 | GPIO18 | — |

The good news: you don't need to memorize this. When wiring, just match the physical pin number to where you're plugging the wire in. When writing code, use the GPIO number the library asks for. If you're ever unsure, running the `pinout` command on the Pi prints a full diagram showing all three names side by side.

### 3. What is voltage, and why does it matter which pin you use?

Voltage is basically "electrical pressure" — how hard electricity is being pushed through a wire. The Raspberry Pi has pins at different voltages: GPIO signal pins run at 3.3V (a gentle, safe trickle), while separate power pins provide 5V (a bit stronger). Mains electricity from a wall outlet is 110V or 220V — dramatically more powerful, and genuinely dangerous to touch or wire incorrectly. Plugging a 5V device into a 3.3V-only signal pin might just not work; but plugging something built for the Pi into mains voltage would destroy it instantly and could be a fire or shock hazard. This is exactly why the build guide's relay section keeps mains-voltage wiring off-limits — it's the one part of this project where a mistake has real consequences.

### 4. What is a resistor, and why does the LED need one?

A resistor is a small component that limits how much electricity flows through a wire — think of it like a narrow section of a garden hose that slows the water down. LEDs are delicate: they're designed to handle only a small, specific amount of electrical flow. Without a resistor, the LED lets through too much electricity at once, which heats it up and burns it out almost instantly, often within seconds of being connected — that's why the guide insists on wiring a 220Ω resistor in the same line as the LED. The number "220Ω" (Ohms) just describes how much it resists — bigger numbers resist more, dimming the LED further; smaller numbers resist less, letting through more (and risking damage).

### 5. What does "active-high" vs "active-low" mean?

Most components you wire directly, like an LED, turn on when you send electricity (a "high" signal) and turn off when you stop (a "low" signal) — that's active-high, and it's the intuitive default. Some components, especially cheap relay modules, are wired backwards on purpose for electrical design reasons: they actually turn ON when the signal goes low, and turn OFF when it goes high — that's active-low. There's no way to tell just by looking at it, which is why the troubleshooting tip in the guide is simply "if it's backwards, try flipping the `active_high` setting in the code." You're not fixing a mistake — you're just telling the code which type of relay you happen to have.

### 6. What is a pull-up resistor, and why does the DHT22 need one?

Signal pins can sometimes sit in a confused, in-between electrical state when nothing is actively pushing them high or low — this can cause a sensor to send garbled, random readings. A pull-up resistor is a small component that gently nudges a signal pin toward "high" by default, so it only reads "low" when something (like a sensor) deliberately pulls it down. It's like a door with a spring that keeps it closed unless someone actively pushes it open — without the spring, the door might swing randomly in the wind. Many sensor breakout boards, including some DHT22 modules, already have this resistor built in, which is why the guide only asks you to add one manually if you're using a bare, board-less DHT22 chip.

### 7. What is a breadboard?

A breadboard is a reusable plastic board full of tiny holes that let you build circuits without soldering anything. Underneath, rows of holes are secretly connected to each other in strips, so plugging a wire into one hole electrically connects it to every other hole in that same strip. This is what lets you place an LED, a resistor, and a couple of wires on the board and have them form a complete, working circuit just by pushing components into the right holes — and just as easily pull it all apart and rebuild something different later.

### 8. What is a virtual environment (venv), and why do you have to "activate" it?

Python projects often depend on specific versions of add-on libraries (like `gpiozero` or `anthropic`), and different projects on the same computer might need different, conflicting versions. A virtual environment is like a separate, sealed-off toolbox just for one project — libraries installed inside it don't affect or get affected by anything else on the computer. "Activating" it (`source venv/bin/activate`) just means telling your terminal "for this session, use the tools in this toolbox, not the computer's general tools." It's a bit of an inconvenience to remember, but it's what keeps one project's installs from silently breaking another.

### 9. What does `sudo` mean, and why do some commands need it?

`sudo` stands for "superuser do" — it temporarily runs a command with full administrator permissions, the same level of access needed to change core system settings. Most everyday commands (like installing a Python library into your project's venv) don't need this. But some actions — like installing system-wide software packages or changing hardware settings — could seriously mess up the computer if done carelessly, so the operating system requires you to explicitly say "yes, I really mean this" by typing `sudo` in front of the command.

### 10. What is an environment variable, and why store the API key there instead of in the code?

An environment variable is a small piece of information stored in the computer's session memory, separate from any actual file, that programs can ask for by name. Storing your Claude API key this way (`export ANTHROPIC_API_KEY=...`) means the actual secret key never appears written down inside your Python files. This matters because code files often get shared, backed up, uploaded to places like GitHub, or shown on a screen during a demo — if the key were typed directly into the code, anyone who saw that file would be able to use your account and rack up charges. Keeping it in an environment variable is like keeping a spare house key in your pocket instead of taping it to the front door.

### 11. Why does this project use two different GPIO libraries?

The build guide uses `gpiozero` for the LED, motion sensor, relay, and servo, but a different library (`adafruit-circuitpython-dht`) for the temperature/humidity sensor. This isn't a mistake — different sensors sometimes need specialized code to correctly decode the exact electrical signal pattern they send, and the DHT22 uses an unusual, finicky timing-based signal that a more specialized library handles more reliably. Both libraries ultimately talk to the same GPIO pins underneath; they just offer different tools on top, a bit like how two different apps can both send text messages but have different features for doing it.

### 12. Why does speech-to-text need internet, but text-to-speech doesn't?

Turning speech into accurate text is a genuinely hard problem that benefits from large, powerful models — similar to why this whole project sends chat messages to Claude's cloud servers instead of running an AI locally on the Pi. The free speech-to-text service used in this guide works the same way: your Pi records your voice, sends the audio to a server over the internet, and gets text back. Turning text into speech, on the other hand, is a much lighter task that a small offline library (`pyttsx3`) can handle directly on the Pi itself, with no internet round-trip needed — which is why it's noticeably faster and keeps working even if your WiFi hiccups.

### 13. What does "polarity" mean, and why does it matter for the LED?

Polarity means a component only works correctly when connected in one specific direction — electricity needs to flow through it the right way. An LED has two legs: a longer one (anode, positive) and a shorter one (cathode, negative). Connect it backwards, and it simply won't light up — cheap LEDs generally won't be damaged by this, they just stay dark, so if your LED isn't lighting up after wiring, flipping it around is a completely normal and harmless troubleshooting step.

### 14. What is "ground" (GND), and why does everything connect back to it?

Electricity needs a complete loop to flow — power has to go somewhere and come back — and "ground" is the common return path every component shares. Think of it like water needing to flow out of a tap, through a hose, and back down a drain to keep flowing at all; if the drain is blocked, the water stops moving no matter how strong the tap is. Every LED, sensor, relay, and servo in this project needs its own wire back to a GND pin, because without that return path, no electricity flows and nothing works — even if every other wire is connected perfectly.

### 15. Putting it together: why wiring mistakes are recoverable (mostly)

A comforting fact for a beginner: almost every wiring mistake in this project is safe to make and easy to undo, because everything runs on the Pi's gentle, low-voltage pins (3.3V or 5V) — nowhere near strong enough to hurt you. Backwards LEDs just stay dark, mismatched active-high/active-low settings just do the opposite of what you expect, and loose wires just mean nothing happens. The one genuine exception is anything involving mains-voltage electricity through the relay, which is exactly why that part of the guide draws a hard line and says "don't wire that yourself yet." Outside of that one case, the worst a beginner's mistake usually does here is "nothing happens" — which makes this a genuinely safe project to experiment and learn by trial and error on.
