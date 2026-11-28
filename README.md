# MD-Synth

Wavetable synth firmware for the **M5Stack Cardputer ADV** (ESP32-S3, 8 MB flash, no PSRAM). It is a one-channel MIDI sound module with an on-device editor — not a tracker or groovebox. It was called MothTrio until 27 November 2026.

This repository publishes the official **binary** and user docs only. The source code is closed and is not included.

- Pages: https://shard76-dark.github.io/MD-Synth-Cardputer-ADV/
- Release: https://github.com/shard76-dark/MD-Synth-Cardputer-ADV/releases/tag/v0.2.0-rc1

## Current release: 0.2.0-rc1

| | |
|---|---|
| File | `MD-Synth-0.2.0-rc1-cfae955-idf-cardputer-adv.bin` |
| Size | 1,203,264 bytes |
| SHA-256 | `2e09170f1615db355c13af452b04521931cd9923237ef372f711cc0370bf9f7c` |
| Image | ESP32-S3 application image (starts with byte `E9`). No bootloader or partition table. |

This is the build installed in M5Launcher slot `0x2B0000` on the author's Cardputer ADV. USB MIDI enumerated as "MD-Synth", and BLE MIDI advertised, connected, paired (Just Works), and unpaired from a PC. A full play-through, and pairing from an Akai MPC Live II, have not been confirmed in the notes for this build.

Turn the volume down the first time you load a patch. The firmware can play through the Cardputer ADV speaker and the 3.5 mm jack.

## Features

- Polyphony of 1–5 notes, or mono with legato and glide.
- Each note has **3 layers**. Each layer has **2 wavetable oscillators** (table and position, 32 warp modes, unison 1–8 with detune, blend, width, range, pan and phase), plus a sub oscillator, noise, a state-variable filter (low-pass, high-pass and band-pass at 12/24 dB, notch and peak, with drive and mix), and three envelopes (amp, filter, pitch/mod).
- 2 LFOs, 4 macros, and an 8-slot modulation matrix.
- Effects: drive, bit crush, chorus, flanger, phaser, delay, reverb, 3-band EQ, compressor, and a safety limiter.
- 38 factory presets: 22 MD-Synth originals plus 16 original FM sounds in the FM-1 category.
- **USB-MIDI** and **BLE-MIDI** can run at the same time, and each can be switched off on the MIDI page. Every parameter is on 14-bit NRPN; CC 0–31 are 14-bit MSB/LSB pairs.
- AUTO quality keeps the voice count inside a CPU budget: unison thins first, then the oldest note fades when the load is too high.

The oscillators follow the behaviour described in [SHRUB's public guide](https://shrub.audio/guide/). No SHRUB code, wavetables or presets are included. "SHRUB", "Xfer", "FM-1" and "M-VAVE" are names of their owners, used only to describe compatibility or a category of sounds.

## Install with M5Launcher

Install only the application `.bin` from the [v0.2.0-rc1 release](https://github.com/shard76-dark/MD-Synth-Cardputer-ADV/releases/tag/v0.2.0-rc1). Do not flash a full-device image or a partition table.

1. Copy `MD-Synth-0.2.0-rc1-cfae955-idf-cardputer-adv.bin` to a FAT32 microSD card. Confirm the SHA-256 above (`sha256sum` on Linux or macOS, `Get-FileHash` on Windows).
2. Boot [M5Launcher](https://github.com/bmorcelli/Launcher), press Enter on its splash, open the SD browser, and install that file.
3. Use a free slot, or one you are happy to replace, so existing MothDeck or TinyTalk slots stay as they are.
4. The next boot that starts this slot shows the MD-Synth splash (the MothDeck moth mark, the name, and the version) for about 1.8 seconds or until you press a key, then the PRESET page.

To return to Launcher, power off and power on, and press a key during the Launcher start screen. MD-Synth only occupies the slot Launcher installed it into.

An optional SD card may hold:

    /mothtrio/presets/*.mtp                 saved MD-Synth presets
    /moth/instruments/<name>/manifest.txt   MothDeck / MothVoice patches (loaded into layer 1)

The folder is still called `/mothtrio/` for compatibility, and preset files still start with a `mothtrio-patch 1` header. Saving a preset creates `/mothtrio/presets` if it is missing.

## On the keyboard

- `Tab` / `Shift+Tab`: next / previous page (PRESET, PLAY, VOICE, LAYER, OSC A, OSC B, SUB+NOISE, FILTER, ENV1–3, LFO+MACRO, MATRIX, FX, MIDI).
- `;` / `.`: move up / down. `,` / `/`: change the value (`Shift` for coarse steps). `Del`: reset to the default.
- `1` `2` `3`: edit one layer. `0`: edit all layers (also MIDI CC 9).
- PRESET page: `Enter` loads, `,` / `/` jump category, `s` saves to the SD card.
- PLAY page: two-row piano keyboard, `z` / `x` change octave, `Space` toggles sustain.
- `` ` `` or the G0 button: all sound off.

## USB and BLE MIDI

- USB appears as a MIDI device named **MD-Synth** (serial `MT0001`). There is no serial console on this build.
- BLE advertises as **MD-Synth** (8 characters) with the standard BLE-MIDI service. Pairing is Just Works (no PIN). The device can keep up to three bonds, and it will accept a repeat pairing if the host has lost its keys.
- Both transports can be on at once. Each can be turned off on the MIDI page.
- One MIDI channel in (omni by default; set 1–16 on the MIDI page). Notes, velocity, pitch bend, aftertouch, sustain, program change, and the usual panic CCs (120 / 121 / 123) are recognised.
- If you previously paired an older build that would not connect, forget that bond on the host before pairing this one.
- On an Akai MPC Live II: MIDI settings → Bluetooth, pair **MD-Synth**, and play pads on its channel. If a first pair fails, forget the bond and try again.

## Licence

The official binary is free to download and use on a Cardputer ADV you own. All rights in the firmware and its source are reserved; the source is not published. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
