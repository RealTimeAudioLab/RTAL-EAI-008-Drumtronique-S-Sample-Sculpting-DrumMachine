<p align="center"><img src="assets/drumtronique-s-banner.jpg" alt="RealTimeAudioLab DRUMTRONIQUE-S" width="100%"></p>

# RealTimeAudioLab DRUMTRONIQUE-S

**Advanced Sample Sculpting Drum Machine — ESP32-S3 / 2026**

[English](README.md) · [Roadmap](docs/ROADMAP.md) · [DSP-Architektur](docs/ARCHITECTURE.md) · [MIDI](docs/MIDI_IMPLEMENTATION.md) · [Danksagung](docs/CREDITS.md)

![Status](https://img.shields.io/badge/status-in%20development-orange) ![Platform](https://img.shields.io/badge/platform-ESP32--S3-blue) ![Channels](https://img.shields.io/badge/channels-10-ef8500) ![License](https://img.shields.io/badge/firmware-GPL--3.0--only-green)

> **Entwicklungsvorschau — kein fertiger Release.** V0.1A STAGE 1 liegt als Quellcode vor. Die Host-Tests der Engine und des WAV-Parsers sind laut Testprotokoll bestanden. ESP32-Kompilierung, Hardwarevalidierung und Echtzeitmessungen stehen noch aus. Die Werbegrafiken zeigen das angestrebte Instrument einschließlich geplanter Funktionen; sie sind keine bestätigten Firmware-Screenshots.

## Sample. Sculpt. Sequence. Perform.

DRUMTRONIQUE-S ist das samplebasierte Schwesterprojekt von RealTimeAudioLab DRUMTRONIQUE. Es verbindet zehn Sample-Kanäle mit dem bereits entwickelten Performance- und Sequencer-Konzept der ESP32-S3-Drum-Machine.

Im Mittelpunkt steht nicht eine möglichst große Anzahl von Samples, sondern deren kreative Bearbeitung. Bis zu zehn WAV-Samples pro Kit werden vollständig in den PSRAM geladen. Aus einfachen Ausgangsklängen sollen durch Transientenbearbeitung, Tonhöhenmodulation, digitale Klangfärbung und rhythmische Parameterwechsel neue, eigenständige Percussion-Sounds entstehen.

Die langfristige Vision umfasst zusätzlich Slice Scan, Micro Loops, nichtlineare Wiedergabegeschwindigkeit, Resonatoren und granulare Klangerzeugung. Die ursprüngliche synthetische DRUMTRONIQUE bleibt als eigenständiges Instrument erhalten.

<p align="center"><img src="assets/drumtronique-s-hardware-concept.jpg" alt="Gehäuse- und Displaykonzept" width="85%"></p>
<p align="center"><em>Gehäuse- und Displaymotiv — Designvorschau.</em></p>

## Zwei Instrumente, ein Bedienkonzept

| | DRUMTRONIQUE | DRUMTRONIQUE-S |
|---|---|---|
| Klangerzeugung | Drum-Synthese | PCM-Samples |
| Drum-Kanäle | 10 | 10 |
| Performance | Pattern, Song, Locks, MIDI | Übernommene und angepasste Plattform |
| Sounddesign | Syntheseparameter | Sample Sculpting und DSP |
| SD-Daten | Ursprüngliches Format | Eigenständiges Sample-Format |

## Bereits im Quellcode von STAGE 1 enthalten

- Zehn Sample-Kanäle: BD, SD, CP, CH, OH, LT, MT, HT, RS und CY.
- PCM16-Mono-WAV-Import (8–96 kHz Quellrate), vollständiger Sample-Speicher im PSRAM, Quellratenkorrektur und lineare Interpolation.
- Zwei Playback-Lanes je Kanal, entsprechend einem Entwicklungsziel von bis zu 20 überlappenden Stimmen.
- Start/End, Pitch, Fine, Reverse, Attack, Decay und Velocity.
- Punch/Body, Pitch Envelope, Tiefpass, Hochpass, Drive, Bit-Tiefen- und Sampleratenreduktion.
- Zufällige Variationen von Level, Pitch und Startposition; Level, Pan und drei Choke Groups.
- Touch-Bedienung, Pattern-Sequencer, Pattern Chaining, Song-Arrangement, Rolls, Mute/Solo, Multi Parameter Locks und Automation Recording aus der angepassten Basis.
- DIN MIDI, USB MIDI Device, MIDI Learn, Program Change und interne/externe MIDI Clock im angepassten Quellcode.
- Je 128 adressierbare Kit-, Pattern- und Song-Speicherplätze; bislang zwei Test-Kits, keine fertige Factory Library mit 128 Kits.

Alle 24 Soundparameter werden in STAGE 1 beim nächsten Trigger pro Stimme übernommen. Bereits laufende Stimmen werden nicht kontinuierlich nachgeregelt. Die Integration der übernommenen Funktionen muss auf der Zielhardware geprüft werden.

## Kreative DSP-Funktionen — unsere Entwicklungsvision

<p align="center"><img src="assets/drumtronique-s-feature-overview.jpg" alt="Werbegrafik mit vorhandenen und geplanten DSP-Funktionen" width="100%"></p>
<p align="center"><em>Konzeptgrafik inklusive zukünftiger Funktionen; maßgeblich ist der Status in der folgenden Tabelle.</em></p>

| Modul | Klangliche Möglichkeiten | Status |
|---|---|---|
| Punch / Body | Anschlag und Klangkörper formen | STAGE 1 Quellcode |
| Pitch Envelope | Kick-Punch, Pitch-Drops, elektronische Percussion | STAGE 1 Quellcode |
| Humanize | Level, Tonhöhe und Start pro Trigger variieren | STAGE 1, Basisumfang |
| Digital Color | Bitcrusher, Sample-and-Hold und Sättigung | STAGE 1 Quellcode |
| Advanced Sample Editor | Wellenform, Browser, Marker, Zoom, Preview | Geplant |
| Slice Scan | Sample-Abschnitte rhythmisch neu anordnen | Geplant |
| Micro Loop | Kurze Ausschnitte als rhythmische oder tonale Texturen | Geplant |
| Sample Warp | Beschleunigen und Abbremsen inklusive Pitch-Änderung | Geplant |
| Vintage Color | Zusätzliche historische Sampler-Klangmodelle als Annäherung | Geplant |
| Resonator | Gestimmte und metallische Resonanzen erzeugen | Geplant |
| Cross Modulation | Gegenseitige Modulation der Drum-Kanäle | Geplant |
| Granular Engine | Klang aus überlappenden Sample-Fragmenten | Geplant, leistungsabhängig |
| Performance Macros | Mehrere Parameter gleichzeitig steuern | Geplant |

DRUMTRONIQUE-S ist eine eigenständige Drum Machine, keine exakte Emulation kommerzieller Sampler. Der geplante Funktionsumfang hängt von den Echtzeitmessungen ab.

## Technische Basis

| Eigenschaft | STAGE 1 Zielkonfiguration |
|---|---|
| Hardware | JC4827W543, ESP32-S3, 240 MHz |
| Display | 480 × 272 Touch |
| PSRAM | 8 MB physisch |
| PCM-Bank | Max. 6 MiB, abhängig von freiem Speicher und Fragmentierung |
| Sample-Format | RIFF WAV, PCM16 Mono, 8–96 kHz |
| Audioausgabe | 44,1 kHz, Stereo, 32-Bit-I2S, PCM5102A |
| Blockgröße | 256 Frames (ca. 5,8 ms Zeitbudget) |
| Engine | Q16-Leseposition, lineare Interpolation, Float32-DSP |
| Task-Aufteilung | Audio Core 1; GUI, MIDI, Control und SD Core 0 |
| Speicherung | SD-Karte, Sample-Daten vor Wiedergabe geladen |

Der lineare Stereo-Mixer vermeidet eine automatische Pegelabsenkung in Abhängigkeit von der Stimmenzahl. Pitch-Tabellen werden beim Start vorbereitet. Im Audio-Rendering erfolgen keine SD-Zugriffe. Details: [DSP-Architektur](docs/ARCHITECTURE.md).

## Einschränkungen der ersten Entwicklungsstufe

- Beim regulären Kit-Wechsel müssen bisherige und neue Sample-Bank gleichzeitig in den PSRAM passen. Bei Ladefehlern soll das bisherige Kit erhalten bleiben.
- Songs arbeiten vorerst ausschließlich mit dem aktuell geladenen Kit.
- Sample-Zuordnung erfolgt über feste WAV-Dateinamen in Kit-Ordnern; Wellenformeditor und grafischer Dateibrowser folgen später.
- Original-Presets sind nicht kompatibel. Neuer SD-Pfad: `/RTAL_DRUMTRONIQUE_S/`.
- Der dritte überlappende Trigger eines Kanals ersetzt die älteste Stimme. Klickfreiheit und Pegelreserven sind noch zu validieren.
- USB MIDI bezeichnet den Device-Modus, nicht USB Audio oder USB MIDI Host.

## Entwicklungsplanung

Zunächst werden Kompilierung, Audio, Touch, MIDI, Kit-Wechsel und Echtzeitstabilität von STAGE 1 auf der JC4827W543-Hardware überprüft. Danach folgen die erweiterten Editor- und Sculpting-Funktionen in größeren Entwicklungsschritten. Siehe [Roadmap](docs/ROADMAP.md).

Dieses Teaser-Repository ist eine Projektvorschau. Firmware-Quellcode und SD-Test-Kits können zu einem späteren, bewusst gekennzeichneten Entwicklungsrelease bereitgestellt werden. Ein Firmware-Binary ist nicht Bestandteil des Teasers.

## Danksagung und Open Source

Ein besonderer Dank gilt [Federico Ciapi (fc79)](https://github.com/fc79) für das ursprüngliche Projekt [drumtonic](https://github.com/fc79/drumtonic). RealTimeAudioLab hat dessen Grundlage auf den ESP32-S3 portiert und um Touch-GUI, Speicherverwaltung, Sequencer, Parameter Locks, Automation und MIDI erweitert.

DRUMTRONIQUE-S übernimmt die angepasste Plattformarchitektur, ersetzt jedoch die ursprüngliche Drum-Synthese durch eine eigenständige Sample Engine. RTAL S-761 diente als Designreferenz für gepufferte WAV-Ladevorgänge, PSRAM und lineares Mixing; dessen ungetesteter Fixed-Point-Renderer wurde nicht übernommen.

Die Firmware steht unter GPL-3.0-only. Siehe [Firmware-Lizenz](docs/LICENSE), [Credits](docs/CREDITS.md) und [ursprüngliche Lizenzhinweise](docs/ORIGINAL_LICENSING.md). Bild- und Sample-Rechte sind getrennt zu beachten. Es wird keine Unterstützung oder Freigabe durch die ursprünglichen Autoren behauptet.

---
<p align="center"><strong>RealTimeAudioLab 2026 — SAMPLE · SCULPT · SEQUENCE · PERFORM</strong></p>
