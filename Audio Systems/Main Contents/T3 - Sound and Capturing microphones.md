Microphones can be classified in **acoustic terms**:
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=3&rect=94,153,601,230|AES_T3_Sound_Capturing_and_Microphones_26-27, p.3]]

By the transduction principle, we can also consider
- Electro**dynamic** microphones (passive)
	- [[#Moving Coil Transduction]] / [[#Ribbon microphones]]
- Electro**static** microphones (active)
	- [[#Condenser microphones]], Electret
- [[#Piezoelectric Microphones]] (active or passive)

```ad-info
Part of a microphone is a **transducer**, as it converts (sound) energy into (electrical) energy.
We will cover the transduction part of every microphone
```

We also differentiate by their capture range:
- **Pressure microphones** - OMNIDIRECTIONAL
- **Gradient pressure microphones** - DIRECTIONAL RESPONSE (cardioid, 8, hyper cardiods)
# Electrodynamic microphones (passive)
## Moving Coil
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=4&rect=109,89,625,410|AES_T3_Sound_Capturing_and_Microphones_26-27, p.4]]
It works similar to a standard membrane speaker. It's transduction works such that the sound energy gets absorbed by the *diaphragm* of the microphone as waves. This creates a movement in the voice coil between the magnets, inducing current

Pros:
- Reliable and strong
- Support over pressure
- Colored / Selective frequency response
- No phantom power (passive)
- Low output impedance

As cons however:
- Transients slow response - SEE [[Transient Response]]
- Low sensitivity
- Non flat tailored response
- Not the best frequency response - NOT TAILRED FOR RECORDING

*So, since it can support pressure better, we can scream more into the mic and the audio won't clip, which matches well with the fact that the microphone has a low sensitivity*.
## Ribbon microphones
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=6&rect=56,137,636,378|AES_T3_Sound_Capturing_and_Microphones_26-27, p.6]]
### Ribbon Transduction
The sound waves excite the ribbon and due to the movement between two magnetic field, voltage is created on the moving conductor. **Due to the small power is then connected to a transformer**.

Due to the small and **light** membrane, the sensitivity is improved compare to the previous case, though the transformer is still needed 

```ad-danger
Due to the small corrugated ribbon, loud soud can easily break it even without being connected
```
# Electrostatic Microphones
## Condenser Microphone
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=9&rect=147,51,580,167|AES_T3_Sound_Capturing_and_Microphones_26-27, p.9]]
	DC blocking capacitor just blocks the phantom power so it doesn't alter the signal
	Amplifier creates a more useful, lower impedance signal from the high impedance and low energy signal

### Condenser Microphone Transduction
The sound wave **excites the diaphragm, which creates a capacitance change (Farads)** due to the distance between diaphragm and back plate, which changes the voltage across the capacitor. **This changing capacitance generates electrical audio signal**

*Phantom power* is needed to provide proper polarization to the circuit

## Electrec technology (NO PHANTOM)
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=11&rect=56,333,680,459|AES_T3_Sound_Capturing_and_Microphones_26-27, p.11]]
- Almost like a condenser microphone but with a permanently charged backplate, making diaphragm changes already induce a voltage without the need for phantom power

```ad-example
**Shure SM57:** Gradient pressure (Cardioid), Electrodynamic (moving coil)
**dBX:** Pressure (Omnidirectional), Electrostatic (Electret-condenser)
**AKG p420:** Pressure and gradient pressure (adjustable), Electrostatic (Condenser: Needs 48V phantom power)
```
# Piezoelectric Microphones
## Piezoelectric Transduction
Used in acoustic guitar pickups, contact microphones or even violin bridges
They're just a material that generates a voltage when flexed or deformed

# MEMS microphones (Micro electro-mechanical systems)
Microphones usually embedded in other devices, similar to a condenser microphone, it uses a diaphragm and a capacitor, **with the main difference being that they're both integrated into the MEMS**
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=12&rect=12,196,696,433|AES_T3_Sound_Capturing_and_Microphones_26-27, p.12]]
- Actual transduction at the MEMS
- The rest of the components have to do with input and connection with the device (like a phone's microphone)

Some properties include
- Are smaller
- Can provide ADC incorporated in ASIC (Application specific integrated circuit)
- Have lower impedance (better in electrically noisy environments)
- Have a narrower operating voltage range
- Are highly tolerant to external mechanical vibration and extreme temperature variations

# Transducer Classification

![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=13&rect=21,29,711,437|AES_T3_Sound_Capturing_and_Microphones_26-27, p.13]]
	Electrodynamic frequency responses lack high end 
	Electrostatic frequency responses are usually full range

## Applications
**Moving Coil:** Usually for a live setting
**Ribbon**: Studio vocals, guitar amplifiers, orchestral and chamber music recordings - Smoother sounds
**Condenser**: Studio recordings, high fidelity capture
**Electrec**: Portable and wearable devices (lavalier mics), smartphones, tablets, conferencing systems, consumer audio devices, voice assistants.
**Piezoelectric**: Contact pickups for acoustic instruments 
**MEMS**: Embedded in consumer electronics such as smartphones, laptops, hearing aids

```ad-info
Different microphones provide different frequency responses, which means that, to obtain the voltage of the microhphone given a dBSPL input, we need to take into account
1. Frequency response
2. Microphone sensitivity
```

---

# Acoustic Classification
These propagation types can also vary with the frequency, and microphones like the **AKG P420** have a switch to change it manually
## First order polar patterns
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=17&rect=21,112,701,450|AES_T3_Sound_Capturing_and_Microphones_26-27, p.17]]
```ad-important
For different frequencies, the cardiod shape can change
![[T3 - Sound and Capturing microphones-1792085169277.webp]]
	SM58
```
# Distance and directivity factor
- **Distance factor:** How far away you can place a microphone while maintaining a certain balance between direct sound and reverberant sound.
	- It indicates how far we can be from the source with the given $Q$ so that mainly the source sound is heard, rather than other background noise
- **Directivity factor ($Q$):** How strongly a microphone favours sound arriving from a particular direction compared with sound arriving from other directions.
	- If omnidirectional, $Q = 1$, while a directed microphone will have a higher $Q$
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=18&rect=80,88,651,460|AES_T3_Sound_Capturing_and_Microphones_26-27, p.18]]
```ad-info
Observe that the DF becomes higher as the polar pattern becomes more directional.
The higher the $Q$, the more directional the pattern is, thus a higher DF since it will still pick up source audio
```

## Proximity effect
For directional microphones, getting close to the object that emits sound will create a large increase on the low end. This is not present on omnidirectional microphones, which present a full band increase
- Present for any transduction type
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=30&rect=289,24,697,183|AES_T3_Sound_Capturing_and_Microphones_26-27, p.30]]

# Dual diaphragm microphones
Some of the first order polar patterns are not fully achievable with a single diaphragm, thus some shapes like subcardioid need at least 2 diaphragms:
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=21&rect=37,41,699,378|AES_T3_Sound_Capturing_and_Microphones_26-27, p.21]]
	**Rule of thumb**: Subtraction creates 2 circles, thus only bidirectional and super / hyper cardioid

# Special Microphones
See [[Special Applications]]

# Specifications
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=28&rect=52,79,673,451|AES_T3_Sound_Capturing_and_Microphones_26-27, p.28]]
**Sensitivity**:
- The output voltage it provides for a given sound pressure
- Always done with 1 Pascal of pressure
- 1 m away
- At 1000 Hz
**Dynamic range**:
- Difference between maximum volume until clipping (Total Harmonic Distortion) and noise
**Signal to noise (S/N)**
- Difference between reference pressure ($20^{-6}$) and noise
**Transient response**:
- Microphone respone's to transients
- Moving coil has a slow transient response
**Frequency response curve**

# Phantom power
Only for condenser microphones

**Unbalanced / Assymetric connection**, phantom power needs a balanced connection
*It's necessary to avoid external power getting through and affecting the PA power*

```ad-important
THIS DOESN'T MEAN THAT THE CABLE CARRIES MORE VOLTAGE THOUGH
A mic (XLR) cable (**Mic-level audio voltage:** Usually **0.001V to 0.01V** (1 to 10 millivolts, or roughly -60 dBV to -40 dBV).)
```

# Wireless transmission
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=40&rect=3,137,702,461|AES_T3_Sound_Capturing_and_Microphones_26-27, p.40]]
	Usually work through modeulation or **compander**

# Inverse Square law and Relative Humidity
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=33&rect=171,123,553,452|AES_T3_Sound_Capturing_and_Microphones_26-27, p.33]]
The more humid the air


# Balanced vs unbalanced connections
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=39&rect=35,13,699,462|AES_T3_Sound_Capturing_and_Microphones_26-27, p.39]]
**Phantom power needs a balanced connection so that no interferences happen**
- On the condenser microphone, there's already a DC blocker capacitor, but this doesn't protect the rest of the circuit

TRS cables can be used in any type of circuit:
- In non-balanced lines, Tip and Ring get adapted to be a stereo audio rather than signals $+A$ and $-A$, while the Sleeve is a shared ground
# Direct inputs (DI’s)
Essentially soundcards that we can use to obtain the output of a microphone without actually needing to record anything

DI's **adapt signal to the hardware and creates a balanced circuit**
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=42&rect=66,218,648,432|AES_T3_Sound_Capturing_and_Microphones_26-27, p.42]]

# Mid-side (MS) signals
Recordings made with a cardioid and a bidirectional microphone angled 90º
![[AES_T3_Sound_Capturing_and_Microphones_26-27.pdf#page=26&rect=25,83,693,458|AES_T3_Sound_Capturing_and_Microphones_26-27, p.26]]

# Characterizing freq. response with microphone types
All of the previous can be characterized through the frequency response
- Different frequency responses on the low end depending on distance - *DIRECTIONAL (GRADIENT PRESSURE)*
- 
```ad-important
Lab: Smaller echo delay for impulsive sound
```

*For exercises, we will modify the sensitivity to adjust to the new values*
- Knowing the Pressure needed to obtain $x V$ if the sensitivity is $S_{V} = yV$: $\to yV·Pres = xV$  

```ad-example
![[T3 - Sound and Capturing microphones-1793830467259.webp]]
```
```ad-caution
ALL OF THIS OPERATIONS WON'T BE DONE WITH $dB's$ since we need linear units. If we really wanted to do it we would need to turn everything into $dB$ with log
```


See comparisons and such on [[T3.5 - Electro Acoustic Analogies]]