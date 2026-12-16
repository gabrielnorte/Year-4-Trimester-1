# Audio Tape Recorder
*A device that stores and plays back sounds in a magnetic tape*
- **Stores signals as magnetic patterns that can be reproduced**

```ad-info
title: AKA
Tape deck, reel-to-reel, tape player, tape machine, ...
```

![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=5&rect=57,27,663,229|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.5]]
	Bias: Really high frequency signal used to modulate input for recording

Les Paul used it as an **Audio SFX machine**
- Slap back delay
- Flanger
- Tape delay
- Sampler

![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=8&rect=54,68,661,438|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.8]]

## Magnetic recording
Best system adapted to analog sound recording:
1. Sound converted to electrical analog $I$
2. Converted to a proportional flux $B$
3. Leaves magnetic pattern in the tape
### Hysteresis loop
Hysteresis refers to a phenomenon in the magnetic domain:
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=12&rect=42,102,713,381|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.12]]

```ad-info
The magnetic tape is made of plastic ribbon with iron oxide particles
- Tape wound aroud a reel to another
### Velocities
*Higher velocities $\to$ higher bandwidth*
For professional use:
- 30, 15 or 7.5 inches per secons
Normal home use
- 7.5, 3.75 or 1.875 ips
### Formats
- 2-inch (16-24 tracks) - MOST COMMON
- 1-inch (8-16 tracks)
- Half inch
- Quarter inch (due to being so small, when close to other tapes, magnetic fields can affect the output)
```

## Tape Transportation mechanism
It's main function is guiding the tape, keeping proper tension and ensuring enough space between tape and heads
- **Rollers**: Drive and guide the tape
- **Pitch shifting**: Also changes speed, according to tape velocity compared to the one it was recorded with

Speed variations cause *frequency modulations (FM)*
- Flutter: Low speed variations
- Wow: High speed variations

```ad-caution
Pitch shifting amount depends on the tape velocity the sound was recorded with
```

## Tape heads
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=18&rect=26,23,696,460|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.18]]
For performance, we consider the following adjustments
- **Azimuth**: Angle of the head gap relative to the tape, should be perpendicular
- **Height**: Vertical alignment of head gaps with the recorded gaps
- **Wrap** Position of the head gap within the contact area between the tape and the head
- **Zenith**: is a related adjustment that matches the vertical orientation of the tape, such that the Wrap is consistent for all tracks.

![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=19&rect=77,3,701,157|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.19]]

### Erase head
Applies a bias to erase any previously recorded signal and to thoroughly randomize the magnetization of the tape.
*The gap in the erase head is wider than those in the record head; ○ the tape stays in the field of the head longer to erase any previously recorded signal.*

### Record head
The signal passes through a filter circuit (bias trap), before being combined with the AC bias signal.
**AC Biasing** - High fidelity tape recording requires a high frequency sine wave biasing signal to be applied along with the signal for improving the linearity of the audio signal reproduced.

See [[AC biasing for record head]]

#### Gap length
The gap length is most important factor when recording. Record head output decreases due to the gap length.
- The gap of the record head is normally bigger than that of the replay head.

![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=26&rect=19,42,715,333|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.26]]

```ad-info
Recorders also provide record equalization circuit that allows the input signal to be equalized for optimal frequency response.
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=27&rect=82,26,656,264|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.27]]
```

### Playback head
Converts the magnetic pattern back to the original electrical signal.
The output level of the replay head coil is proportional to the rate of change of flux, and thus the output level increases by 6dB per octave as frequency rises.
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=30&rect=33,6,684,453|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.30]]

## Losses
- **Spacing Loss** is a decrease in output signal due to distance from tape to head. 
- **Gap Length** Loss is a decrease in output signal due to the length of the gap. 
- **"Thickness” Loss** is a decrease in output signal due to the thickness of the magnetic medium.
- Head/cable resonance

# Vinyl players
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=36&rect=48,261,696,457|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.36]]

## Transducers

## Phono preamplifiers
**Electrical loading**
- Cartridge manufacturers specify the recommended resistive and capacitive loads

### RIAA Equalization
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=41&rect=12,85,711,416|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.41]]
Close to the stylus, it's actually possible to hear some really high frequencies


# Audio Effects
## Delay
Obtained with tapeheads positioned differently

## Reverb
Spring systems that return the same signal with slight delays



## Solutions
### EX1 
a) $L_{1m, 4W} = 96dB$
b) $SWL = 107 dB$
c) $L_{tot} = -31.87 dBV$
d)$G = 12dB$
e) $f = 57 Hz$
### EX2
a) $G_{V} = 58.09 dB$
b) $L_{W} = -4W$
c) $dBfs = -25.6 dBFS$
d) $Lout = -5.32dBu$
e) $Loss = -1.34$
f) $dBm = 0.9dBU$


