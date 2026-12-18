# Loudspeaker classification
## Moving-coil cone radiator
Essentially, the coil moves back and fourth due to the electric force provided by the amp and the motion created by the 2 magnets around it (acting on the electricity). Both magnets and coil "contain" the sound, which will then be transmitted acoustically through the mechanical motion (**cone transforms coil movement into sound**)
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=3&rect=73,100,655,458|AES_T4_Sound Playback and Loudspeakers_26-27, p.3]]
The area above and under the coil are polarized, and around the center coil there's a magnetic field rotating
	Dust cap: Not only avoids dust, but also directs the sound in a convex manner
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=4&rect=28,27,701,451|AES_T4_Sound Playback and Loudspeakers_26-27, p.4]]
- The triangle going from small to big helps waves 

```ad-info
### Moving-coil mobility circuit
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=45&rect=57,109,657,395|AES_T4_Sound Playback and Loudspeakers_26-27, p.45]]
```
![[T4 - Sound Playback and Loudspeakers-1797163644804.webp]]
## Ribbon drivers
Just as in microphones, there are dynamic microphones that use ribbons
- Current from the amplifier excites the ribbon (not movement)
- Current between conductors creates mechanical force
- Movement creates sound

This type of speakers provide a slope that is first -3dB/oct and then -6dB/oct

```ad-caution
Unlike ribbon microphones, ribbon drivers do have a good high frequency response
```

## Heil Transformers (Air Motion transformers)
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=6&rect=37,38,678,432|T4_Sound Playback and Loudspeakers_26-27, p.6]]
It uses an "accordion" type system in which motion caused by the audio signal goes through the accordion, creating distortions.

Instead of pushing it forward like a cone, sound pressure complexity is captured by the accordion.
1. Pleated diaphragm gets excited by electrical signal
2. Magnets around it create force and thus create motion in the accordion, creating opposite direction forces that squeeze the folds
3. When compressed, air goes out with a specific pressure, creating the sound

```ad-info
title: Ribbon vs Heil
**Ribbon**: Metallic Membrane movement between magnetic plates
**Heil**: Accordion membrane letting air out due to the motion created by force induced by the magnetic field (and input electric field)
```
## Planar Magnetic radiators
Sound radiators that emit sound on a plane
- **Hybrid [[#Moving-coil cone radiator]]-[[#Ribbon drivers]] technology**
- *Aluminium ribbon over a mylar membrane*
High efficiency, high power handling

```ad-tldr
Note that all the previous ones followed:
Electric signal $\to$ Magnets create force $\to$ Motion $\to$ Air pressure

For **microphones** it was the opposite
Air pressure $\to$ Motion $\to$ Magnets create electricity due to motion $\to$ Electric signal 
```
## Electrostatic radiators 
A diaphragm (with metal) between two perforated metal plates have opposite charges. Both plates create attraction force, but they're balanced until a sound voltage is attached to the plates.
- Depending on the voltage on each plate, attraction balance will be broken and diaphragm will move to one side or the other
- Since the movement is based on the audio signal in an oscillatory motion, the motion creates air pressure

```ad-caution
BASICALLY THE REVERSE OF CONDENSER MICROPHONES, WHERE CAPACITANCE CHANGED BASED ON DISTANCE TO THE BACKPLATE
```

![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=10&rect=42,29,671,269|AES_T4_Sound Playback and Loudspeakers_26-27, p.10]]

Pros
- Full range radiation
- Detailed with low distortion
Cons:
- Power requirement
- Fragility
- Cost
- Size and placement
## Distributed Mode Loudspeakers
The entire surface of the DML panel vibrates
- Different exciters generate different modes of vibration
- Speakers placed on a plate strategically

Has a wide dispersion, diffuse sound, is **less sensitive to room acoustics** and a broad frequency range, but has a limited low frequency response and really depends on the material.

## Piezoelectric Radiators
Sound based on acoustic impedance and the surface of the piece itself, which deforms to create sound waves.
On microphones, deformation was caused by the soundwaves themselves
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=14&rect=39,324,524,455|AES_T4_Sound Playback and Loudspeakers_26-27, p.14]]
# Horns
They're just amplifiers (through impedance matching) that also direct sound 
- They can be coupled with speakers to increase sound power
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=15&rect=42,25,687,458|AES_T4_Sound Playback and Loudspeakers_26-27, p.15]]
```ad-info
Even with a lot of power, only between 1% and 5% of it comes out as sound on a speaker, making horns a lot more useful.

**Impedance matching refers to transmission with reduced losses**
```

Since destructive interference happen, the sound will get amplified but the sound will be worse, hence the following frequency response
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=16&rect=24,11,706,474|AES_T4_Sound Playback and Loudspeakers_26-27, p.16]]
	Some horn shapes can still remove significant frequency gaps

---
# Frequency range classification
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=17&rect=33,8,667,449|T4_Sound Playback and Loudspeakers_26-27, p.17]]
	Bass usually under 200 Hz
	Tweeter usually over 2k

# Mounting influence
The way the speaker is mounted (not the enclosure) also affects the output
- Free air = dipole effect (cancellation occurs at the middle due to opposite sides radiating opposite power) 

## Box Volume
With small volumes, resonances occur with a high $Q$ ("peak pronunciation")
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=19&rect=17,211,685,455|AES_T4_Sound Playback and Loudspeakers_26-27, p.19]]
- The bigger the volume, the lower the resonant frequency, the less Q (smoother curve) and less the power (air dissipation)

## Infinite Baffle
It refers to a dipole cancellation setup (wall in the middle). The principle above still applies though, but volume reductions are much greater since the dipole cancellation is now gone
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=20&rect=145,150,581,455|AES_T4_Sound Playback and Loudspeakers_26-27, p.20]]

	## Bass Reflex Enclosure 
Refers to enclosures with a hole, usually dedicated to the resonance of bass frequencies
- As seen in [[#Closed / Sealed box impedance]], the port itself creates a resonance in a low frequency

This frequency can be adjusted internally, it depends on port Area, shape, internal labyrinths, ...
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=21&rect=56,82,698,448|AES_T4_Sound Playback and Loudspeakers_26-27, p.21]]

## Passive radiators and Band Pass enclosure
Just with the enclosure, we can obtain either radiators or band pass filters due to the enclosure shape
- Depending on the shape, the added radiance created by the enclosure depends on the wavelength and the actual enclosure bounds

It differs from the bass reflex in that **the port is inside the enclosure, and heard from one of the ports**, this leads to the whole signal being filtered rather than just creating resonances on top of the actual speaker output

## Box Shape and Diffraction influence
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=23&rect=36,48,658,458|AES_T4_Sound Playback and Loudspeakers_26-27, p.23]]

```ad-info
Above the baffle step ($\lambda/2$), diffraction might generate 6dB boosts, which can be filtered digitally
```
# Specifications
![[T4 - Sound Playback and Loudspeakers-1793642817561.webp]]
## Sensitivity (dB SPL)
For speakers:
- Measured at 1 m
- 1 KHZ
- 1W (for mics it was pressure)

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

```ad-info
The crossover frequency can vary between systems, at the [[#Specifications]]
```

They are both circuits, but one uses passive components and the other active ones, so the only differences is in the setup:
![[T4 - Sound Playback and Loudspeakers-1793643675804.webp]]
	Due to the high amount of impedance components on the passive circuits, there's a lot of power consumption

# Speaker efficiency / performance
$$n[\%] = \frac{P_{acus}}{P_{elec}}$$
- Obtain $P_{elec}$ from W delivered to speaker
- $P_{acus}$ from sensitivity (Obtain W from SWL)
![[T4 - Sound Playback and Loudspeakers-1797554977901.webp]]
# Driver Alignment
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=34&rect=53,59,670,446|AES_T4_Sound Playback and Loudspeakers_26-27, p.34]]
## Subwoofer alignment
Aligning subwoofers with the rest of the sound is important for various acoustic and physical reasons. The main one **is aligning subwoofer timing sound to the rest of the system ($>$ crossover frequency)**

- Radiation should usually go to the public, while minimizing to the stage to avoid unnecessary rumbling
	- *STACKED* and *SEPARATED* woofers work best for this (in opposite directions with opposite phase, aligned to have same waves)

# Live setupts
## Onstage monitoring
As said  in [[T1 - Sound & Acoustics]]]], line arrays benefit from cylindrical radiation, thus more power radiated with less distance falloff
![[T4 - Sound Playback and Loudspeakers-1793646442198.webp]]

## P.A / F.O.H Systems
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=42&rect=23,20,702,481|AES_T4_Sound Playback and Loudspeakers_26-27, p.42]]

# Loudspeaker connection
A good balance is series-parallel, as it avoids the issue of extremely high current at the cost of low impedance

For speakers:
- **Series**: Sum of impendances
- **Parallel**: $\frac{\text{Impedance (not sum)}}{\text{nº speakers}}$
Parallel connections end up being less costly in terms of impedance, even with many speakers
- Thus we can obtain more $W$ while the $V$ is kept constant
- $I$ is increased to compensate and verify $W = VI$
	- THIS CAN BURN THOUGH (HIGH CURRENT)
	- Abusing parallel speakers might create **way too much current, which is a problem**
![[T4 - Sound Playback and Loudspeakers-1797506933690.webp]]
---
# Impedance
In the context of loudspeakers, impedance indicates how much the driver opposes the **electrical current** from the amplifier. Because the driver is an electromechanical device, the **mechanical motion** of the cone generates a reverse voltage that directly alters this electrical impedance across different frequencies.

```ad-tldr
Basically, a sound wave is generated from the mechanical motion of the speaker driver, this motion is introduced by an electric current which then creates movement as its surrounded by magnets. Due to this movement, an **opposing** voltage is created, leading to the impedance peak.

This peak is then shifte based on the box's properties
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
It's a combination
```

## Bass reflex open
With the bass reflex, we go from 1 peak to *2 different peaks* due to the presence of a port as an additional air flow medium
- $f_{low}$: **Resonant frequency of the box ("unloaded")**
- $f_{high}$: **Resonant frequency of the driver**
	These last two were in one same peak in the sealed box case
- $f_{port}$: THE REASON WHY THIS DOESN'T CREATE A PEAK IS BECAUSE IT'S A PROPERTY OF THE ENCLOSURE. The circuit doesn't need to oppose with as much strength given that it's not a resonance generated at the driver. Resonance in the port manifested as air pressure reduces motion of the cone (which vibrates), thus creating the minimum as without movement, **no opposing voltage can be generated**.
- TLDR, IT'S NOT A RESONANCE OF THE DRIVER, THUS MOTION DOES NOT HAPPEN, instead, resonance at the box creates pressure and removes whatever movement there was, since no movement no voltage induced
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=50&rect=59,18,660,445|AES_T4_Sound Playback and Loudspeakers_26-27, p.50]]
```ad-caution
The top-left graph saying tha the middle is the resonant frequency of the box is a generalization. **It's the resonant frequency of the port, but since the box resonances are controlled through the port, they're simply labeled as box resonances**. Still, the behavior matches with the port as it reduces motion at the cone due to resonance outside the driver
```

## Bass reflex vs closed box vs Free Air FREQ RESPONSES
![[AES_T4_Sound Playback and Loudspeakers_26-27.pdf#page=52&rect=42,25,703,475|AES_T4_Sound Playback and Loudspeakers_26-27, p.52]]
	A dip is created instead of a peak due to the same reason as impedance, **the coil movement drops to a minimum when the port creates resonance**
	The other resonance peaks don't act as spikes due to the impedance, generating a counter current from the motion, which damps it

```ad-tldr
So the full thing about impedance peaks and resonances is 
Loudspeaker creates current, current between magnets moves coil (or ribbon), coil generates sound through the cone, resonance appears and cone moves more, impedance peak due to sudden resonance, generates counter electricity, counter emf creates movement again, smoothing peak and acoustically, smoothing the resonance

(Electric to motion to sound, resonance (sound) to motion to electric, then motion again)
```


# Summary
![[T4 - Sound Playback and Loudspeakers-1797381605052.webp]]
![[T4 - Sound Playback and Loudspeakers-1797381617565.webp]]![[T4 - Sound Playback and Loudspeakers-1797381634105.webp]]![[T4 - Sound Playback and Loudspeakers-1797381661809.webp]]![[T4 - Sound Playback and Loudspeakers-1797381679850.webp]]![[T4 - Sound Playback and Loudspeakers-1797381689948.webp]]![[T4 - Sound Playback and Loudspeakers-1797381704475.webp]]