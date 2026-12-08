# gitchi

A cute, tamagotchi-style virtual pet that lives next to my computer and **feeds on my commits**.

It starts as a tiny window in the corner of the screen and will later move into a small physical device (ESP32 + OLED screen).

## How it works

```
   commits                    BRAIN                     BODY / BODIES
 ┌────────────┐   event   ┌────────────────┐   state  ┌─────────────────┐
 │ git commit │ ────────▶ │ keeps state    │ ───────▶ │ desktop window  │  phase 1
 │ (git hook) │   POST    │ applies rules  │ ───────▶ │ ESP32 + OLED    │  phase 2
 └────────────┘           └────────────────┘          └─────────────────┘
```

- **Brain**: a background service that keeps the pet's state (hunger, mood, age, evolution) and applies the rules.
- **Body**: only draws the pet and sends interactions back (petting, feeding).
- **Hook**: tells the brain every time I commit.

Brain and body are separate so the body can be swapped (desktop → device) without losing the pet.

## Structure

| Folder | Contents |
|---|---|
| `brain/` | pet rules (pure Python) and HTTP server |
| `body-desktop/` | transparent always-on-top window |
| `body-device/` | ESP32 firmware (phase 2) |
| `hooks/` | git hooks that feed the pet |
| `docs/` | design decisions and the event contract |

## Roadmap

- [ ] **Phase 1**: brain + hook + desktop window
- [ ] **Phase 2**: ESP32 with OLED as a second body
- [ ] **Phase 3**: the brain moves into the ESP32

## Status

Still an egg.
