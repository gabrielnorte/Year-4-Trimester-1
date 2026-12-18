# Sound generation & propagation
It propagates in a longitudinal wave (same direction as the movement of vibration)
![[Lwave-v8.gif]]

In some other instruments, like drums, we can find **transversal propagation** instead, where the movement is perpendicular to the membrane

The **speed of sound** can be denoted as $\text{sound speed} = \sqrt{ \frac{\text{stiffnes}}{mass density} }$
- In gas, *depends on gas density*
- Temperature might affect as well

## Distance to source influence 
Following the **inverse square law**
$$\boxed{I = \frac{QW}{4\pi r^2} \to\text{General ISL} \quad \quad \Delta L(dB) = 20\log_{10}\left( \frac{r_{1}}{r_{2}} \right) \to \text{Free field Spherical (Q=1) ISL}}$$
	$4\pi r²$: Omnidirectional radiation of sound
	$r_{1}$: Original distance, $r_{2}$ = New distance, $\Delta L$: Difference in levels for these distances
	Since it's 20log, $+6 dB$ every time distance is doubled
```ad-important
Unlike independent $dB SPL$ measures, $\Delta L$ can be added to any dB without issue as it indicates a change
$$\color{LIGHTGREEN}dB\text{(Any type)} + \Delta L$$
$$\color{LIGHTGREEN}dB(Type)+dB(Gain)$$
$$\color{RED}dB+dB$$
$$\color{RED}dB(type)+dB(same type)$$ (unless it's a $\Delta$ measure like the headroom)

Addition of the same dB types has to be done as highlighted in [[T0#Adding levels]]
```

```ad-info
Doubling the distance: Reduces $I$ by 4, sound pressure by 2,  $-6 dB$
Doubling acoustic intensity: Multiplies $I$ by 2, soud pressure by $1.41$ = + 3dB
Doubling pressure: +6dB
Doubling power: +3dB
Doubling Q: +3dB SIL, SPL
```

![[AES_T1_Sound_and_Acoustics_26-27.pdf#page=6&rect=35,91,678,426|AES_T1_Sound_and_Acoustics_26-27, p.6]]

See [[Spherical vs Cylindrical Radiation]]

# Sound Field Definitions
**Free field**: Usually for soundproof recordings, audio coming from a single source
**Diffuse field**: Sound arriving from all directions due to environment

*Critical distance* distance at which direct sound is equal in volume to the sound of the riin
![[AES_T1_Sound_and_Acoustics_26-27.pdf#page=8&rect=56,15,671,241|AES_T1_Sound_and_Acoustics_26-27, p.8]]
# dB types clarification
## SPL vs SIL
**S**ound **P**ressure **L**evel indicates how lound a sound is in terms of **air pressure**. When using dBs, it is based on the minimum hearing level of 20 micropascals (SPL unit)
- Based on pressure reference point (20 $\mu P$)
- Allows us to obtain the pressure given the $dB SPL$
$$dB SPL = 20\log_{10}\left( \frac{P}{P_{ref}} \right)$$
**S**ound **I**ntensity **L**evel it's a logarithmic measure of sound intensity *in decibels*, computed through
- Based on intensity reference point ($10^{-12} W$)
$$SIL (dB)= 10\log_{10}\left( \frac{I}{I_{0}} \right)$$
Where $I_{0}$ is $10^{-12} W$, as the threshold of human hearing

```ad-danger
We don't really use SIL as pressure is easier to measure than $I$
```

```ad-info
$dB$ always correspond to a ratio, be it pressure or sound intensity. What changes is the log scale, if it squared or not, and the units it corresponds to
```
## dBx types
dB's a relative measure that depends on the original unit that was transformed in db.
- $dBV$: From volts to decibels $\to dBV = 20\log_{10}(V)$
	- Voltage needs squaring, leading to $10\log_{10}(V)^2$
- $dBW$: From watts to decibels $\to dBW = 10\log_{10}(W)$
- $dBu$: Similar to $dBV$ but the reference is  $7.75 Vrms$ instead of $1V$ $\to dBu = 20\log_{10}\left( \frac{V_{rms}}{0.775} \right)$
- $dBFS$: Digital measure, with maximum value $0 dBFS$ before it clips
	- Exclusively used digitally, and depending on the model. 0dBFS can mean different things
		- In SMPTE, it's 24 dB

```ad-caution
$V_{rms} = 0.707·V = \frac{V}{\sqrt{2}}$
SO  0.707 IS USED FOR THE CONVERSION WHILE 7.75 IS USED AS PART OF THE SCALING FACTOR IN LOG.

**We don't use standard V though, assume all calcaulations use $Vrms$ (and thus also $Wrms$)**
```

```ad-important
On a fader, the dB gain or reduction can simply be added or reduced on any dBx unit, as they all share voltage units
```

![[T1 - Sound & Acoustics-1792488564404.webp]]
![[AES_T0_Basic_Concepts_26-27.pdf#page=7&rect=417,64,701,478|AES_T0_Basic_Concepts_26-27, p.7|350]]
## Sound field definitions
![[AES_T1_Sound_and_Acoustics_26-27.pdf#page=8&rect=29,14,684,453|AES_T1_Sound_and_Acoustics_26-27, p.8]]
The reason why pas the diffuse part is constant is because we assume that the room is closed, and even if we get far, we're still inside the room

## [Equal loudness test](https://www.phys.unsw.edu.au/jw/hearing.html)
How some frequencies, at the same volume, can be heard more or less than others. It follows the following curve
![[AES_T1_Sound_and_Acoustics_26-27.pdf#page=9&rect=24,47,441,282|AES_T1_Sound_and_Acoustics_26-27, p.9]]

# Weighted Levels
![[AES_T0_Basic_Concepts_26-27.pdf#page=6&rect=16,14,710,520|AES_T0_Basic_Concepts_26-27, p.6]]
- dBA correspond to sound measures that imitate the human hear
- dBB as the midpoint between A and C
- dBC has a flatter response and includes more low frequencies
- dBZ doesn't apply any filter

# Masking
![[AES_T1_Sound_and_Acoustics_26-27.pdf#page=11&rect=28,197,678,452|AES_T1_Sound_and_Acoustics_26-27, p.11]]
## Frequency Masking
Outside the masking range, when they're really close, we can hear frequencies as **beats**, with the beat frequency being $F_{1}-F_{2}$

On reaper, using a [[#Goniometer / Vectorscope]] helps visualizing different sinewaves, *also including panning data*
- Beats can be visualized as a grid

## Phase and correlation
**Correlated signals**: In-phase, Opposite-phase, any constant phase
- ASSUME SPEAKERS IN A CLUSTER 
**Uncorrelated**: Different signals with or without different phase
![[AES_T1_Sound_and_Acoustics_26-27.pdf#page=12&rect=7,9,708,197|AES_T1_Sound_and_Acoustics_26-27, p.12]]

On a multiple speaker setup, the delay $t_{2}-t_{1}$ between each sound arriving to the mic is:
$$\Delta t=t_{2}-t_{1} = \frac{{d_{2}-d_{1}}}{c}$$
	With $d_{i}$ as the distance from microphone to speaker $i$

## Frequency cancellation
We note that for a specific $\lambda$, the distance at which interferences happen is:
$$d = \frac{\lambda n}{2}\begin{cases}
\text{Constructive int. when } n= 0, 2, 4, \dots \\
\text{Destructive int. when } n= 1, 2, 3, \dots
\end{cases}$$

With a known distance between sources we can obtain $\lambda$ and its equivalent frequency through
$$\lambda = \frac{c}{f}$$
# Comb filter
Slightly delaying the same signal we can essentially filter the signal due to phase cancellations
![[AES_T1_Sound_and_Acoustics_26-27.pdf#page=14&rect=75,32,643,432|AES_T1_Sound_and_Acoustics_26-27, p.14]]
- The dips indicate where the resulting filter suppresses the signal.
- The comb filter is just the combination of both signals slightly shifted in time

```ad-important
THIS IS THE SAME AS A FLANGER, IT DELAYS THE SIGNAL IN A SWEEPING WAY TO OBTAIN THE EFFECT
**Flanger:** Changes delay
**Phaser**: Changes phase
```
## Hass, Franssen and cocktail party effect
Delay effects include:
**Comb filtering**: When the delay is between 10 ms and 50 ms
- Creates cuts in frequency and periodic beats, often used for autocorrelation purposes
**Hass effect**: Threshold of eco, signals delayed by >50ms create echo effect

Other effects:
**Franssen effect**: Wrong sound localization 
**Cocktail effect**: Spatial and spectral filtering allow intelligibility in noisy environments

```ad-tldr
title: Why echo happens past a threshold
Even though delaying the signal just a bit can be considered echo, some of these echoes will still cancel some frequencies, leading to comb filtering rather than the Hass effect.
With a delay of $50 ms = 0.05 s$, we would be cancelling all frequencies with a period double the delay ($0.05·2 = 0.1$), therefore, the first frequency being cancelled will be $1/0.1 = 10Hz$, which can't be heard.

Higher frequency cancellations won't be fully destructive, and it all follows fro the comb filter formula
$$f_{dip} = \frac{(2n+1)}{2\Delta t_{delay}}$$
```

# ElectroAcoustic duality
![[AES_T1_Sound_and_Acoustics_26-27.pdf#page=16&rect=9,16,702,456|AES_T1_Sound_and_Acoustics_26-27, p.16]]

Distinguish 4 levels (though mic and instrument are often classified as **low level**):
- **Mic level:** Mic and XLR connection ($\color{YELLOW} \mu V$)
	- dBSPL
- **Inst level**: Just input gain ($\color{YELLOW}mV$)
	- dbu / dbV
- **Line level**: Entire mixing process until output ($\color{yellow}mV-V$)
	- dBu / dBV
- **Power level**: From output to amp (possibly power amplifier before) ($\color{YELLOW}V$)
	- dBSPL

```ad-danger
**Phantom power acts at the line level**
- IT'S AN ADDITIONAL DC CURRENT, BUT IT DOESN'T CHANGE THE SIGNAL VOLTAGE, therefore, the $V$ labels are not affected since the signal is still the same, just another V has been added
```

# Crest factor / Peak RMS
$$V_{rms} = \frac{V_{peak}}{\sqrt{ 2 }}$$
	$V_{peak}$: NOT Peak to peak voltage

$$\text{Crest factor} = \frac{V_{p}}{V_{rms}}$$

The factor $\sqrt{ 2 }$ applies for sinusoids, other waves use different values
- The crest factor of a sinusoid is always $\sqrt{ 2 }$ since $V_{p} = \sqrt{ 2 }V_{rms}$
```ad-info
Usually, all measures, even if not specified will be $V_{rms}$
```

# Phase relationship
![[AES_T1_Sound_and_Acoustics_26-27.pdf#page=21&rect=2,283,641,443|AES_T1_Sound_and_Acoustics_26-27, p.21]]

# Goniometer / Vectorscope
- Out of phase sinewaves will form a circle
![[AES_T1_Sound_and_Acoustics_26-27.pdf#page=22&rect=111,152,604,451|AES_T1_Sound_and_Acoustics_26-27, p.22]]
Just note, for a stereo signal, often displayed as a vertical mess, while the reversed phase is distributed more horizontally
# Absorption, reflection, refraction and diffraction
**Absorption:** Energy dissipation due to transduction (from kinetic to calirific)
**Reflection:** Phenomena by which a wave gets redirected in the same medium
**Refraction**: Change of direction in a wave induced by a change in medium 
**Diffraction**: How a wave propagates spherically through a medium and how it reacts to obstacles

For diffraction, some microphones count with a structure that doesn't let specific frequencies past.

# Spatial treatments
Usually using a box in box model (containing the room in another box)

```ad-info
Acoustic isolation aims to minimize the emission and inmission of soud in a room
```

There are many design philosophies:
- LEDE: Live end, dead end (Single reflection at the back from audio at the front)
- RFZ: Reflection free zone
- Non-environment
- ESS (Early sound scattering)
## Room modes
Depending on the room size and dimensions, reflections are prone to occur in many different manners. That means, **we can find an infinite amount of frequencies whose wavelength match the dimensions of the room** - STATIONARY WAVELENGTH
- High pressure close to the walls

## Acoustic materials

- **Absorbers - Porous Materials**
Good at reducing **high frequency** (primarily), as kinetic energy is transduced into calorific energy
- **Membrane resonators**:
Good at reducing **low frequencies**
- **Helmhotz resonator**:
Based on mass-spring model, active method to reduce cancellations around the resonant frequency
- **Perforated panels**
Mixed frequency cancellation, usually mids


## [QUIZ](https://docs.google.com/forms/d/e/1FAIpQLSciYVTAJnJEQrUc__rKA5IxUJ14__S9i5IvTATJSciTMJcFgw/viewform)

---
```ad-summary
### dB clarification
$${\color{\RED}dBV} = 20\log_{10}\left( \frac{V}{V_{0}} \right) = 20\log_{10}(V) \to \text{(All in VRMS)}$$
$${\color{\LIGHTGREEN}dBu} = 20\log_{10}\left( \frac{V_{rms}}{V_{0}} \right) = 20\log_{10}\left( \frac{V_{rms}}{0.775 (rms)} \right)$$
$$V_{rms} = 0.707·V$$
$${\color{\SKYBLUE}dBW} = 10\log_{10}\left( \frac{W}{W_{0}} \right) = 10\log_{10}(W)$$
$${\color{\MAGENTA}dBm} = 10\log_{10}\left( \frac{W}{W_{0}} \right) = 10\log_{10}\left( \frac{W}{10^{-3}} \right)$$
- For $dBm$, the $10^{-3}$ is in $W_{RMS}$, thus the numerator is also $W_{RMS}$
Historically, $W_0 = \frac{(0.775)^2}{600} = 10^{-3}$, this makes $dBu$ and $dBm$ equivalent electrically
	The $600\Omega$ comes frmo standard power lines

ALL OF THESE VOLTS ARE ACTUALLY IN VRMS, THUS MAKING Prms
---
When the voltage doubles ($dBV$ and $dBu$ increase by $6 dB$. When the power doubles ($dBW$ and $dBm$ increase by $3dB$))

```


