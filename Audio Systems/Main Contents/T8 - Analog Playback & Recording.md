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
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=9&rect=48,262,675,459|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.9]]
- **Capstan**: Recorder motor, pulls the tape over the 3 heads
- **Pinch** roller: Presses tape against rotating capstan and ensures speed
- **Tape guide**: Fixed metal guides for correct tape positioning
- **Heads**: Erase, record and play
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
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=16&rect=67,2,669,180|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.16]]
## Tape heads
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=18&rect=26,23,696,460|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.18]]
For performance, we consider the following adjustments
- **Azimuth**: Angle of the head gap relative to the tape, should be perpendicular
- **Height**: Vertical alignment of head gaps with the recorded gaps
- **Wrap** Position of the head gap within the contact area between the tape and the head
- **Zenith**: is a related adjustment that matches the vertical orientation of the tape, such that the Wrap is consistent for all tracks.

![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=19&rect=77,3,701,157|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.19]]

### Erase head
Applies a AC biasing (high amplitude, frequency AC magnetic field) to erase any previously recorded signal and to thoroughly randomize the magnetization of the tape.

*The gap in the erase head is wider than those in the record head; ○ the tape stays in the field of the head longer to erase any previously recorded signal.*
- Removes all content, even high frequency signals
- Larger tape ensures more removal power due to high magnetic force

### Record head
The signal passes through a filter circuit (bias trap), before being combined with the AC bias signal.
**AC Biasing** - High fidelity tape recording requires a high frequency sine wave biasing signal to be applied along with the signal for improving the linearity of the audio signal reproduced.

The electricity induced with the signal + bias is then recorded onto the tape through magnetism 

See [[AC biasing for record head]]

```ad-important
The important thing is that with no bias, the signal around the zero field (quiet signals) is not strong enough to reorient magnetic particles, thus no signal gets recorded. This additional bias is needed to ensure that the particle's resistance is overcomed
```

We also note that the wavelength of the signal depends on the frequency and tape speed
$$\lambda = \frac{C}{f} = \frac{\text{tape speed}}{frequency}$$
Which explains why the playback will only be the same if played at the same speed at which the recording was made.
#### Gap length
The gap length is most important factor when recording. **Record head output decreases due to the gap length.**
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=26&rect=19,42,715,333|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.26]]
- **BIGGER GAP**: High-frequency losses (gap is too high to take into account rapid changes (high frequency))
- The gap of the record head is normally bigger than that of the replay head since it creates a stronger magnetic field able to rearrange magnetic particles. For playback though, this is not required, and since we want to reproduce high frequencies, a small gap is preferred

#### Record head gap tradeoff
**Small gap**: Able to record high frequencies, but might lack power to rearrange magnetic field, even with bias
**Big gap**: Can't record high frequencies with as much precision, but magnetic power is enough to record without problem

```ad-info
Recorders also provide record equalization circuit that allows the input signal to be equalized for optimal frequency response.
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=27&rect=82,26,656,264|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.27]]
```

### Playback head
Converts the magnetic pattern back to the original electrical signal through Faraday's law
1. Magnetic field of the material penetrates coil of wire wrapped around
2. Changes in magnetic field, induced by **recorded tape** induce a voltage

The output level of the replay head coil is proportional to the rate of change of flux, and thus the output level increases by 6dB per octave as frequency rises (since changes happen faster)
#### Equalization (+6dB compensation)
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=30&rect=33,6,684,453|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.30]]

```ad-summary
Tape head gap width from big to small: Eraser, Recorded, Playback
```
## Losses
- **Spacing Loss** is a decrease in output signal due to distance from tape to head. 
- **Gap Length Loss** is a decrease in output signal due to the length of the gap. 
- **"Thickness” Loss** is a decrease in output signal due to the thickness of the magnetic medium.
- **Head/cable resonance**

# Vinyl players
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=36&rect=48,261,696,457|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.36]]

## Transducers

## Phono preamplifiers
**Electrical loading**
- Cartridge manufacturers specify the recommended resistive and capacitive loads

### RIAA Equalization
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=41&rect=12,85,711,416|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.41]]
Close to the stylus, it's actually possible to hear some really high frequencies

---
# Audio Effects
They're devices that interfere with the input audio signal, to influence the output sound signal
## Delay
*It creates time permutations by repetition*, we often define it by:
- **Delay Time / Rate**: Interval between repetitions
- **Feedback**: Amount of repetitions
### Tape Delay
Tape delay is simply achieved by changing the distance between record head and playback head.
Assuming a simple tape delay where something is recorded but played a few seconds later:
1. Have both record and playback head on
2. Record sound with record head (tape now written)
3. Wait until part of the tape that was just recorded reaches playback head
4. Playback head reproduced recorded audio with some delay
## Reverb
Spring systems that return the same signal with slight delays
### Spring Reverb
Using literal sprigs, the reverb time was defined by
- Spring length
- Spring tension
- Number of strings
- Number of interconnected string

The sound gets transmitted through the springs and gather at one end
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=53&rect=47,13,689,457|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.53]]

## Routing
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=56&rect=37,77,684,434|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.56]]

# Unit Scaling
![[AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering.pdf#page=60&rect=3,27,721,447|AES T8 - Analog Playback Recording_ Audio Tape Recorder, Vinyl Player, Mastering and Audio Metering, p.60]]

## Meter types
### VUmeter
**Volume Unit (VU)** meters measured power in line signal (+4dBu = 0 VU)
- Responds to the RMS value of a voltage and approximates the response of the human ear in terms of loudness.

*The VU meter tells us how strong the electrical audio signal is as it travels between devices.*
The instrument (meter) goes from -20 to +3 VU, as well as a percent modulation scale ranging from 0 to 100%.
- **Sensitivity**: 1.228V (= $4 dBu = 0 VU$)
	- Note that 1.23 V is the standard scale for line level signals (as stated in the preamp)
	- Ensuring 0 VU is then important for line control
	- $4 dBu = 4 dBm$ if measured on a $600 \Omega$ line
- **Meter ballistics**: Mechanical and electrical characteristics built into the meter movement (Attack and decay time, steady state for 0.3 s)
	- Needle moves smoothly for a more "averaged look" instead of one that fluctuates rapidly

On a sinewave, the VU indicator of the peak is 3 dB above the reading

### Peak Program meter
Measures peak program signal (usually +6dB of +20dB above the VU meter readings).
- Fast attack time (unlike VU, that uses a slow attack time for a smooth result) - 30 times as fast
- Reference level of +6 or 8 dBu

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
e) $Loss = -1.34dBU$
f) $dBm = 0.9$


