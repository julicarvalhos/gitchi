# brain

Keeps the pet's state and applies the rules.

- `pet.py`: the rules, in **pure Python with no dependencies**, so it can later run on MicroPython on the ESP32.
- HTTP server (FastAPI): receives events and serves the state to the bodies.
