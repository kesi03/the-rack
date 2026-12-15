🎛️ VIBE FM: THE RACK
Dedicated Effects, Shared Effects, Sends & Returns

Absolutely. I think THE RACK should support both dedicated channel effects and shared effects through sends and returns, just like a professional mixing console.

This would make the eight channels much more flexible without unnecessarily duplicating expensive DSP processors such as convolution reverbs.

1. Two ways to use effects
A. Dedicated effects (inserts)

An effect belongs to one channel and processes that channel's audio.

For example:

Channel 1: DX7

MIDI Input
DX7 Instrument
Chorus
Compressor
Stereo Echo
Audio Output

The effects are inserted directly into the channel's audio path.

Typical uses:

EQ
Compression
Distortion
Chorus
Instrument-specific effects
B. Shared effects (sends and returns)

Multiple channels send audio to the same effects processor.

For example:

Channel 1: DX7 sends 30% to Reverb A.
Channel 2: OPL3 sends 20% to Reverb A.
Channel 3: Drum Synth sends 10% to Reverb A.
Channel 4: Sampler sends 40% to Reverb A.

All four channels share one convolution reverb.

The processed signal returns to the master mixer.

This reduces CPU usage and creates a consistent acoustic space.

2. Proposed routing architecture
```mermaid
flowchart LR
    DX["CH1: DX7"] --> C1["Chorus"]
    OP["CH2: OPL3"] --> C2["Compressor"]
    DR["CH3: Drums"] --> C3["EQ"]

    C1 --> MIX["Master Mixer"]
    C2 --> MIX
    C3 --> MIX

    C1 --> S1["Send A"]
    C2 --> S2["Send A"]
    C3 --> S3["Send A"]

    S1 --> BUS["Shared FX Bus A"]
    S2 --> BUS
    S3 --> BUS

    BUS --> REV["Convolution Reverb"]
    REV --> RET["Stereo Return A"]
    RET --> MIX

    MIX --> OUT["Audio Output"]

    style BUS fill:#7253a2,color:#fff
    style REV fill:#245c91,color:#fff
    style MIX fill:#176b49,color:#fff
```

The shared reverb processes the combined send signals once.

3. Eight channels plus shared FX buses

I would keep your eight configurable channels and introduce separate auxiliary buses.

That way, shared effects don't consume instrument channels.

Suggested configuration
Component	Quantity	Purpose
Main channels	8	Instruments, MIDI, CV and audio
Auxiliary sends	4	Route audio to shared effects
Auxiliary returns	4 stereo	Return processed audio
Master bus	1 stereo	Final output
Insert slots	Configurable	Dedicated channel effects

For the first version, four stereo auxiliary buses should be plenty.

Example auxiliary buses
Bus	Effect	Typical use
AUX A	Convolution Reverb	Shared room ambience
AUX B	Stereo Echo	Tempo-synchronised delays
AUX C	Chorus	Stereo widening
AUX D	Compressor	Parallel compression

Each auxiliary bus could contain multiple effects, not just one.

4. Mixer interface

Every channel would have its own insert effects and auxiliary send controls.

Channel	Instrument	Inserts	Send A	Send B	Send C	Send D
1	DX7	Chorus	30%	15%	0%	0%
2	OPL3	EQ	20%	25%	10%	0%
3	Drum Synth	Compressor	10%	0%	0%	35%
4	Sampler	Filter	40%	20%	0%	0%
5	Audio Input	EQ	25%	10%	0%	0%
6	Wavetable	Distortion	35%	30%	15%	0%
7	MIDI Utility	None	N/A	N/A	N/A	N/A
8	CV Modulation	None	N/A	N/A	N/A	N/A

The sends would be level controls rather than percentages of a fixed audio allocation, although the interface could display them as percentages for simplicity.

5. Pre-fader and post-fader sends

I'd include both modes.

Mode	Behaviour	Example
Pre-fader	Send level independent of channel fader	Monitor mixes, special effects
Post-fader	Send follows channel volume	Reverb and delay
Pre-insert	Signal tapped before insert effects	Advanced routing
Post-insert	Signal tapped after insert effects	Standard effects sends

Default: Post-insert, post-fader.

This means lowering the DX7 channel volume also lowers the amount sent to the shared reverb.

6. Rear-panel patching

The rear of each channel could expose:

Main audio input/output
MIDI input/output
CV input/output
AUX Send A/B/C/D
Auxiliary return connections
Sidechain connections

There would also be dedicated rear panels for the four auxiliary buses.

Users could choose between:

Automatic routing: Select AUX A from the front panel.

Manual routing: Flip the rack and connect patch cables between channel sends, effects and returns.

Both interfaces should control the same underlying routing graph.

7. Shared effects can have their own racks

This is the feature I particularly like.

Each auxiliary bus could open a full effects rack.

For example:

AUX A: Studio Reverb
High-pass filter
Convolution reverb
Stereo EQ
AUX B: Vintage Echo
Tape echo
Saturation
Low-pass filter
AUX C: Modulation
Chorus
Phaser
Stereo widener
AUX D: Parallel Drums
Compressor
Distortion
Limiter

Each effects rack has its own parameters, presets, bypass and output level.

8. Technical implementation

The audio engine would need these processing stages:

Process MIDI and modulation.
Generate instrument audio.
Process channel inserts.
Calculate pre-fader sends.
Apply channel faders.
Calculate post-fader sends.
Sum auxiliary bus inputs.
Process shared effects.
Apply auxiliary return levels.
Sum channels and returns into the master output.

The graph scheduler must respect dependencies rather than relying on channel numbers.

For real-time safety, the engine should also detect feedback loops, handle latency differences and prevent uncontrolled auxiliary feedback.

My recommendation

I'd establish the following as a core feature of THE RACK:

8 Channels + 4 Shared FX Buses + Master Mixer

Each channel supports:

Instruments
Synth FX
Dedicated Audio FX inserts
Four auxiliary sends
Pre/post-fader selection
MIDI and CV routing
Channel-to-channel routing

Each auxiliary bus supports:

Its own effects rack
Multiple effects
Stereo processing
Return level
Bypass and mute
Rear-panel patching

And importantly, users should be able to use the same effect type both ways.

For example, Channel 1 could have its own dedicated tape echo while Channels 1–8 share a single convolution reverb through AUX A.

This gives THE RACK the flexibility of a proper recording studio mixer while retaining the creative possibilities of a modular synthesizer.
