# GitHub-Veröffentlichung — Anleitung

## Repository-Vorschlag

- Name: `RTAL-DRUMTRONIQUE-S`
- Beschreibung (EN): `ESP32-S3 sample-based drum machine in development: 10 channels, creative DSP, performance sequencing and touchscreen control.`
- Beschreibung (DE): `Samplebasierte ESP32-S3-Drum-Machine mit zehn Kanälen, kreativem DSP und Performance-Sequencer – in Entwicklung.`
- Topics: `esp32-s3`, `arduino`, `drum-machine`, `sampler`, `sample-playback`, `audio-dsp`, `midi`, `sequencer`, `psram`, `lvgl`, `embedded-audio`, `realtimeaudiolab`

## So veröffentlichst du den Teaser

1. Neues Repository unter RealTimeAudioLab anlegen. Der Name oben ist ein Vorschlag; keine bestehende Repository-URL wird vorausgesetzt.
2. Den Inhalt des entpackten Ordners `DRUMTRONIQUE-S_GitHub_Teaser` in das Repository-Stammverzeichnis übernehmen. `README.md`, `README_DE.md`, `assets/` und `docs/` müssen auf derselben Verzeichnisebene bleiben. `publishing/` enthält redaktionelle Vorlagen; dieser Ordner kann lokal bleiben.
3. Repository-Beschreibung und Topics übernehmen. Als Social Preview `assets/drumtronique-s-social-preview.jpg` auswählen (1280 × 640 Pixel).
4. Für die Ankündigung die passende Sprachversion aus `publishing/ANNOUNCEMENT_*.md` verwenden, beispielsweise als Discussion, sofern aktiviert.
5. Optional den Release-Entwurf verwenden, aber erst nach eigener Entscheidung als Pre-release veröffentlichen. Für einen reinen Teaser ist kein GitHub-Release erforderlich.
6. Nach der Hardwarebestätigung README, Roadmap und Statushinweise aktualisieren. Erst dann die Firmware als geprüften Entwicklungsstand kennzeichnen.

## Bilder

| Datei | Verwendung |
|---|---|
| `drumtronique-s-banner.jpg` | README-Titelmotiv |
| `drumtronique-s-hardware-concept.jpg` | Gehäuse- und Displaymotiv |
| `drumtronique-s-feature-overview.jpg` | Funktionsvision im README |
| `drumtronique-s-social-preview.jpg` | Social Preview, proportional eingepasst ohne Textbeschnitt |

Die drei Originalmotive wurden unverändert und ohne erneute JPEG-Kompression übernommen. Nur die Social Preview wurde aus dem Banner abgeleitet. Die Bilder nennen auch geplante Funktionen; die README-Bildunterschriften und Status-Tabellen erläutern den tatsächlichen Entwicklungsstand. Bildrechte vor öffentlicher Verbreitung prüfen.

## Lizenz und Firmware

Der Teaser enthält keine Firmware-ZIP, kein Binary und keine WAV-Dateien. Die Firmware-Lizenz und die ursprünglichen Lizenzhinweise sind zur Dokumentation in `docs/` enthalten. Sie gelten nicht automatisch für die Bilder. Vor einer späteren Quellcode-Veröffentlichung die vollständige Firmware mit ihrer GPL-3.0-only-Lizenz und den ursprünglichen Hinweisen bereitstellen. Die Firmware-Lizenz gehört dann auch in das entsprechende Quellcode-Verzeichnis.

## Aktualisierung der Statusangaben

Der aktuelle Stand beruht auf `RTAL_DRUMTRONIQUE_S_V0_1A_STAGE1_UNTESTED.zip` und dem vorhandenen SD-Testpaket. Der Teaser selbst führt keine neuen Firmware- oder Hardwaretests durch. Angaben zu 20 Stimmen, 128 Factory-Kits und erweiterten DSP-Modulen sind Architekturkapazitäten beziehungsweise Entwicklungsziele, keine Hardwarebestätigung.
