# VIBE FM: THE RACK

Here are the proposed rack layouts and signal-routing diagrams for the 8-channel modular studio.

1. Overall rack architecture
```mermaid
flowchart TB
    R["VIBE FM: THE RACK"]
    R --> C["8 Configurable Channels"]
    C --> I["Instruments"]
    C --> S["Synth FX"]
    C --> A["Audio FX"]
    I --> DX["DX7 / OPL3 / Drum Synth"]
    S --> L["LFO / ADSR / Arpeggiator"]
    A --> F["Echo / Reverb / Chorus"]
    C --> P["Rear Patch Bay"]
    P --> O["Audio / MIDI / CV Outputs"]
    O --> M["Master Mixer"]
    style R fill:#243e5c,color:#fff
    style I fill:#206b4b,color:#fff
    style S fill:#8a621c,color:#fff
    style A fill:#245c91,color:#fff
```

2. Eight-channel front rack

Each channel contains a configurable collection of modules.
```text
+----------------------------------------------------------------+
|                    VIBE FM - THE RACK                          |
|          [FRONT] [REAR] [MIXER] [PATCH BAY]                    |
+----------------------------------------------------------------+
| CH 1  | CH 2  | CH 3  | CH 4  | CH 5  | CH 6  | CH 7  | CH 8  |
|-------|-------|-------|-------|-------|-------|-------|-------|
| MIDI  | MIDI  | AUDIO | MIDI  | CV    | MIDI  | AUDIO | MIDI  |
| IN    | IN    | IN    | IN    | IN    | IN    | IN    | IN    |
|-------|-------|-------|-------|-------|-------|-------|-------|
| DX7   | OPL3  | EQ    | DRUM  | LFO   | ARP   | REV   | MIDI  |
|       |       |       | SYNTH |       |       |       | PROC  |
|-------|-------|-------|-------|-------|-------|-------|-------|
| LFO   | ADSR  | COMP  | SEQ   | CV    | DX7   | ECHO  | NOTE  |
|       |       |       |       | MIXER |       |       | FILTER|
|-------|-------|-------|-------|-------|-------|-------|-------|
| CHORUS| PHASER| REV   | DIST  | S&H   | DELAY | EQ    | MIDI  |
|       |       |       |       |       |       |       | OUT   |
|-------|-------|-------|-------|-------|-------|-------|-------|
| REV   | ECHO  |       | LIMIT |       | REV   |       |       |
|-------|-------|-------|-------|-------|-------|-------|-------|
| + ADD | + ADD | + ADD | + ADD | + ADD | + ADD | + ADD | + ADD |
|-------|-------|-------|-------|-------|-------|-------|-------|
| OUT   | OUT   | OUT   | OUT   | CV OUT| OUT   | OUT   | MIDI  |
| 1/2   | 3/4   | 5/6   | 7/8   |       | 1/2   | 3/4   | OUT   |
|-------|-------|-------|-------|-------|-------|-------|-------|
| PAN   | PAN   | PAN   | PAN   | DEPTH | PAN   | PAN   |       |
| M S   | M S   | M S   | M S   |       | M S   | M S   |       |
+----------------------------------------------------------------+
| MASTER MIXER                          [L] [R]  [MAIN OUT]      |
+----------------------------------------------------------------+
```

The module positions are logical slots. Modulation modules such as LFOs connect to parameters rather than necessarily passing audio through themselves.

3. Individual instrument rack

A selected channel could expand to show full-size rack equipment.
```text
+--------------------------------------------------------------+
| CHANNEL 1 - DX7 PAD                            [M] [S] [X]  |
+--------------------------------------------------------------+
| MIDI INPUT                                                    |
| Source: MIDI In 1         Channel: 1          [ACTIVITY]      |
+--------------------------------------------------------------+
| INSTRUMENT: YAMAHA DX7                                       |
|                                                              |
| [ALGORITHM 5] [OP1] [OP2] [OP3] [OP4] [OP5] [OP6]           |
|                                                              |
| PATCH: E.PIANO 1                   [EDIT] [LOAD] [SAVE]      |
+--------------------------------------------------------------+
| SYNTH FX: LFO                                                |
|                                                              |
| Waveform: SINE       Rate: 2.5 Hz       Depth: 35%          |
|                                                              |
| Destination: DX7 Operator 2 Level                            |
+--------------------------------------------------------------+
| AUDIO FX: CHORUS                                             |
|                                                              |
| Rate: 0.8 Hz       Depth: 45%       Mix: 30%                |
+--------------------------------------------------------------+
| AUDIO FX: CONVOLUTION REVERB                                 |
|                                                              |
| IR: Large Concert Hall                                      |
|                                                              |
| Pre-delay: 25 ms    Wet: 35%       Dry: 100%               |
+--------------------------------------------------------------+
| OUTPUT: AUDIO 1/2                                            |
|                                                              |
| Volume: -6 dB       Pan: Centre       [L METER] [R METER]   |
+--------------------------------------------------------------+
| [+ ADD INSTRUMENT] [+ ADD SYNTH FX] [+ ADD AUDIO FX]         |
+--------------------------------------------------------------+
```
4. MIDI, instrument, modulation and audio routing
```mermaid
flowchart LR
    MIDI["MIDI IN"] --> ARP["Arpeggiator"]
    ARP --> DX7["DX7 Instrument"]
    DX7 --> CH["Chorus"]
    CH --> DL["Echo"]
    DL --> RV["Convolution Reverb"]
    RV --> OUT["Audio OUT"]

    LFO["LFO"] -. "Operator Level CV" .-> DX7
    ENV["ADSR"] -. "Wet Mix CV" .-> RV
    CLK["Master Clock"] -. "Sync" .-> ARP
    CLK -. "Tempo" .-> DL

    style DX7 fill:#176b49,color:#fff
    style LFO fill:#a16a18,color:#fff
    style ENV fill:#a16a18,color:#fff
    style RV fill:#1762a0,color:#fff
    style DL fill:#1762a0,color:#fff
    style CH fill:#1762a0,color:#fff
```

Solid connections carry MIDI or audio. Dotted connections represent control and synchronisation.

5. Rear rack and patch bay
```text
+--------------------------------------------------------------+
| THE RACK - REAR PANEL                         [FLIP TO FRONT]|
+--------------------------------------------------------------+
|                                                              |
| CHANNEL 1 - DX7                                             |
| +----------------------------------------------------------+ |
| | AUDIO    IN L (o) IN R (o) OUT L (o) OUT R (o)           | |
| | MIDI     IN   (o)         OUT   (o)                     | |
| | CV       IN   (o)         OUT   (o)                     | |
| | GATE     IN   (o)         OUT   (o)                     | |
| | CLOCK    IN   (o)         OUT   (o)                     | |
| +----------------------------------------------------------+ |
|                                                              |
| CHANNEL 2 - OPL3                                            |
| +----------------------------------------------------------+ |
| | AUDIO    IN L (o) IN R (o) OUT L (o) OUT R (o)           | |
| | MIDI     IN   (o)         OUT   (o)                     | |
| | CV       IN   (o)         OUT   (o)                     | |
| | GATE     IN   (o)         OUT   (o)                     | |
| | CLOCK    IN   (o)         OUT   (o)                     | |
| +----------------------------------------------------------+ |
|                                                              |
| CHANNELS 3 - 7                                              |
| +----------------------------------------------------------+ |
| | Configurable audio / MIDI / CV / gate / clock sockets    | |
| +----------------------------------------------------------+ |
|                                                              |
| CHANNEL 8 - MASTER / UTILITY                                 |
| +----------------------------------------------------------+ |
| | AUDIO    IN L (o) IN R (o) OUT L (o) OUT R (o)           | |
| | MIDI     IN   (o)         OUT   (o)                     | |
| | CV       IN   (o)         OUT   (o)                     | |
| +----------------------------------------------------------+ |
|                                                              |
| GLOBAL PATCH BAY                                            |
| +----------------------------------------------------------+ |
| | AUDIO IN/OUT | MIDI IN/OUT | CV IN/OUT | CLOCK IN/OUT     | |
| +----------------------------------------------------------+ |
|                                                              |
| [AUTO PATCH] [CLEAR PATCH] [SAVE PATCH] [LOAD PATCH]        |
+--------------------------------------------------------------+
```

Sockets would be displayed according to each channel's capabilities. An instrument that only generates audio would not need unused audio inputs.

6. Cross-channel patching

Here's an example where Channel 5 provides modulation, Channel 7 acts as a shared reverb bus, and Channel 8 receives the final mix.
```mermaid
flowchart TB
    M1["MIDI IN 1"] --> C1["CH 1: DX7 + Chorus"]
    M2["MIDI IN 2"] --> C2["CH 2: OPL3 + Echo"]
    A3["Audio IN"] --> C3["CH 3: EQ + Compressor"]

    C5["CH 5: LFO / CV Generator"] -. "CV" .-> C1
    C5 -. "CV" .-> C2

    C1 --> MX["CH 8: Mixer"]
    C2 --> MX
    C3 --> MX

    C1 --> SEND["Reverb Send"]
    C2 --> SEND
    SEND --> C7["CH 7: Convolution Reverb"]
    C7 --> MX

    MX --> OUT["Master Audio OUT"]

    style C1 fill:#176b49,color:#fff
    style C2 fill:#176b49,color:#fff
    style C5 fill:#a16a18,color:#fff
    style C7 fill:#1762a0,color:#fff
    style MX fill:#555,color:#fff
```

The shared reverb would normally use a fully wet output, with each sending channel controlling how much audio enters it.

7. Three rack module types
```mermaid
flowchart TB
    R["THE RACK: Module Browser"]
    R --> I["INSTRUMENTS"]
    R --> S["SYNTH FX"]
    R --> A["AUDIO FX"]

    I --> I1["DX7"]
    I --> I2["OPL3"]
    I --> I3["Drum Synth"]
    I --> I4["Sampler"]

    S --> S1["LFO"]
    S --> S2["ADSR"]
    S --> S3["Arpeggiator"]
    S --> S4["CV Mixer"]

    A --> A1["Convolution Reverb"]
    A --> A2["Echo / Delay"]
    A --> A3["Chorus"]
    A --> A4["Compressor"]

    style I fill:#176b49,color:#fff
    style S fill:#a16a18,color:#fff
    style A fill:#1762a0,color:#fff
```
Recommended UI arrangement

I'd use four main views:

View	Purpose
Rack Front	Full-size instrument and effects panels
Rack Rear	Physical-style sockets and patch cables
8-Channel Mixer	Channel levels, sends, pan, mute and solo
Routing Matrix	Overview of all audio, MIDI and CV connections

The 8-channel mixer would remain accessible, while the selected channel's rack could expand to show its individual modules.

This gives THE RACK both the tactile feel of real studio hardware and the routing flexibility of a modular synthesizer.
