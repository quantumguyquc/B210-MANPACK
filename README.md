# B210-MANPACK

**A modern, military-inspired high-power traffic handling radio built around the Ettus B210 (AD9361) Software Defined Radio.**

> ⚠️ **Status:** Design concept / project README. This repository documents an *architecture*, not a buildable product. Nothing here authorizes transmission outside your license class, and some features described below are **deliberately excluded** for legal reasons (see [Legal & Ethics](#legal--ethics)).

---

## Table of Contents

- [Overview](#overview)
- [Why a PRC-25 Reimagined?](#why-a-prc-25-reimagined)
- [What This Project Is / Is Not](#what-this-project-is--is-not)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [How It Works](#how-it-works)
  - [Receive Chain](#receive-chain)
  - [Transmit Chain](#transmit-chain)
  - [HF Below 70 MHz: The Transverter Problem](#hf-below-70-mhz-the-transverter-problem)
  - [Timing & Geo-location](#timing--geo-location)
  - [Software Stack](#software-stack)
- [Frequency & Power Plan](#frequency--power-plan)
- [Power & Ruggedization](#power--ruggedization)
- [Defensive EW: Sensing, DF, and Anti-Jam](#defensive-ew-sensing-df-and-anti-jam)
- [Legal & Ethics](#legal--ethics)
- [Repository Layout (Planned)](#repository-layout-planned)
- [Roadmap](#roadmap)
- [License](#license)

---

## Overview

The classic **AN/PRC-25** was the Vietnam-era manpack HF radio — the workhorse that kept squads talking when infrastructure didn't exist. This project reimagines that doctrine for today: a rugged, man-portable, high-power traffic handling radio where the *entire modem is software*.

At its heart is the **Ettus Research B210** — an AD9361-based 2×2 MIMO SDR covering **70 MHz – 6 GHz** with **56 MHz of instantaneous bandwidth** — surrounded by the "analog muscle" it doesn't have: high-power amplifiers, HF transverters, filtering, ruggedization, and a real power supply.

The goal is a single box that can:

- Handle **army-style traffic nets** (message forwarding, store-and-forward, checklists) on HF and VHF/UHF ham bands
- Run modern **digital modes** (FT8/FT4, FreeDV, M17, APRS, Winlink) natively in software
- **Sense and map the RF environment** passively (spectrum monitoring, direction finding) — no transmit required
- **Survive**: MIL-spec-style environmental hardening, 28 V vehicle bus compatibility, field-repairable modules

## Why a PRC-25 Reimagined?

| PRC-25 (1968) | B210-MANPACK (this project) |
|---|---|
| 2–12 MHz HF, crystal-controlled channels | 1.8–54 MHz HF via transverter + 70 MHz–6 GHz direct |
| ~20 W BB-390 battery | 100 W – 1.5 kW PEP options (band dependent) |
| Fixed channels, analog SSB | Full SDR: any mode, any waveform, OTA-updatable |
| 38 lbs + BB-390 | Target: < 20 lbs with LiFePO₄ |
| One mode | FT8, FreeDV, M17, APRS, Winlink, PSK — all in one box |

## What This Project Is / Is Not

**Is:** a lawful, amateur-radio-compliant concept for a high-power software-defined field radio with passive reconnaissance and *defensive* anti-jam capabilities.

**Is not:** a jammer, an IMSI catcher, a false-base-station, or anything designed to transmit without authorization. Those functions are illegal for civilians in virtually every jurisdiction and are explicitly out of scope. See [Legal & Ethics](#legal--ethics).

## Key Features

- 🔩 **SDR core:** Ettus B210 / AD9361, 2×2 MIMO, 70 MHz–6 GHz, 56 MHz instantaneous BW
- 📡 **High power:** switchable PA modes — QRP (~5 W), field (~100 W), base/kW-class option on HF
- 🌐 **Multi-band:** HF 1.8–54 MHz via transverter, 6 m/2 m/70 cm/23 cm direct, L-band experimental
- 💾 **Traffic handling:** store-and-forward message system, Winlink gateway node, APRS position reporting
- ⏱️ **GPS-disciplined clock:** FT8-grade time sync, geo-tagged traffic, antenna pointing
- 🛰️ **Passive RF sensing:** wideband spectrum watch, 2-channel direction finding (receive-only)
- 🛡️ **Defensive anti-jam:** adaptive frequency agility — the radio *runs away from* interference
- 🪖 **Rugged:** sealed aluminum chassis, MIL-connector option, MIL-STD-1275 28 V vehicle bus tolerance

## System Architecture

```
                    ┌─────────────────────────────────────────────────┐
                    │                B210-MANPACK                     │
                    │                                                   │
  Antenna ──┬── T/R Relay ──┬──► HF PA (LDMOS, 1.8–54 MHz) ──► HF      │
            │   / LPF bank   │                                          │
  HF port ──┤               │      ┌──────────────┐                      │
            │               ├─────►│  AD9361     │                      │
  VHF port ──┤  BPF bank    │      │  B210 core  │◄── USB 3.0 ──► SBC  │
            │               │      │  70 MHz–6 GHz│         (Ruggedized  │
  UHF port ──┘  (2m/70cm)   │      └──────▲───────┘          Linux)      │
                             │             │ 10 MHz / 1 PPS               │
                             │        GPSDO module ─── GPS antenna        │
                             │                                           │
                    LiFePO₄ battery + charge mgmt ◄── 12–28 V DC input    │
                    (MIL-STD-1275 transient protected)                     │
                    └─────────────────────────────────────────────────┘
```

## How It Works

### Receive Chain

1. **Antenna → protection limiter → T/R relay → band select filter.** The limiter (gas discharge tube + TVS diode array) protects the front end from transmitted energy and external RF.
2. **HF path:** the external transverter down-converts 1.8–54 MHz into an IF window inside the AD9361's 70 MHz–6 GHz range. The B210 does the heavy lifting: digital filtering, AGC, and demodulation.
3. **VHF/UHF path:** signals in the 70 MHz–6 GHz window hit the AD9361 directly. The **second receive channel** enables MRC diversity reception and phase-coherent direction finding.
4. **Digitization:** 12-bit ADC at up to 61.44 MSPS → USB 3.0 → host.

### Transmit Chain

1. Software generates the waveform on the host (GNU Radio / UHD / mode software).
2. The B210 DAC outputs at roughly **0 dBm** — a line-level RF signal. **All real power comes from the external PA.**
3. The PA bank is band-switched: LDMOS push-pull for HF, GaN/LDMOS MMIC for VHF/UHF. ALC from the SDR closes the loop for clean SSB/FT8, and the sequencer keys T/R before audio.
4. Per-band low-pass filtering (relay-switched) keeps harmonics and spurs within amateur spectral limits.

### HF Below 70 MHz: The Transverter Problem

The AD9361's native floor is **70 MHz**, so every HF band below that (160 m through 6 m) needs an external **up/down converter**:

- Double-balanced mixer (Mini-Circuits ADE-1+ class)
- Synthesized LO from an ADF4350/ADF4351-class PLL, phase-locked to the GPSDO for stability
- Band-pass filtering on RF and IF sides to suppress mixer products

This is the same trick modern ham transverters use — we're just making it a built-in, switched module instead of a box on the desk.

### Timing & Geo-location

- A GPS module provides **1 PPS + NMEA**; the 1 PPS disciplines the reference clock feeding the AD9361's external clock input.
- Result: FT8-grade frequency stability, accurate UTC for digital modes, GPS coordinates for APRS position reports and geo-tagged traffic logs.

### Software Stack

| Layer | Component | Role |
|---|---|---|
| Radio driver | **UHD** (Ettus) | USB 3.0 transport, tuning, gain control |
| DSP framework | **GNU Radio** | Custom flowgraphs: diversity combining, DF algorithms, spectrum watch |
| Modes | WSJT-X / FreeDV / M17 / APRS | Digital voice & data modes |
| Traffic | **Winlink** gateway + custom message store | Store-and-forward traffic handling, NRSC/NTS-style message priorities |
| OS | Ruggedized Linux SBC (e.g., CM4-class) | Boot-to-app, read-only rootfs for field reliability |

## Frequency & Power Plan

| Band | Range | Method | Target power | Notes |
|---|---|---|---|---|
| HF WARC | 1.8–54 MHz | Transverter + LDMOS PA | 100 W (field), kW-class option | Auto antenna coupler |
| 6 m | 50–54 MHz | Transverter or direct IF trick | 100 W | E-skip friendly |
| 2 m | 144–148 MHz | Direct (AD9361) | 50–150 W | GaN PA option |
| 70 cm | 420–450 MHz | Direct | 50 W | Diversity RX |
| 23 cm | 1240–1300 MHz | Direct | Experimental | EME potential |

> **Power is band- and jurisdiction-dependent.** Transmit power limits, antenna gain rules, and band plans vary by country and license class. The radio should ship with region-locked power profiles.

## Power & Ruggedization

- **Input:** 12–28 V DC, tolerant of MIL-STD-1275 vehicle-bus transients (TVS + input filter)
- **Battery:** internal LiFePO₄ pack with BMS; solar input option for field ops
- **Budget targets:** ~200 W draw in HF 100 W mode, ~150 W in VHF mode, < 15 W in RX-only sensing mode
- **Chassis:** sealed aluminum, gasketed lid, conformal-coated PCBs, sealed connectors (MIL-DTL-38999 or sealed N/SMA)
- **Environmental targets:** MIL-STD-810 style drop/shock/vibration/sand/dust/fungus testing (self-imposed, not certified)

## Defensive EW: Sensing, DF, and Anti-Jam

This project includes the *legal* half of electronic warfare — **receiving and understanding**, never interfering:

1. **Passive spectrum watch:** the B210's 56 MHz instantaneous bandwidth + scanning gives a real-time spectrum picture. Log and classify signals; useful for ARES/ARRL-style interference hunting and propagation research.
2. **Direction finding (receive-only):** the 2×2 MIMO channels support phase-comparison and correlative-interometry DF. Point an antenna, find a source. Legal because it transmits nothing.
3. **Defensive anti-jam (the opposite of a jammer):** when the radio detects a jammed or interfered-with frequency, its waveform control **hops away adaptively** — frequency agility and error-coding hardening so traffic keeps flowing *despite* interference. This is resistance, not disruption.

These features make the radio genuinely useful in contested RF environments without breaking any law.

## Legal & Ethics

This section is not boilerplate — it's a design constraint.

- **Jamming is illegal.** Intentionally transmitting interference violates radio regulations essentially everywhere (in the U.S., 47 U.S.C. § 704 and FCC rules carry severe fines and criminal exposure). This project contains **no jammer design, no jammer waveform, and no jamming feature**, and none will be added.
- **IMSI catchers / fake base stations are illegal without authorization.** Civilian possession and operation is prohibited in most jurisdictions; cellular interception also implicates wiretapping and privacy law. This project contains **no cellular-stack functionality** of that kind, and none will be added.
- **Amateur operation requires a license** and compliance with your national regulator (FCC in the U.S., Ofcom in the U.K., etc.). High-power operation, third-party traffic, and encryption all have additional rules — amateur radio encryption for business purposes is prohibited in most places; this project limits crypto to *privacy of personal message content where lawful*, never to conceal unlawful traffic.
- **Passive receive-only functions** (sensing, DF) are generally the most legally tolerant, but check your local laws — some frequencies and activities are restricted even for listening.

The design philosophy: **be the radio that survives interference, not the one that creates it.**

## Repository Layout (Planned)

```
B210-MANPACK/
├── README.md                 ← you are here
├── docs/
│   ├── architecture.md        detailed block diagrams & signal flow
│   ├── power-budget.md        supply sizing calculations
│   ├── transverter.md         HF converter design notes
│   └── legal.md               jurisdiction-specific notes
├── hw/
│   ├── pa-hf/                HF amplifier schematic & BOM
│   ├── pa-vhf/               VHF/UHF amplifier notes
│   ├── transverter/           mixer + LO board
│   └── power/                supply & battery management
├── sw/
│   ├── flowgraphs/            GNU Radio companion files
│   ├── df/                   direction-finding DSP
│   ├── traffic/              Winlink/message store glue
│   └── profiles/             region-locked power/band profiles
└── firmware/                 SBC image build & boot-to-app
```

## Roadmap

- [x] Concept & architecture (this README)
- [ ] Block diagram refinement & power budget calculations
- [ ] Transverter feasibility bench test (mixer + ADF435x evaluation boards)
- [ ] PA selection and dummy-load thermal testing
- [ ] GNU Radio flowgraph prototype: diversity RX + FT8 on 2 m
- [ ] Passive DF demo with two B210s or B210 + reference channel
- [ ] Enclosure mockup and field trial (receive-only first!)
- [ ] Licensed on-air validation within power limits

## License

Design documentation and software in this project are released under the **MIT License** unless otherwise noted. Hardware designs derived from third-party SDR boards (Ettus B210) remain subject to their respective licenses — check Ettus/Ettus Research terms before commercial use.

---

*Built by hams, for the field. Transmit legally, sign your name, and keep the traffic moving.*
