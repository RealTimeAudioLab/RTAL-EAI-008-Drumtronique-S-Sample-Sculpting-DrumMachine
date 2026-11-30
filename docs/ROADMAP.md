# Development roadmap / Entwicklungs-Roadmap

[English README](../README.md) · [Deutsche README](../README_DE.md)

**Baseline:** V0.1A STAGE 1, source available; host tests reported passed; target build and hardware verification pending. This roadmap is a proposal, not a commitment to dates or features.

| Stage | English | Deutsch | Validation gate / Freigabekriterium |
|---|---|---|---|
| 1 | Sample engine integration, 24 sound parameters, ten channels, kit loading | Sample Engine, 24 Parameter, zehn Kanäle, Kit-Import | Target compilation; all pads, MIDI, storage, locks, song CURRENT, audio timing |
| 2 | Waveform editor, sample browser, zoom, markers, preview and PSRAM improvements | Wellenformeditor, Browser, Zoom, Marker, Vorhören und Speicherverwaltung | Safe load failures, kit transitions, responsive UI |
| 3 | Slice Scan, Micro Loop, Sample Warp | Sample-Zerlegung, Mikro-Loops und variable Wiedergabegeschwindigkeit | Bounds, fades, rhythmic alignment, DSP load |
| 4 | Resonator, cross modulation, extended vintage color | Resonator, Kanalmodulation, historische Sampler-Klangfärbung | Stable resonance, controlled modulation, bypass and headroom |
| 5 | Granular engine with bounded grain pool | Granular Engine mit begrenztem Grain-Pool | Worst-case CPU and memory, no deadline violations |
| 6 | Performance macros, expanded locks and automation | Performance-Makros, erweiterte Locks und Automation | Deterministic precedence, MIDI control, save/recall |
| 7 | Factory library (target: 128 kits), optimization and integration | Factory Library (Ziel: 128 Kits), Optimierung und Integration | Rights-cleared samples, storage checks, performance regression |
| 8 | Release candidate and bilingual documentation | Release Candidate und zweisprachige Dokumentation | Hardware-confirmed system tests and release review |
| 1.0.0 | Stable release | Finaler Release | Explicit hardware approval |

## Design principles / Entwicklungsprinzipien

- Keep the original DRUMTRONIQUE separate. / Originalprojekt eigenständig erhalten.
- Maximum ten resident sample assignments per kit; playback lanes may overlap. / Maximal zehn Sample-Zuordnungen je Kit; Playback-Stimmen können sich überlagern.
- Modular processing with bypass, bounded resources and no SD access in the audio renderer. / Modulare DSP-Bearbeitung mit Bypass, begrenzten Ressourcen und ohne SD-Zugriffe im Audioloop.
- Preserve the established sequencing workflow and avoid overcrowding the touchscreen. / Sequencer-Bedienkonzept erhalten und Touch-GUI übersichtlich halten.
- Do not trade real-time stability for feature count. / Echtzeitstabilität vor maximalem Funktionsumfang.
- Publish only original or properly licensed samples. / Nur eigene oder entsprechend lizenzierte Samples veröffentlichen.

## Stage 1 test gate / STAGE 1 Hardwarefreigabe

- [ ] Arduino ESP32 compilation and upload / Kompilierung und Flashen
- [ ] Boot, display and touch / Start, Display und Touch
- [ ] All ten samples, playback and sound parameters / Alle zehn Samples und Klangparameter
- [ ] Retriggers, overlapping lanes, rolls and choke / Mehrfachtrigger, Rolls, Choke
- [ ] Kit save/load, rename, failure preservation / Kit-Verwaltung und Fehlerbehandlung
- [ ] Sequencer, locks, automation, pattern chaining and CURRENT KIT songs
- [ ] DIN / USB MIDI device, external clock and program change
- [ ] Worst-case timing, clipping, PSRAM and I2S diagnostics

The host test report is included in [TEST_RESULTS.txt](TEST_RESULTS.txt). No checkbox is pre-checked: these are target tests, not host tests.
