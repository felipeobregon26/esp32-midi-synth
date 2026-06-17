# ESP32 MIDI Synthesizer

A standalone synthesizer built with ESP32-S3 and Akai MPK Mini 3.
No computer needed — fully autonomous, live-performance ready.

![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![Platform](https://img.shields.io/badge/platform-ESP32--S3-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 🎹 What is this?

This project turns an **Akai MPK Mini 3** MIDI controller into a 
fully autonomous synthesizer using an **ESP32-S3** microcontroller 
as the brain — no laptop, no DAW, just plug into an amplifier and play.

---

## 🎯 Goals

- Receive MIDI from Akai MPK Mini 3 via USB OTG
- Generate real-time audio synthesis on the ESP32-S3
- Switch between synth patches with a physical encoder
- Control parameters (filter, reverb, volume) with knobs
- Output audio through analog guitar pedals to an amplifier

---

## 🧰 Hardware

| Component | Model | Role |
|---|---|---|
| Microcontroller | ESP32-S3 N16R8 | CPU + USB MIDI host |
| DAC | PCM5102A | I2S audio output 24-bit |
| Display | OLED SSD1306 0.96" | Patch name + octave |
| Patch selector | Rotary encoder KY-040 | Infinite patch switching |
| Parameters | 3x Potentiometers 10kΩ | Cutoff / Reverb / Volume |
| Octave controls | 2x Tactile buttons | Octave +/- |
| Audio output | 6.35mm stereo jack | Pro audio standard |

---

## 🔊 Signal Chain

Akai MPK Mini 3

│ USB MIDI (OTG)

▼

ESP32-S3 N16R8

│ I2S

▼

PCM5102A DAC

│ Analog audio

▼

Guitar pedals (reverb → chorus → delay)

│

▼

Amplifier / PA

---

## 🎛️ Synth Patches

| # | Name | Description |
|---|---|---|
| 1 | Lead | Square wave + filter + short delay |
| 2 | Pad | Sine wave + long attack + reverb |
| 3 | Bass | Sub oscillator + resonant filter |
| 4 | Keys | Triangle wave + percussive ADSR |

---

## 🗺️ Build Roadmap

- [x] Hardware selection and architecture design
- [x] Component sourcing (Temu / AliExpress)
- [x] Arduino IDE setup + libraries installed
- [ ] Stage 1 — Basic audio output (ESP32-S3 + PCM5102A)
- [ ] Stage 2 — USB MIDI reception from Akai
- [ ] Stage 3 — First real synthesis (MIDI → audio)
- [ ] Stage 4 — Physical controls (pots + buttons)
- [ ] Stage 5 — Patch system + encoder + OLED
- [ ] Stage 6 — Pro audio output + analog pedals
- [ ] Stage 7 — Final enclosure + power system

---

## 📚 Libraries

| Library | Author | Purpose |
|---|---|---|
| arduino-audio-tools | Phil Schatzmann | Audio synthesis + I2S |
| ESP32_Host_MIDI | sauloverissimo | USB MIDI host |
| Adafruit SSD1306 | Adafruit | OLED display |
| Adafruit GFX | Adafruit | Graphics core |

---

## 📁 Repository Structure

esp32-midi-synth/

├── README.md

├── hardware/

│   ├── components.md

│   └── wiring.md

├── firmware/

│   ├── stage1_audio/

│   ├── stage2_midi/

│   └── stage3_synth/

├── docs/

│   └── images/

└── CHANGELOG.md

---

## 🏗️ Build Progress

### Session 1 — 2026-06-16
- Defined full hardware architecture
- Selected ESP32-S3 as main platform
- Ordered all Stage 1-3 components via Temu
- Installed Arduino IDE 2.3.10 + all libraries
- Configured ESP32-S3 board (USB-OTG, 16MB flash, OPI PSRAM)
- Components arrived: ESP32-S3 N16R8, PCM5102A, protoboard, 
  jumpers, 6.35mm jacks

---

## 📍 Location

Built in Antofagasta, Chile 🇨🇱

---

## 👤 Author

**Felipe Obregon**
GitHub: [@felipeobregon26](https://github.com/felipeobregon26)