# RTAL-EAI-008-Sample-Sculpting-Drum-Machine

> **Eight samples. Two ESP32-S3 processors. One instrument built to turn
> samples into something new.**

![RTAL Sample-Sculpting Drum Machine architecture](architecture.svg)

**RTAL Sample-Sculpting Drum Machine** is an experimental open-source
hardware drum machine currently in development at **RealTimeAudioLab**.

The idea is deliberately different from a conventional sample player: a
sample is not the finished sound --- it is the **raw material**.

Each of eight independent slots can load its own WAV file from SD card.
Source files may use different sample rates and may be mono or stereo.
On import they are converted into a deterministic internal format of
**32 kHz / mono**, optimized for a lightweight real-time engine on the
ESP32-S3.

The central design goal is even more ambitious:

## **Change pitch without automatically changing sample length.**

Alongside classic sampler-style playback, the project is intended to
provide a lightweight, drum-optimized **Pitch / Length Lock** mode,
extensive non-destructive sample shaping, per-voice effects routing,
resampling, and complete set storage --- without relying on
computationally expensive desktop-style DSP.

------------------------------------------------------------------------

## The architecture

``` mermaid
flowchart LR
    SD["SD Card<br/>WAV Library"] --> IMP["WAV Import<br/>Mono / Stereo<br/>various sample rates"]
    IMP --> CVT["Convert on Load<br/>32 kHz Mono"]
    CVT --> PS["PSRAM<br/>8 Working Samples"]
    PS --> V["8 independent<br/>Sample Voices"]
    V --> DSP["Pitch â¢ Length â¢ Start/End<br/>Envelope â¢ Filter â¢ Drive"]
    DSP --> TDM["8-channel TDM16<br/>32 kHz"]
    TDM --> FX["ESP32-S3 #2<br/>Voice FX + Mixer"]
    FX --> DAC["Stereo IÂ²S<br/>PCM5102A"]
```

The machine is split across **two ESP32-S3 processors**. This is
intentional: sample playback and transformation should not have to fight
the effects engine for CPU time.

### ESP32-S3 #1 --- Sample Engine

The first processor is responsible for:

-   8 independent sample slots
-   SD-card WAV loading
-   mono/stereo source detection
-   different source sample rates
-   conversion to internal **32 kHz mono**
-   PSRAM sample storage
-   Start / End / Reverse
-   envelopes
-   classic pitch playback
-   planned Pitch / Length Lock
-   filter, drive and Lo-Fi processing
-   MIDI and user interface
-   set management
-   offline sample rendering

The eight voices remain **mono and independent** all the way to the
second processor.

### ESP32-S3 #2 --- EFX / Final Mixer

``` mermaid
flowchart TB
    T["TDM16<br/>8 independent mono voices"] --> V1["Voice 1<br/>Voice FX â¢ Mix â¢ Volume â¢ Pan"]
    T --> V2["Voice 2<br/>Voice FX â¢ Mix â¢ Volume â¢ Pan"]
    T --> VN["Voices 3â¦7"]
    T --> V8["Voice 8<br/>Voice FX â¢ Mix â¢ Volume â¢ Pan"]
    V1 --> M["Stereo Mixer"]
    V2 --> M
    VN --> M
    V8 --> M
    V1 -. send .-> D["Shared Delay"]
    V2 -. send .-> R["Shared Reverb"]
    V8 -. send .-> D
    V8 -. send .-> R
    D --> M
    R --> M
    M --> O["Stereo IÂ²S â PCM5102A"]
```

Every voice can independently choose its **Voice FX, FX Mix/Volume and
panorama**. More expensive effects such as long delay and reverb are
shared send effects. This keeps the architecture flexible without
pretending that eight independent reverbs are free on embedded hardware.

------------------------------------------------------------------------

# Pitch without the usual sampler compromise

Traditional sample playback couples pitch and duration:

``` text
Pitch â  â playback faster â sample shorter
Pitch â  â playback slower â sample longer
```

That behaviour will remain available as **CLASSIC** mode because it is
musically useful.

The second mode is the research target:

``` text
CLASSIC
Sample â playback-rate change â Pitch + Length change

LENGTH LOCK
Sample â transient-aware lightweight process â Pitch change
                                      ââââââââ Length retained
```

The target is **not** a heavyweight FFT phase vocoder. The algorithm
will be developed specifically for drums and ESP32-S3 constraints: short
segments, inexpensive interpolation, transient awareness, deterministic
memory use and no unnecessary `pow()`, `sin()`, `tanh()` or similarly
expensive functions in the realtime path.

------------------------------------------------------------------------

# Sample Sculpting

The project is intended to go far beyond Start, End and Tune.

  Area          Planned parameters
  ------------- ---------------------------------------------------------
  Playback      Start, End, Reverse, One Shot
  Pitch         Coarse, Fine, Classic / Length Lock
  Time          independent length / stretch
  Dynamics      Attack, Hold, Decay, Level
  Tone          Cutoff, Resonance, filter modes
  Character     Drive, saturation, bit reduction, sample-rate reduction
  Position      start-position modulation / randomization
  Performance   Velocity routing, Choke Groups
  Mix           Voice FX, FX Mix, FX Volume, Pan
  Sends         Delay Send, Reverb Send
  Control       freely assignable physical controls

The design principle:

> **Load a sample. Transform it. Render it. Load the result again.
> Transform it again.**

------------------------------------------------------------------------

# Render. Reload. Resculpt.

Editing remains non-destructive until the user decides to create a new
sample.

``` mermaid
flowchart LR
    O["Original WAV<br/>never modified"] --> W["32 kHz Mono<br/>Working Sample"]
    W --> P["Pitch / Length"]
    P --> F["Filter / Drive / Lo-Fi"]
    F --> E["Envelope / Trim / Reverse"]
    E --> R["RENDER SAMPLE"]
    R --> N["New WAV<br/>32 kHz â¢ Mono â¢ PCM16"]
    N -->|optional| W2["Reload into Slot"]
```

A processed slot can be written to SD as a **new WAV**, while the
original remains untouched.

A future **Render + Reload** workflow turns resampling into part of the
instrument:

``` text
SNARE.WAV
   â
Pitch -7
   â
Drive + Filter
   â
RENDER + RELOAD
   â
Reverse + Pitch +12
   â
Bit reduction
   â
RENDER + RELOAD
   â
new sound
```

------------------------------------------------------------------------

# Eight freely assignable potentiometers

The hardware adds **8 physical potentiometers**, but they are not tied
to fixed functions.

An **MCP3208 12-bit ADC** provides the eight analog channels while
sharing the existing SPI infrastructure.

Example mapping:

``` text
POT 1 â Selected Slot Pitch
POT 2 â Filter Cutoff
POT 3 â Resonance
POT 4 â Sample Start
POT 5 â Sample End
POT 6 â Voice FX Mix
POT 7 â Reverb Send
POT 8 â Panorama
```

A different set can store a completely different mapping.

Planned mapping features include **parameter assignment, Min/Max range,
normal/inverted direction, smoothing, deadband and soft
takeover/pickup**.

------------------------------------------------------------------------

# Complete sets on SD

A set is intended to reconstruct the complete instrument state:

-   all eight sample file assignments
-   all slot parameters
-   pitch/time settings
-   envelopes and sample shaping
-   Voice FX routing
-   Delay/Reverb sends
-   panorama and levels
-   potentiometer assignments
-   global settings

``` text
/SETS/
    INDUSTRIAL_01/
        SET.CFG

/SAMPLES/
    FACTORY/
    USER/
    IMPORT/
```

The set format is planned to be **versioned and inspectable**, rather
than an opaque binary blob.

------------------------------------------------------------------------

# Why 8-channel TDM?

A normal stereo IÂ²S link would require the voices to be mixed before the
EFX processor.

That would destroy the independence we want.

``` text
Sampler ESP32-S3                         EFX ESP32-S3

Voice 1 ââ                              ââ Voice 1
Voice 2 ââ¤                              ââ Voice 2
Voice 3 ââ¤                              ââ Voice 3
Voice 4 ââ¤      TDM16 / 32 kHz          ââ Voice 4
Voice 5 ââ¼ââââââââââââââââââââââââââââââº ââ Voice 5
Voice 6 ââ¤       8 channels             ââ Voice 6
Voice 7 ââ¤                              ââ Voice 7
Voice 8 ââ                              ââ Voice 8
```

Panorama, Voice FX and send routing therefore happen **after** the eight
voices reach ESP32-S3 #2.

------------------------------------------------------------------------

# Proven WELLENBAD hardware foundation

The project deliberately reuses the proven **RTAL WELLENBAD** ESP32-S3
hardware layout.

## ESP32-S3 #1 --- Sample Engine

``` text
MIDI IN       GPIO40
MIDI OUT      GPIO39

OLED SCK      GPIO12
OLED MOSI     GPIO11
OLED CS       GPIO10
OLED DC       GPIO6
OLED RST      GPIO7

SD SCK        GPIO12
SD MOSI       GPIO11
SD MISO       GPIO13
SD CS         GPIO9

BUTTONS       21, 47, 45, 38, 4, 15, 3, 14
ENCODER       A=1, B=2, SW=42

TDM BCLK      GPIO18
TDM WS        GPIO16
TDM DATA      GPIO17

MCP3208 CS    GPIO5
```

## ESP32-S3 #2 --- EFX Engine

``` text
TDM RX
BCLK          GPIO8
WS            GPIO41
DATA          GPIO5

PCM5102A
BCLK          GPIO18
LRCK          GPIO16
DATA          GPIO17
```

The point is simple: **reuse hardware that already works and spend
development effort on the new audio architecture.**

------------------------------------------------------------------------

# Internal audio philosophy

**32 kHz â¢ mono voices â¢ lightweight realtime DSP**

The goal is not to win a specification-sheet contest. The goal is to
spend CPU budget where it creates musical possibilities.

Converting samples once during import gives the realtime engine a
predictable format and reduces memory bandwidth, inter-processor
bandwidth and format-dependent branching.

------------------------------------------------------------------------

# Development roadmap

``` mermaid
flowchart LR
    A["V0.1A<br/>TDM Link"] --> B["V0.1B<br/>Sample Core"]
    B --> C["V0.2<br/>Slot DSP"]
    C --> D["V0.3<br/>Pitch / Length Lock"]
    D --> E["V0.4<br/>Render + Resample"]
    E --> F["V0.5<br/>MIDI / Trigger"]
    F --> G["V0.6<br/>Sequencer"]
    G --> H["V0.7<br/>Performance / Modulation"]
```

### V0.1A --- current bring-up

The first firmware intentionally tests only the digital backbone:

-   8-channel TDM16
-   32 kHz
-   deterministic per-channel test signals
-   independent channel verification
-   error counters
-   EFX-side stereo monitor
-   WELLENBAD-compatible hardware

### V0.1B --- next

The first real sample path:

**SD WAV â source-format detection â mono/stereo conversion â 32-kHz
conversion â PSRAM â 8 slots â TDM â EFX processor**

The experimental DSP comes only after this path is stable.

------------------------------------------------------------------------

# Design rules

**Realtime stability before feature count.**

**No expensive DSP function just because it is convenient.**

**Measure first, optimize second.**

**Keep all eight voices independent as long as possible.**

**Never overwrite the original sample during editing.**

**Make resampling a creative feature, not a workaround.**

**Use the second ESP32-S3 for real architectural separation.**

------------------------------------------------------------------------

# What are we trying to build?

Imagine loading eight ordinary samples and ending with a kit that barely
resembles the source material.

A Kick retains its rhythmic duration while being pitched down. A Snare
is trimmed, driven, filtered and rendered. A Hi-Hat uses a completely
different insert effect and panorama. A field recording is reduced to a
tiny transient. The result is resampled, loaded again and transformed
another time.

And all eight voices still reach the second ESP32-S3 independently.

That is the direction of **RTAL Sample-Sculpting Drum Machine**.

Not:

> *How many WAV files can an ESP32 play?*

But:

> **How far can two inexpensive ESP32-S3 processors push a purpose-built
> sample instrument when the architecture is designed around realtime
> constraints from the beginning?**

------------------------------------------------------------------------

## Status

**Experimental / active development**

The architecture is defined and the first TDM link bring-up is underway.
Features, formats and DSP algorithms described here are development
targets and may evolve as measurements and listening tests show what
actually works.

------------------------------------------------------------------------

### RealTimeAudioLab

**RTAL Sample-Sculpting Drum Machine**\
*Samples are raw material.*