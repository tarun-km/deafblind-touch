# Sparsh (working name)

> Turn phone messages into Morse/braille-cell vibration patterns and type back on a braille-style screen keyboard, no display hardware needed.

Part of the **[Open-Source Arena](https://github.com/tarun-km/opensource-arena)**: free, open-source tools that help disabled people live independently. Read [why this exists](ABOUT.md).

Status: **Build**: a real gap remains, and this project designs and builds the answer.

## At a glance

| Metric | Value |
|---|---|
| Problems solved | 2 |
| Highest priority | 24/125 |
| Average severity / reach / feasibility | 4.0 / 2.0 / 3.0 (out of 5) |
| How well existing tools cover it | 2.0/5 on average (lower = bigger gap) |
| People it serves | DeafBlind |
| India-specific problems | 0 of 2 |
| Estimated effort for v1 | M (1-3 months) |
| Problems backed by published sources | 2 of 2 (2 citations) |

## Who it is for

A DeafBlind adult in India who reads braille or tactile signs, with an 8,000-rupee Android phone and no braille display.

## The one job it must do flawlessly

Read and send a WhatsApp or SMS message using only touch and vibration.

## Version 1

- Vibration output of text in Morse and braille-cell patterns with adjustable speed
- 6-key screen braille input (multi-touch)
- Incoming SMS/WhatsApp notification text delivered as vibration
- Pairing guide for Bluetooth braille displays
- Helper-assisted one-time setup
- Training mode to learn patterns

**Deliberately not in v1:**

- Navigation
- Tactile signing support
- Own hardware

## Usability bar (non-negotiable)

- Fully usable with no sound and no sight
- Haptic confirmations
- Offline
- Helper-free daily use

## How we will know it works

Success is measured with real users, not demos:

- 5 of 8 DeafBlind users send a 10-word message unaided after a 2-hour training
- Reading accuracy over 85% at 8 words per minute

## Why people will use it

Braille displays cost hundreds of dollars; they already own the phone.

## What exists today, and the gap

| Problem | Best existing solution | Covers it | What is still missing |
|---|---|---:|---|
| DHH-012 Vibrotactile communication for DeafBlind without braille | Braille displays (costly); Morse vibration utilities; nothing for tactile reading without braille hardware | 2/5 | Low-cost vibrotactile text reading |
| DHH-023 Smartphone accessibility for DeafBlind users | TalkBack with Bluetooth braille display; Android braille keyboard (input only) | 2/5 | No-display reading for DeafBlind |

We only build where a real gap remains. If you know a free, working solution we missed, please open an issue: we would rather point people to it than duplicate it.

## Problems this project solves

Each row is also an open issue you can pick up.

| ID | Problem | Group | Severity | Reach | Feasibility | Priority | Existing solution covers it | Verdict |
|---|---|---|---:|---:|---:|---:|---:|---|
| [DHH-012](docs/problems/DHH-012.md) | Vibrotactile communication for DeafBlind without braille | DeafBlind | 4/5 | 2/5 | 3/5 | **24**/125 | 2/5 | Build |
| [DHH-023](docs/problems/DHH-023.md) | Smartphone accessibility for DeafBlind users | DeafBlind | 4/5 | 2/5 | 3/5 | **24**/125 | 2/5 | Build |

Scores are 1 to 5 and are researcher judgements, not measurements. Priority = severity x reach x feasibility (max 125).

## How it reaches people

Sense International India, Helen Keller Institute and similar NGOs; F-Droid and Play Store.

## Technical direction

Android AccessibilityService, VibrationEffect waveform API, AOSP TalkBack braille keyboard code.

**Builds on or contributes to:**

- TalkBack / BrailleBack (AOSP)
- BRLTTY

## Risks

Phone vibration may be too coarse for fast reading; very small user group; training burden.

## Validate with

DeafBlind adults and trainers at DeafBlind-focused NGOs.

## Citations

1. <https://arxiv.org/pdf/2205.04802>
2. <https://eprints.whiterose.ac.uk/id/eprint/220639/1/Beyond%20the%20fingertips%20imagining%20haptic%20technologies.pdf>

Market context for assistive technology (prices, market sizes, WHO access figures) is in the hub: [market-context.md](https://github.com/tarun-km/opensource-arena/blob/main/research/market-context.md).

## Contributing

Everyone is welcome: fork this repo, create your own branch, and send a pull request. I am open to changes to anything here, including the scope and the design, as long as it serves the people this is for. If you live with the disability this project serves, your feedback matters most. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

## Disclaimer

This project is at the research and design stage. The problem statements were researched with AI-assisted web research; unsourced entries and verdicts about existing tools are researcher judgement and may be wrong. It is not a medical device or an emergency service, and nothing here should be relied on for health or safety until it has been tested with real users and qualified professionals. Product names mentioned belong to their owners. Full disclaimer: [ABOUT.md](ABOUT.md#disclaimer-these-projects-belong-to-everyone).

## Licence

[MIT](LICENSE). Free for everyone, forever.
