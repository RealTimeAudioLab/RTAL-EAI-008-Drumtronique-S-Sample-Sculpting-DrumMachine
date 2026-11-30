# DSP architecture / DSP-Architektur

[English README](../README.md) · [Deutsche README](../README_DE.md)

This technical preview describes the Stage 1 design, not measured ESP32 performance. / Diese technische Vorschau beschreibt den Entwurf von STAGE 1, keine gemessene ESP32-Performance.

## Signal flow / Signalfluss

```mermaid
flowchart TD
    A[SD card: PCM16 mono WAV] --> B[Core 0: WAV validation and loading]
    B --> C[PSRAM: up to ten samples]
    C --> D[Core 1: 2 playback lanes per channel]
    E[MIDI / touch / sequencer / locks] --> D
    D --> F[Q16 read position and linear interpolation]
    F --> G[Pitch envelope and randomization]
    G --> H[Filters and digital color]
    H --> I[Punch / body and amplitude shaping]
    I --> J[Fixed-gain stereo mixer]
    J --> K[32-bit I2S / PCM5102A]
```

The diagram is conceptual: pitch modulation controls the read increment rather than operating as a separate audio effect after interpolation. / Die Darstellung ist konzeptionell: Pitch-Modulation beeinflusst den Leseschritt, nicht das bereits interpolierte Audiosignal als separater Effekt.

## Playback / Wiedergabe

EN: Samples remain in signed 16-bit PCM in PSRAM. A Q16 position tracks the source sample index; adjacent samples are blended using linear interpolation. The playback increment compensates for source rate and pitch. Reverse playback moves the position backwards. Pitch tables are initialized at boot. Each trigger snapshots its parameter values, allowing step locks without altering the state of a previous overlapping voice.

DE: Die Samples verbleiben als vorzeichenbehaftete PCM16-Daten im PSRAM. Eine Q16-Leseposition adressiert die Sample-Daten; benachbarte Werte werden linear interpoliert. Der Leseschritt berücksichtigt Quellrate und Tonhöhe. Reverse kehrt die Leserichtung um. Pitch-Tabellen werden beim Booten vorbereitet. Pro Trigger werden Parameter übernommen, sodass Step Locks nicht nachträglich auf eine zuvor gestartete Stimme wirken.

Conceptual formulas / Prinzipformeln:

- Interpolation: `y = (1-f) * x[i] + f * x[i+1]`, with fractional position `f`.
- Nominal playback ratio: `r = source_rate / output_rate * 2^(semitones/12)`.
- PCM storage: `bytes = frames * 2` for mono PCM16.
- I2S block budget: `256 / 44100 ≈ 5.805 ms`.

These formulas describe the method; they do not imply band-limited resampling or exact hardware timings. / Keine Aussage über bandbegrenztes Resampling oder gemessene Hardware-Laufzeiten.

## Sound shaping / Klangbearbeitung

| Module | Stage 1 approach / Ansatz |
|---|---|
| Punch & Body | Separate onset and body gain; adjustable transition time / Getrennte Verstärkung von Anschlag und Klangkörper |
| Pitch envelope | Initial pitch offset returning toward base pitch / Initialer Pitch-Versatz mit Rückkehr zur Grundtonhöhe |
| Filtering | LPF / HPF with neutral bypass settings / Filter mit neutralen Bypass-Einstellungen |
| Digital color | Bit-depth quantization, sample-and-hold, saturation / Quantisierung, Sample-and-Hold, Sättigung |
| Humanize | Per-trigger random level, pitch and start offset / Zufallsvariation je Anschlag |
| Envelope | Attack, decay, velocity / Einschwingen, Abklingen, Dynamik |
| Choke | Three groups; short fade on affected other channels / Drei Gruppen, kurzes Ausblenden betroffener anderer Kanäle |

## Memory and task layout / Speicher und Task-Aufteilung

EN: Core 0 validates and loads a new bank; the audio task switches banks at a block boundary and acknowledges the handover before the old bank is freed. Up to 6 MiB of PCM per bank is configured, subject to free PSRAM, a 512 KiB reserve at preflight and fragmentation. The temporary coexistence of banks limits direct switching of large kits. Stage 1 does not stream from SD during rendering. A failed load should preserve the active kit; a stalled audio acknowledgement can require a restart.

DE: Core 0 prüft und lädt die neue Bank. Core 1 übernimmt sie am Blockrand und bestätigt den Wechsel, bevor die alte Bank freigegeben wird. Konfiguriert sind bis zu 6 MiB PCM je Bank, abhängig vom freien PSRAM, einer 512-KiB-Reserve beim Preflight und Fragmentierung. Die temporäre Koexistenz beider Bänke begrenzt direkte Wechsel großer Kits. STAGE 1 streamt während des Renderings nicht von SD. Ein Ladefehler soll das aktuelle Kit erhalten; eine ausbleibende Audio-Bestätigung kann einen Neustart erfordern.

## Mixing and performance / Mixing und Performance

EN: Two lanes per channel make 20 concurrent lanes a design capacity, not a measured polyphony result. A third hit replaces the oldest lane on that channel and may cause a click. Fixed-gain mixing avoids changing other voices when new sounds are triggered. Overload is limited at the output; clipping, headroom, I2S write errors, deadline misses and UI responsiveness must be measured on target. XRUN counters reflect write errors or short writes, not a complete DMA-underrun measurement.

DE: Zwei Lanes pro Kanal ergeben 20 mögliche gleichzeitige Lanes als Architekturziel, nicht als gemessene Polyphonie. Der dritte Anschlag ersetzt die älteste Lane des Kanals und kann klicken. Lineares Mixing mit festem Gain vermeidet Pegeländerungen anderer Stimmen beim Hinzufügen von Sounds. Übersteuerung wird begrenzt; Clipping, Headroom, I2S-Schreibfehler, Deadline-Verletzungen und GUI-Reaktion sind auf Hardware zu prüfen. XRUN-Zähler erfassen Schreibfehler bzw. Kurzschreiben, nicht jeden möglichen DMA-Underrun.

## Planned extensions / Geplante Erweiterungen

Slice Scan, Micro Loop, Sample Warp, Resonator, Cross Modulation, Granular Engine and Performance Macros are roadmap items. They are not present in Stage 1. The [roadmap](ROADMAP.md) records the proposed validation gates.

Slice Scan, Micro Loop, Sample Warp, Resonator, Cross Modulation, Granular Engine und Performance Macros sind Entwicklungsziele und noch nicht Bestandteil von STAGE 1. Die [Roadmap](ROADMAP.md) beschreibt die vorgesehenen Freigabekriterien.

Source basis: Stage 1 firmware README, MIDI map, credits and included host-test report. This is not a new benchmark or independent test report.
