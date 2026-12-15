🎛️ VIBE FM: THE RACK
An 8-Channel Modular Instrument, Effects & Routing Studio
1. Overview

THE RACK is a proposed modular music production application within the VIBE FM ecosystem.

Inspired by hardware studio racks, modular synthesizers and applications such as Reason and VCV Rack, THE RACK provides a virtual environment where users can combine instruments, audio effects and synthesizer modulation tools.

The application features 8 independently configurable channels, a front and rear rack interface, virtual patch cables, mixers and flexible signal routing.

Core concept:

Build your own virtual studio by connecting instruments, effects and modulation processors using an intuitive, hardware-inspired rack interface.

2. Three Module Categories

THE RACK supports three primary module categories.

🎹 1. Instruments

Sound-generating modules that receive MIDI and produce audio.

Examples:

Yamaha DX7, DX21 and TX81Z
Yamaha OPL2, OPL3 and OPL4
Yamaha YM2151 and YM2612
Casio CZ synthesizers
Hammond B3-style organ
Wavetable synthesizers
Physical modelling instruments
Drum synthesizers
Samplers

Instruments would use reusable C/WASM synthesis engines wherever possible.

🎚️ 2. Audio FX

Modules that process incoming audio signals.

Examples:

Convolution and algorithmic reverb
Digital and tape echo
Stereo and ping-pong delay
Chorus, flanger and phaser
Compression and limiting
Parametric and graphic EQ
Distortion and saturation
Cabinet simulation
Vocoder
Pitch shifting
Stereo imaging

Effects can be connected in series, parallel or through auxiliary buses.

🎛️ 3. Synth FX

Modules that generate or transform modulation and musical control signals.

Examples:

LFO
ADSR envelopes
Multistage envelopes (MSEG)
Arpeggiators
Step sequencers
Clock generators and dividers
Sample & Hold
Random generators
CV mixers
Modulation matrices
MIDI processors
Gate sequencers

These modules can control instrument parameters, audio effect parameters and other modulation modules.

3. Eight-Channel Architecture

THE RACK contains 8 configurable processing channels.

Each channel can independently receive, generate, process and route different signal types.

Supported signals
Signal	Input	Output
Audio	✅	✅
MIDI	✅	✅
CV (Control Voltage)	✅	✅
Gate / Trigger	✅	✅
Clock / Sync	✅	✅
Example channel configurations
Channel	Configuration
1	MIDI → DX7 → Chorus → Reverb → Audio
2	MIDI → OPL3 → Compressor → Echo → Audio
3	Audio → EQ → Compressor → Audio
4	MIDI → Drum Synth → Distortion → Audio
5	CV → LFO → Modulation Outputs
6	MIDI → Arpeggiator → Instrument → Audio
7	Audio → Convolution Reverb → Audio
8	MIDI → MIDI Processor → MIDI Out

Channels can also exchange audio, MIDI and modulation signals.

For example, Channel 5 could provide an LFO signal that controls the DX7 on Channel 1 and the echo on Channel 2.

4. Flexible Signal Routing

A typical instrument channel follows this conceptual workflow:

MIDI In → Instrument → Synth FX → Audio FX → Audio Out

In practice, the routing engine supports multiple simultaneous signal paths.

MIDI effects can process notes before an instrument.
Instruments convert MIDI into audio.
Synth FX modules can modulate instrument and effect parameters.
Audio FX modules process generated or incoming audio.
Outputs can feed other channels, mixers or external destinations.

This flexibility allows THE RACK to operate as a synthesizer studio, effects processor, MIDI workstation or modular sound-design environment.

5. Front and Rear Rack Interfaces
Front Panel

The front panel provides the main performance and editing interface.

Features include:

Eight channel strips
Drag-and-drop module management
Instrument and effects controls
Knobs, sliders and switches
Volume faders and pan controls
Mute and solo
Audio level meters
MIDI and CV activity indicators
Module preset management
Master output mixer
Searchable module browser

Users can add, remove, reorder and configure modules.

Rear Panel

The rear panel provides hardware-style patching.

Features include:

Audio input/output sockets
MIDI input/output connections
CV connections
Gate and trigger connections
Clock synchronisation
Virtual patch cables
Channel-to-channel connections
Patch bays
Automatic and manual routing

Suggested cable colours:

Colour	Signal
🔴 Red	Audio
🟢 Green	MIDI
🔵 Blue	CV / Modulation
🟡 Yellow	Gate / Trigger
🟣 Purple	Clock / Sync

A FLIP RACK control switches between the front and rear views.

6. Mixers and Patch Bays

THE RACK includes dedicated routing and mixing utilities.

Audio Mixers
4-channel mixer
8-channel mixer
16-channel mixer
Stereo mixer
Master mixer
Modulation Mixers
CV mixer
CV attenuator
Modulation matrix
Signal inverter
Patch Bays
Audio patch bay
MIDI patch bay
CV patch bay
Universal routing matrix

Mixers and patch bays allow multiple channels to share effects, modulation sources and output buses.

7. Presets and Rack Configurations

Users can save and restore complete rack setups.

A rack preset would contain:

All eight channel configurations
Loaded modules
Instrument patches
Effect parameters
Modulation assignments
Patch cable connections
Mixer settings
MIDI routing
Input/output assignments

THE RACK could also support Combinators, allowing several instruments and effects to be grouped into one reusable module with macro controls.

8. Technical Architecture

THE RACK would build on VIBE FM's existing C/WASM direction.

Component	Proposed technology
DSP engines	C
Audio processing	WebAssembly
Browser audio	Web Audio API / AudioWorklet
Interface	HTML, CSS and TypeScript
Routing	Directed signal graph
MIDI	Web MIDI API and internal MIDI routing
Modulation	Audio-rate and control-rate processing
Presets	JSON-based serialization
Impulse responses	WAV
FFT convolution	Partitioned FFT

The system would use a common module interface so new instruments and effects can be introduced without redesigning the rack engine.

The audio graph would also need explicit feedback handling, predictable processing order and latency management.

9. Proposed Initial Module Collection
Instruments	Synth FX	Audio FX
DX7	LFO	Stereo Echo
OPL3	ADSR	Convolution Reverb
	Arpeggiator	Chorus
	Step Sequencer	Compressor
	CV Mixer	Parametric EQ
		4-Channel Mixer

Initial collection: 12 modules.

This would provide enough functionality to demonstrate the complete routing system.

10. Development Roadmap
Phase	Development
1	Eight-channel rack interface
2	Front/rear rack switching
3	Module loading and management
4	Audio, MIDI and CV routing engine
5	Virtual patch cables
6	DX7 and OPL3 instrument integration
7	LFO, ADSR and sequencing modules
8	Echo, reverb and audio effects
9	Mixers and patch bays
10	Preset saving and loading
11	Combinators and advanced routing
12	Additional instruments and effects
11. Long-Term Vision

THE RACK could evolve into a complete modular music production environment.

Potential future capabilities include:

Multiple rack instances
Unlimited module combinations, subject to available resources
Custom user-created modules
Third-party WASM modules
MIDI 2.0 support
Advanced modulation routing
Automation recording
Rack templates
Instrument layering
Multi-output instruments
Shared effects buses
Standalone and DAW integration
Summary
Feature	THE RACK
Application	VIBE FM: THE RACK
Purpose	Modular instrument and effects studio
Channels	8 configurable channels
Module categories	Instruments, Synth FX, Audio FX
Audio routing	✅
MIDI routing	✅
CV modulation	✅
Gate and clock routing	✅
Front/rear rack views	✅ Planned
Virtual patch cables	✅ Planned
Mixers and patch bays	✅ Planned
Instrument hosting	✅ Planned
Preset management	✅ Planned
DSP technology	C / WebAssembly
Interface	Web-based modular rack
The central idea

VIBE FM: THE RACK is an eight-channel modular studio where instruments, synthesizer modulation tools and audio effects can be freely combined, connected and controlled.

It brings together vintage synthesizer emulation, modern DSP effects, flexible signal routing and hardware-style patching in one extensible VIBE FM application.

This is the proposed product specification based on our discussion, rather than a description of features already implemented.
