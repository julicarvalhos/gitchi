# Event contract

The one thing that **never changes** between phases: a commit becomes a `POST /event` to the brain, whether it runs on the computer or on the ESP32.

Planned fields:

| field | example |
|---|---|
| `repo` | `NextWatch` |
| `lines` | `42` |
| `message` | `fix: correct filter` |
