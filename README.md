<p align="center">
  <img src="assets/drumtronique-s-banner.jpg" alt="RealTimeAudioLab DRUMTRONIQUE-S — Advanced Sample Drum Machine" width="100%">
</p>

# RealTimeAudioLab DRUMTRONIQUE-S

**Advanced Sample Sculpting Drum Machine — ESP32-S3 / 2026**

[Deutsch](README_DE.md) · [Roadmap](docs/ROADMAP.md) · [DSP architecture](docs/ARCHITECTURE.md) · [MIDI](docs/MIDI_IMPLEMENTATION.md) · [Credits](docs/CREDITS.md)

![Status](https://img.shields.io/badge/status-in%20development-orange) ![Platform](https://img.shields.io/badge/platform-ESP32--S3-blue) ![Channels](https://img.shields.io/badge/channels-10-ef8500) ![License](https://img.shields.io/badge/firmware-GPL--3.0--only-green) ![Stage](https://img.shields.io/badge/stage-0.1A-lightgrey)

> **Development preview — not a production release.** V0.1A Stage 1 exists as source code. Host-side engine and WAV tests passed according to the included test report. Target compilation, hardware validation and real-time performance measurements are still pending. The promotional visuals depict the intended instrument and include roadmap features, not a verified firmware screenshot or proof of a finished product.

## Sample. Sculpt. Sequence. Perform.

DRUMTRONIQUE-S is the sample-based sibling of RealTimeAudioLab DRUMTRONIQUE. It combines a ten-channel sample engine with the sequencing and performance architecture of the original ESP32-S3 drum machine. Rather than pursuing a large sample library in working memory, the project focuses on transforming a small set of carefully selected sounds into expressive, evolving percussion.

Load up to ten mono WAV samples into PSRAM, assign one to each drum channel, shape the attack and body, change pitch or playback direction, add digital texture, and turn sound parameters into part of the rhythm through step locks and automation. The long-term vision is to combine conventional sample playback with creative DSP techniques such as slicing, micro-loops, non-linear playback, physical resonance and granular processing.

The original synthesis-based DRUMTRONIQUE remains a separate instrument. DRUMTRONIQUE-S is not an update that replaces it.

<p align="center"><img src="assets/drumtronique-s-hardware-concept.jpg" alt="DRUMTRONIQUE-S enclosure and display design concept" width="85%"></p>
<p align="center"><em>Enclosure and display artwork — design preview.</em></p>

## Two instruments, one performance philosophy

| | DRUMTRONIQUE | DRUMTRONIQUE-S |
|---|---|---|
| Sound source | Drum synthesis | PCM samples |
| Drum channels | 10 | 10 |
| Performance architecture | Pattern, song, locks, MIDI | Adapted from DRUMTRONIQUE |
| Sound design | Synthesis parameters | Sample sculpting and DSP |
| SD data | Original format | Separate sample-specific format |

## Stage 1 — what is already in the source

- Ten sample channels: BD, SD, CP, CH, OH, LT, MT, HT, RS and CY.
- PCM16 mono WAV loading (8–96 kHz source rates), full active kit in PSRAM, source-rate compensation and linear interpolation.
- Two playback lanes per channel, for a design capacity of up to 20 overlapping voices; not yet benchmarked on the target.
- Start/end, pitch, fine tune, reverse, attack, decay and velocity response.
- Punch/body shaping, pitch envelope, low-pass and high-pass filtering, drive, bit-depth and sample-rate reduction.
- Trigger-time randomisation of level, pitch and sample start; level, pan and three choke groups.
- Reused touchscreen and sequencing framework, pattern chaining, song arrangement, rolls, mute/solo, multiple parameter locks and automation recording.
- DIN MIDI and USB MIDI device support, MIDI Learn, Program Change and internal/external MIDI clock in the adapted source.
- 128 addressable kit, pattern and song slots; two development test kits exist, not a finished 128-kit factory library.

All 24 sound parameters are latched at the next trigger in Stage 1. Existing voices do not change continuously when a sound parameter is edited. Integration of the inherited features on the new engine still requires hardware validation.

## Beyond sample playback — development vision

<p align="center"><img src="assets/drumtronique-s-feature-overview.jpg" alt="DRUMTRONIQUE-S promotional overview of implemented and planned sound sculpting features" width="100%"></p>
<p align="center"><em>Feature concept artwork: includes future DSP and UI functions. The status table below is authoritative for the current development preview.</em></p>

| Creative module | Musical purpose | Status |
|---|---|---|
| Punch / Body | Shape the transient and the following sound body | Stage 1 source |
| Pitch envelope | Add impact, bends and electronic percussion character | Stage 1 source |
| Humanize | Vary level, tuning and start position per hit | Stage 1 source, basic |
| Digital color | Bit-depth reduction, sample-and-hold and drive | Stage 1 source |
| Advanced sample editor | Waveform, file browser, markers, zoom and preview | Planned |
| Slice Scan | Reorder segments of loops and percussion | Planned |
| Micro Loop | Turn short fragments into rhythmic or tonal textures | Planned |
| Sample Warp | Accelerate or decelerate playback, including pitch changes | Planned |
| Vintage Color | Extend digital color with inspired sampler character models | Planned |
| Resonator | Use samples to excite tuned or metallic resonances | Planned |
| Cross Modulation | Let one drum channel influence another | Planned |
| Granular Engine | Reconstruct sounds from overlapping grains | Planned, performance-dependent |
| Performance Macros | Control multiple destinations with expressive gestures | Planned |

The aim is a playable sound-design instrument, not an exact emulation of any commercial sampler. Planned features may change after performance tests.

## Technical foundation

| Property | Stage 1 design |
|---|---|
| Target | JC4827W543, ESP32-S3 at 240 MHz |
| Display | 480 × 272 touchscreen |
| Physical PSRAM | 8 MB |
| PCM bank limit | 6 MiB, subject to available memory and fragmentation |
| Sample format | RIFF WAV, signed PCM16 mono, 8–96 kHz |
| Output | 44.1 kHz, stereo, 32-bit I2S, PCM5102A |
| I2S block | 256 frames (~5.8 ms block budget) |
| Playback | Q16 read position, linear interpolation, Float32 DSP |
| Task layout | Audio on core 1; control, MIDI, UI and SD on core 0 |
| Storage | SD card; samples loaded before playback |

A fixed-gain linear stereo mixer avoids automatic voice-count-dependent attenuation. Pitch lookup tables are prepared at boot. Sample rendering does not perform SD reads. Detailed design and limitations are described in [DSP architecture](docs/ARCHITECTURE.md).

## Current constraints

- The old and new sample banks must fit in PSRAM simultaneously for a normal kit change. On load failure, the previous kit is intended to remain intact.
- Song arrangements use the current kit only. Automatic per-position sample-kit changes are deferred.
- File assignment is folder-based in Stage 1; a graphical sample browser and waveform editor are planned.
- The original DRUMTRONIQUE preset files are deliberately incompatible. The SD root is `/RTAL_DRUMTRONIQUE_S/`.
- A third overlapping hit on one channel replaces its oldest playback lane; click-free stealing and output headroom still need hardware tests.
- USB MIDI means MIDI device support, not USB audio or USB MIDI host.

## Development and release plan

The immediate milestone is to compile and test Stage 1 on the JC4827W543 hardware. After that, advanced sample editing and sound sculpting will be developed in larger, integrated stages. See the [development roadmap](docs/ROADMAP.md) for the proposed order and validation gates.

This teaser repository is a project preview. Source firmware and SD test kits may be published separately as clearly labelled development assets after the maintainer chooses to do so. No downloadable firmware binary is included in this teaser.

## Credits and open-source lineage

DRUMTRONIQUE builds on the work of [Federico Ciapi (fc79)](https://github.com/fc79), author of [drumtonic](https://github.com/fc79/drumtonic). RealTimeAudioLab adapted that foundation to ESP32-S3 and expanded the touch interface, storage, sequencing, locks, automation and MIDI facilities.

DRUMTRONIQUE-S retains the adapted platform architecture but replaces the original synthesis engine with a newly implemented sample playback engine. RTAL S-761 was consulted as a design reference for buffered WAV loading, PSRAM management and linear mixing; its untested fixed-point renderer was not copied.

The firmware is GPL-3.0-only. See [firmware license](docs/LICENSE), [credits](docs/CREDITS.md) and [original licensing notices](docs/ORIGINAL_LICENSING.md). Artwork and sample distribution rights must be handled separately; no third-party sample rights are implied by the firmware license. No endorsement by any upstream author is implied.

---
<p align="center"><strong>RealTimeAudioLab 2026 — SAMPLE · SCULPT · SEQUENCE · PERFORM</strong></p>
