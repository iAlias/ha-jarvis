# Jarvis for Home Assistant

[![Buy me a coffee](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ialias)

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026.9%2B-18bcf2)
[![Home Assistant Marketplace](https://img.shields.io/badge/Marketplace-custom%20repository-41BDF5)](https://www.home-assistant.io/)
![DeepSeek](https://img.shields.io/badge/LLM-DeepSeek-4d6bfe)
![License](https://img.shields.io/badge/license-MIT-2a6e4e)

🇮🇹 [Leggi in italiano](README.it.md)

A Jarvis-style assistant for [Home Assistant](https://www.home-assistant.io/), with
[DeepSeek](https://platform.deepseek.com/) as its brain. Type or talk to it from Assist: it
controls your home, tells you its state and answers questions in the tone of an English butler.
It is designed for Italian speakers: the example phrases are in Italian.

Status: first of four planned parts (see [Roadmap](#roadmap)).

## What it does

- **Controls the home:** lights, climate, covers, plugs, scenes and scripts you expose to Assist.
- **Reports the state of the home:** temperatures, doors, consumption, presence.
- **Chats:** general questions, explanations, calculations.
- **Answers on its own, without DeepSeek:** time, date, weather and timers. Faster, free and
  works without internet.
- **Does no harm:** covers and valves move only after you say yes; locks, alarm, gates and
  garage are never controlled by voice.
- **Answers to several names:** you choose the invocation words, for example "Jarvis" or "Alfredo".

## Requirements

- Home Assistant 2026.9.0 or later.
- A DeepSeek API key, created at <https://platform.deepseek.com/api_keys>.

## Installation

### From the Home Assistant Marketplace (recommended)

1. Open **Settings → Marketplace**.
2. Select **Add from link** in the upper-right corner.
3. Paste `https://github.com/iAlias/ha-jarvis` and select **Add** (type **Integration**, if asked).
4. Open **Jarvis**, select **Install** and restart if asked.
5. **Settings → Devices & services → Add integration → Jarvis**, then paste your DeepSeek API key.

On Home Assistant 2026.10 or older, use HACS instead: **Custom repositories**, category **Integration**.

Jarvis checks the key and configures itself. If Home Assistant already has a speech-to-text and
a text-to-speech engine, it also creates the "Jarvis" voice assistant. Otherwise it shows a
notification with the steps to add it by hand.

## Usage

Open Assist, choose the **Jarvis** assistant and type, or press the microphone:

- "Accendi la luce del salotto" (turn on the living room light)
- "Che temperatura c'è in camera?" (what is the bedroom temperature?)
- "Spiegami cos'è un buco nero" (explain what a black hole is)

Jarvis sees and controls only the devices you expose under **Settings → Voice assistants →
Expose**.

## Command safety

| Devices | What Jarvis does |
|---|---|
| Locks, alarm, gates, garage, motorised doors | Never controls them by voice: it sends you to the app. It can report their state. |
| Covers, blinds, valves | Asks for confirmation and moves them only if you answer yes. |
| Everything else | Acts immediately. |

Scripts exposed to Assist bypass this check: if one opens your gate, do not expose it.

## The Jarvis button

The integration adds a **Jarvis** card: a button that starts listening on tap, without a wake
word. Edit the dashboard → **Add card** → search for **Jarvis**. In YAML:

```yaml
type: custom:jarvis-card
```

| Option (all optional) | Purpose |
|---|---|
| `name` | Name shown under the button. |
| `pipeline_id` | Assistant to open. If missing, the one linked to Jarvis. |
| `color` | Button colour, for example `#ff7043`. |

In the Home Assistant app the button opens the app's listening mode. In a browser the microphone
works only if Home Assistant is reached over HTTPS.

## Settings

**Settings → Devices & services → Jarvis → Configure**.

| Field | Purpose |
|---|---|
| Invocation words | The names you call it by. At least one is required. |
| Personality | Character and style of the replies. Accepts Home Assistant templates. |
| Model | `deepseek-flash` is fast and cheap; `deepseek-v4-pro` is more capable but slower. |
| Tools | Keep **Assist** to let it read and control the home. Without it, it only chats. |

Changes apply from the next request, without a restart.

## Costs

DeepSeek is pay-as-you-go. With `deepseek-flash` a typical request costs less than one US cent.
Current prices: <https://api-docs.deepseek.com/quick_start/pricing>.

## Privacy

DeepSeek receives your sentences, the replies, the names and states of the devices you expose to
Assist and the results of actions. It does not receive audio, Home Assistant credentials or
unexposed devices. The API key stays in Home Assistant storage and is not written to the logs.

## Troubleshooting

| Problem | What to do |
|---|---|
| Invalid API key | Check you copied it in full, or create a new one. |
| Credit exhausted | Top up your DeepSeek credit. |
| Cannot connect | Check Home Assistant's internet connection and retry. |
| Home Assistant asks to reconfigure Jarvis | The key was revoked: enter a new one. |
| A device is not found | Expose it under Settings → Voice assistants → Expose. |
| The "Jarvis" assistant is missing | Settings → Voice assistants → Add assistant, and pick Jarvis as conversation agent. |

For technical details see **Settings → System → Logs** and search for `jarvis`.

## Roadmap

1. **Core** (this version): brain, settings, home and conversation.
2. **PC ears:** a Windows program with continuous listening, your own wake words and PC commands.
3. **HA ears:** your own wake words on voice devices connected to Home Assistant.
4. **Security:** an alert when a new device connects to Jarvis or to your home network.

In this version invocation words are recognised inside the sentence, but the microphone is still
started with the Assist button.

## Development

```
uv venv .venv --python 3.14
uv pip install --python .venv/Scripts/python.exe -r requirements_local.txt
.venv/Scripts/python -m pytest tests/unit
```

Tests in `tests/unit` do not depend on Home Assistant. Tests in `tests/ha` require Linux and run
on GitHub Actions. Design notes and plan are in `docs/superpowers/` (in Italian).

## License

[MIT](LICENSE)
