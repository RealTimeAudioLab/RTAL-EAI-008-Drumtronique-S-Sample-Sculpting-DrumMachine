# DRUMTRONIQUE-S MIDI · STAGE 1

DIN / USB MIDI Device. OMNI or channel 1–16. Note 53–62: BD SD CP CH OH LT MT HT RS CY. Note off/velocity zero ignored for one-shots. CC14 selects edit channel (0–127 to 0–9). CC7 master, CC32 bank 0 kit / 1 pattern / 2 song. PC 0–127. CC120 immediate silence, CC123 stops transport and allows tails to finish. F8/FA/FB/FC clock/transport according to existing implementation. CC22 (RAND LEVEL) input 4–103 scaled to 0–127. Existing optional performance CCs 80–85/87 and MIDI Learn retained. Parameter CC values otherwise 0–127.

| # | Parameter | MIDI CC | Funktion / Range |
|---:|---|---:|---|
| 1 | START | 106 | 0–100% |
| 2 | END | 109 | 0–100%; <= START silent |
| 3 | PITCH | 110 | ±24 st; 64 neutral |
| 4 | FINE | 111 | ±100 cent; 64 neutral |
| 5 | REVERSE | 112 | 64+ reverse |
| 6 | ATTACK | 115 | 0–200 ms + 16 frame fade |
| 7 | DECAY | 118 | 5 ms–4 s; 127 full |
| 8 | VELOCITY | 119 | 0–127 dynamic response |
| 9 | LPF | 75 | 127 bypass |
| 10 | HPF | 76 | 0 bypass |
| 11 | PUNCH | 86 | 64 neutral; 0.1–1.9x |
| 12 | BODY | 89 | 64 neutral; 0.1–1.9x |
| 13 | TRANS TIME | 90 | 1–100 ms |
| 14 | PITCH ENV | 77 | ±24 st initial offset; 64 neutral |
| 15 | P ENV TIME | 78 | 2–500 ms; rate interpolation |
| 16 | RAND LEVEL | 22 | 0–50% random attenuation |
| 17 | BIT DEPTH | 23 | 16–4 bits |
| 18 | DRIVE | 30 | soft saturation; 0 bypass |
| 19 | RATE RED | 28 | hold 1–32 frames |
| 20 | RAND PITCH | 52 | 0–±12 st |
| 21 | LEVEL | 29 | 0–127 gain |
| 22 | PAN | 102 | 64 center |
| 23 | CHOKE | 103 | 0–31 off; 32/64/96 group 1/2/3 |
| 24 | RAND START | 105 | 0–25% random start offset |

All parameters latched at hit; step locks override base values at trigger. No original-synth CC meanings remain except shared LEVEL/PAN/CHOKE slots.
