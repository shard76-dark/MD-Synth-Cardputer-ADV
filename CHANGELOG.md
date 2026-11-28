# Changelog

## 0.2.0-rc1 (27 November 2026)

The first public binary. This is the image installed in M5Launcher slot `0x2B0000` on the author's Cardputer ADV.

- Renamed from MothTrio to **MD-Synth**. USB shows "MD-Synth", BLE advertises "MD-Synth", and the boot splash uses the MothDeck moth mark with the name and version (about 1.8 seconds, or until a key is pressed). For compatibility the SD folder is still `/mothtrio/`, preset files still use a `mothtrio-patch 1` header, and the USB serial is still `MT0001`.
- BLE MIDI pairing works with Just Works, bonding, and up to three stored bonds. A host that has lost its keys can pair again. The MIDI service is visible in the advertisement. An earlier candidate did not advertise and should not be used.
- USB-MIDI and BLE-MIDI can run together, and each can be switched off on the MIDI page.
- One MIDI channel; polyphony 1–5 or mono with legato and glide; 3 layers per note with 2 wavetable oscillators, sub, noise, filter, 3 envelopes, 2 LFOs, 4 macros and an 8-slot mod matrix.
- Effects: drive, bit crush, chorus, flanger, phaser, delay, reverb, 3-band EQ, compressor, and a safety limiter.
- 38 factory presets: 22 originals plus 16 original FM sounds in the FM-1 category.
- Every parameter is on 14-bit NRPN; CC 0–31 are 14-bit pairs.
- AUTO quality thins unison and fades the oldest note when the CPU budget is exceeded, without stealing a second note that is already fading.
- Presets load and save on the SD card. A save on a fresh card creates `/mothtrio/presets`.
- The published image is a plain application `.bin` for M5Launcher (no bootloader or partition table).

Device checks on this build: the image was written only to slot `0x2B0000` and verified; USB enumerated as "MD-Synth"; BLE advertised, connected, paired, accepted a CC, and unpaired from a PC. A full musical play-through, and pairing from an MPC Live II, are not yet recorded as done.

## 0.1.0 (26 November 2026)

Internal first build. Not released and not flashed.
