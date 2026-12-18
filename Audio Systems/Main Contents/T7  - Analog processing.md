# Equalizers
They're devices that compensates by filtering for undesireable magnitude or phase characteristics (mic response, loudspeakers, ...)

Controls are arranged in terms of
- Center frequencies, bandwidths, and gains.
They can be
- *Passive / Active / Digital*
- *Continuous (pot) vs stepped (Switch) controls*
	- [[Continuous and discrete EQ controls]]

Essentially, EQ's alter tone, **volume and harmonic make up**

```ad-info
Use cases: General mixing, compensating response, or an sound-feel resource (low pass for lo-fi and stuff)
```

As for formats, we can find a mixing channel equalizer, or a physical rack

## EQ filters / bands
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=7&rect=46,204,704,452|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.7]]

### Cutoff notation
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=8&rect=100,4,646,232|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.8]]
	Cutoff occurs once the signal reduces by 3dB
	Additionally, we also consider $Q$ factor or selectivity as the slope near the cutoff
	
**THIS NOTATION IS UNIQUE FOR CUTOFFS, SHELVING FILTERS AND OTHERS CHANGE**
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=9&rect=101,4,655,235|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.9]]
	$f_{center} = \sqrt{ f_{1}·f_{2} }$, where $f_{1}$ and $f_{2}$ are the cutoff frequencies (at the sides, where -3dB occurs)
	Notice that phase changes, **PHASE IS ALWAYS ALTERED WITH FILTERS**


# EQ Controls
- **Gain (dB)**
	Controls the amount of boost / cut
- **Cutoff frequency (Hz)**
	In supressors, energy drops (-3dB)
	In a bell filter, defined as the center frequency
	In Shelvings, the frequency with higher slope (kinda vague)
- **Q factor**
	Ratio between center frequency in bandwidth
$$BW = f_{1}-f_{2}\quad Q = \frac{f_{c}}{BW}$$
Depending on the type of filters, we will use one or others

```ad-info
Changing the Q factor on an analog EQ is specially hard, and not really possible for some
```
# Supressors
The main parameter is the **cutoff frequency**

# Symmetrics
The main parameters are the **center frequency, gain and Q factor**:
- 2 states: BOOST / CUT
- Subtle phase distortion

## Bell
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=12&rect=38,8,689,257|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.12]]

```ad-important
The phase doesn't change this much here because we're not supressing. Supressors need large 180º changes to provide supression, thus creating large phase distortions.
It's not like the filtered signal phase cancels with the original signal, but internally, circuits need this phase to provide that effect
```

See [[Additional Bell EQ curves]]
## Shelving
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=15&rect=10,8,716,266|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.15]]

See [[Additional Shelving EQ curves]]


```ad-abstract
All-pass filters are used to apply phase changes
```

# Discrete o Continuous Parameters
*Stepped rotatory switches*
- Usually in passive filters
- Can appear in active filters
- **Different circuit for each step**

*Continuous potentiometer*
- Possible in active filters
- Uses variable resistors

---
# EQ Types
- Tone control EQ
	- Cutoff filters
	- Program EQ
- Graphic Equalizer (GEQ)
- Parametric Equalizer (PEQ)
	- Semi-parametric EQ
- Programmable EQ
	- Dynamic EQ

Often, parametric EQ's allows us to control Q and other additional parameters that are not simply the gain at a specific band

## Tone Control
### Cutoff filters
Simplest and oldest, *used to be completely passive*
- **ONLY CUTOFF**
-  Only attenuates the high or low frequency bands

The tone control circuit used to be a transistor based buffer amplifiers around a passive filter selection in the middle - **Allows the operation of the equalizer to be independent of source and load impedances.**

### Program EQ
Very musical EQs with smoothed / broadbands
- Changing sound balance (bright, dark, ...)
- +20dB boosting and -16 dB attenuation

Bell and shelving filters are implemented, though the BOOST / CUT state makes it more versatile than the [[#Cutoff filters]]

## Graphic Equalizer
Shape the overall spectrum of program material. A GEQ is constructed using a series of filters with fixed frequency and width. 
- Only **gain** is variable
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=24&rect=57,13,696,313|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.24]]
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=25&rect=84,32,518,154|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.25]]

## Parametric Equalizer
These allow adjustment of filters in terms of the **three main parameters** (basically full control)
- Boosting or cutting in dB
- Center frequency
- Bandwidth or Q (one derives the other given $f_{c}$)
### Semiparametric Equalizer
They're parametric EQ's that are missing on the adjustable parameters
- Usually left with a fixed $Q$


```ad-important
**Always active since the spectrum changes are continuous**
- PEQ's implement enough filter bands to cover bass, mids and treble
```
## Digital EQ
We are able to model parametric EQ's with different digital filtering techniques (FIR, IIR, WDF)
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=29&rect=47,18,703,379|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.29]]

---
# Dynamics
Dynamics are a dimension in audio processing used to avoid clipping and control loudness. They're based on a secondary side chain that controls loudness based on parameters

Different kinds of processors include
- **Compressor** - Limiter
- **Noise gate** - Expander (Referring to graph on [[#1. Expansion and compression]])
```ad-caution
Expander: Just reduces the volume of stuff under a threshold
Noise gate: Completely removes the contents under the threshold

In VSTs, this is controlled by the ratio
```

The most famous compressor is the **DRC (Dynamic Range Compressor)
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=32&rect=393,200,710,439|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.32|300]]**
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=32&rect=364,47,707,196|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.32|400]]
*Dynamic processors* are based in a side-chain signal that defines the gain reduction to apply in the input depending on the parameters

## Dynamic range compressor
Dynamic Range Compressor (DRC) is an audio signal processing operation that reduces the volume of loud sounds or amplifies quiet sounds, thus reducing or compressing the dynamic range.
Thus, a compressor reduces the dynamic ranges to avoid sudden amplitude jumps
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=33&rect=29,15,681,193|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.33]]

```ad-info
**Dynamic range** is the margin between the minimum value level (noise) and the maximum value without reaching distortion
```
## Waveshaping
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=34&rect=22,22,694,452|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.34]]
- **RC** circuits were used as peak detectors

# DRC - Compressors
## Descriptors
**The nature of the active elements involved in the control gain signal generator**
- Vacuum tube, transistor, integrated circuit, optical or voltage controlled-amplifier (VCA)
**The physical location in the overall processing chain**
- Channel processing
- BUs processing (at the master output) - *MASTERING*
**The processing domain**
- Single band: Full range of broadband processing
- Multi-band: DRC units in cascade covering specific bands
**The number of channel**
- Single channel
- Stereo (bus processing)
**Approach**: Series or parallel

## Parameters
**Level**
- **Treshold** (dB): The level at which compression starts to act (any higher level will be reduced)
- **Ratio** (dBin, dBout): Controls the input/output ratio for levels exceeding the threshold level
	- Knee softness depends on ratio
- **Makeup gain** (dB): Controls the output level of the compressor
- **Knee Width** (dB): Controls the curve at the threshold
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=32&rect=393,200,710,439|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.32|400]]
	Quiet sounds get amplified and low ones get limited after the knree (or a bit before if smoothed)

**Ballistics**
- ATTACK: indicates the time it takes for the compressor to kick in once the signal level exceeds the threshold level. The higher the instantaneous response, the higher the compression. Range. 20𝜇s - 100ms 
- RELEASE: indicates the time it takes to return to the original level, once the signal level is below the threshold. Range: 5ms - 5s

![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=40&rect=31,30,692,451|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.40]]
```ad-info
Input, output, ballistics and Ratio are the most important ones
```

## $dB_{in}$ vs $dB_{out}$ curve
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=41&rect=49,289,696,457|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.41]]
	Notice that the output's dynamic range is more controlled and consistent for all the different peaks

![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=42&rect=34,7,710,296|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.42]]
### 1. Expansion and compression
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=43&rect=47,13,706,303|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.43]]
	**For compressor purposes, we always do downward compression, as it's the one actually limiting loud signals to a low sound**
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=44&rect=61,9,636,288|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.44]]
	**For noise gate purposes, we use downward expansion to reduce low volume sounds**
![[T7  - Analog processing-1797462699056.webp]]
	**Compressor:** Downward and upward compression
	**Noise gate**: Just downward expansion
###  2. Ballistics - Level Detector
**Fast acting**: Reduces peaks
**Slow acting**: Keep the transient and punch
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=45&rect=18,7,714,326|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.45]]

## Compression types
**Series:** DOWNWARD COMPRESSION
**Parallel**: UPWARD COMPRESSION

![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=49&rect=3,47,721,442|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.49]]

## Digital
In general, digital compressors are nyquist limited due to the nonlinearity of the process

---
# Mixing Desks
- Analog mixer
- Digital mixer (still uses analog pre amp and a AD converter)
- Powered analog (mixer with an integrated power amp)
They can also be mixed with DAW Controllers

*Mixing desks essentially take input signal levels to line signal levels*, sending the signals through different outputs through routing

They just blend inputs (gain controlled by faders) into a single output
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=59&rect=66,46,697,447|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.59]]
![[AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles.pdf#page=60&rect=21,15,715,409|AES T7 - Analog Processing_ Equalizers, Dynamics and Mixing Consoles, p.60]]

## Signal processing
It might be **internal** (EQ, Dynamic modules) or **External** (external equipment, INSERT connection), but signal processing is always divided in:
1. **Channel processing** (mono): EQ, dynamics, external INSERTed
2. **Bus processing** (mono-stereo): Refers to any processing in an output bus (not channels, the output part) (AUX SEND, MATRIX, ...)
3. **Master processing**: Refers to any *mastering*

```ad-info
**PFL (Pre Fade Listen)**: Allows the signal to be monitored without routing to the main mixer outputs (Solos the track)
**AFL (After Fade Listen)**: Soloes the track with all the channel effects
**Pan Control**: Stereo control
```

## Specifications
- Input noise
- Impedance ($Z_{in}-MIC$, $Z_{in}- LINE$, $Z_{out}<200\Omega$)
- Distortion
- Crosstalk

## Patchbay
Used to connect and route more efficienty
- Usually involves less cables compared to a single panel
- **DANTE**

ALL DEVICES HANDLED THROUGH A GRID-LIKE I/O STRUCTURE
- No need for specific connections, just input ouput for different channels