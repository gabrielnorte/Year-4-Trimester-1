# Loudspeaker classification
## Moving-coil cone radiator
![[T4_Sound Playback and Loudspeakers_26-27.pdf#page=3&rect=125,144,649,458|AES_T4_Sound Playback and Loudspeakers_26-27, p.3]]
The area above and under the coil are polarized, and around the center coil there's a magnetic field rotating
	Dust cap: Not only avoids dust, but also directs the sound in a convex manner
![[T4_Sound Playback and Loudspeakers_26-27.pdf#page=4&rect=63,14,697,454|T4_Sound Playback and Loudspeakers_26-27, p.4]]
- The triangle going from small to big helps waves 

## Ribbon drivers
Just as in microphones, there are dynamic microphones that use ribbons
- Inducing a magnetic field on the two magnets moves the coil and creates the sound

This type of speakers provide a slope that is first -3dB/oct and then -6dB/oct


## Heil Transformers (Air Motion Transfers)
![[T4_Sound Playback and Loudspeakers_26-27.pdf#page=6&rect=37,38,678,432|T4_Sound Playback and Loudspeakers_26-27, p.6]]
It uses an "accordion" type system in which motion caused by the audio signal goes through the accordion, creating distortions.

```ad-info
title: Ribbon vs Heil
Ribbon: Membrane movement between magnetic waves
Heil: Movement through accordion membrane causing deformations between magnetic waves
```

## Planar Magnetic radiators
Emitting on a plane membrane

## Electrostatic radiators 
Full range radiation, works through air compression and others

## Distributed Mode Loudspeakers
The entire surface of the DML panel vibrates
- Different exciters generate different modes of vibration

## Piezoelectric Radiators
Sound based on acoustic impedance and the surface of the piece itself

## Horns
They're just amplifiers (through impedance matching) that also direct sound 
- They can be coupled with speakers to increase sound power
![[T4_Sound Playback and Loudspeakers_26-27.pdf#page=15&rect=42,25,687,458|T4_Sound Playback and Loudspeakers_26-27, p.15]]
```ad-info
Even with a lot of power, only between 1% and 5% of it comes out as sound on a speaker, making horns a lot more useful
```

Since destructive interference happen, the sound will get amplified but the sound will be worse, hence the following frequency response
![[T4_Sound Playback and Loudspeakers_26-27.pdf#page=16&rect=24,11,706,474|T4_Sound Playback and Loudspeakers_26-27, p.16]]

## Frequency range classification
![[T4_Sound Playback and Loudspeakers_26-27.pdf#page=17&rect=33,8,667,449|T4_Sound Playback and Loudspeakers_26-27, p.17]]

## Mounting influence
The way the speaker is mounted (not the enclosure) also affects the output
- Free air = dipole effect (cancellation occurs due to opposite sides radiating opposite power)

## Passive radiators and Band Pass enclosure
Just with the enclosure, we can obtain either radiators or band pass filters due to the enclosure shape
- Depending on the shape, the added radiance created by the enclosure depends on the wavelength and the actual enclosure bounds
# Specifications
![[T4 - Sound Playback and Loudspeakers-1793642817561.webp]]
## Sensitivity
For speakers:
- Measured at 1 m
- 1 KHZ
- 1W

The resulting SPL is the sensitivity, though it's still important to differentiate **vertical and horizontal sensitivity** - LIKE THE CARDIOD SHAPE IN MICROPHONES
- Rotating the speaker will yield different responses, just like when rotating the microphone
```ad-info
The sensitivity is always measured on-axis, so that the wavelengths look the same at that point. Even looking straight, the enclosure might direct the sound somewhere else, so on-axis means taking this into account
- Modern systems usually clarify this or make the waves in-phase when they reach a micophone on axis
```

![[T4 - Sound Playback and Loudspeakers-1793642596638.webp]]

- The angle just indicates where the sound is heard the best ($\approx$ same frequency response)
- It doesn't have to do with horizontal sensitivity

## Horizontal / Vertical Directivity
What was said before, not all speakers handle directivity the same, some speakers can direct on a wider range than others
- It can be controlled with **horns**


# Crossovers
They arise from the need to separate audios into different bands to send them to different channels (Tweeter, bass, ...)
- Passive crossovers - *After amp*
	- Capacitor, resistors, inductors, ...
- Active Crossovers  - *Before amp*
	- Separate with an active two way filter, then sent to a power amplifier with different drivers

They are both circuits, but one uses passive components and the other active ones, so the only differences is in the setup:
![[T4 - Sound Playback and Loudspeakers-1793643675804.webp]]
	Due to the high amount of impedance components on the passive circuits, there's a lot of power consumption
# Subwoofer alignment
Aligning subwoofers is important for various acoustic and physical reasons
- Radiation should usually go to the public, while minimizing to the stage to avoid unnecessary rumbling
	- *STACKED* and *SEPARATED* woofers work best for this (in opposite directions with opposite phase, aligned to have same waves)

# Onstage monitoring
As said  in [[T1 - Sound & Acoustics]]]], line arrays benefit from cylindrical radiation, thus more power radiated with less distance falloff
![[T4 - Sound Playback and Loudspeakers-1793646442198.webp]]

# Loudspeaker connection
A good balance is series-parallel, as it avoids the issue of extremely high current at the cost of low impedance

For speakers:
- **Series**: Sum of impendances
- **Parallel**: $\frac{\text{Sum of Impedances}}{\text{nº speakers}}$
Parallel connections end up being less costly in terms of impedance, even with many speakers
- Thus we can obtain more $W$ while the $V$ is kept constant
- $I$ is increased to compensate and verify $W = VI$
	- THIS CAN BURN THOUGH (HIGH CURRENT)
	- Abusing parallel speakers might create **way too much current, which is a problem**


# Impedance
In the context of loudspeakers, impedance indicates how much the driver opposes the **electrical current** from the amplifier. Because the driver is an electromechanical device, the **mechanical motion** of the cone generates a reverse voltage that directly alters this electrical impedance across different frequencies.

```ad-tldr
Basically, a sound wave is generated from the mechanical motion of the speaker driver, this motion is introduced by an electric current which is opposed by an electrical impedance
```

So, depending on the type of enclosure the driver's located in, the impedance curves along the frequency will change. Also note that, for all the following, **peaks and dips always come with a phase = 0 at that frequency**
## Closed / Sealed box impedance
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=47&rect=37,22,694,447|AES_T4_Sound Playback and Loudspeakers_26-27, p.47]]
The peak will indicate the resonant frequency of the system (not just the enclosure or the driver alone)

```ad-info
- Inductive behavior: Matches with positive slopes
- Capacitance behavior: Matches with negative slopes
- Resistive: "Flat" regions
  
The opposition of inductance and capacitance matches with the expected LC circuit (oscillations)
```

**Even with single peaks, the resonance frequency is not solely of the enclosure or the driver, it's everything at once, and we can't really separate it.**

## Free air
With free air, we can also find a single peak, though the impedance curve (matching with resonant frequency) is often lower as the resonant frequency is not bound to the enclosure bounds, thus, longer wavelengths (smaller frequencies) can resonate easier

**In free air, no enclosure occurs, thus the sound resonance depends on the drivers characteristics**
- Woofers: Low peak
- Tweeters: High peak

```ad-question
When enclosed, does the peak move straight to the resonant frequency of the box or is it still a combination between box + driver + anything ...?
```

## Bass reflex open
With the bass reflex, we go from 1 peak to *2 different peaks* due to the presence of a port as an additional air flow medium
- $f_{low}$: Resonant frequency of the box ("unloaded")
- $f_{high}$: Resonant frequency of the driver
	These last two were in one same peak in the sealed box case
- $f_{port}$: THE REASON WHY THIS DOESN'T CREATE A PEAK IS BECAUSE IT'S A PROPERTY OF THE ENCLOSURE. The circuit doesn't need to opposite with as much strength given that it's not a resonance generated at the driver. Resonance in the port manifested as air pressure reduces motion of the cone (which vibrates), thus creating the peak
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=50&rect=59,18,660,445|AES_T4_Sound Playback and Loudspeakers_26-27, p.50]]
```ad-caution
The top-left graph saying tha the middle is the resonant frequency of the box is a generalization. **It's the resonant frequency of the port, but since the box resonances are controlled through the port, they're simply labeled as box resonances**. Still, the behavior matches with the port as it reduces motion at the cone due to resonance outside the driver
```

