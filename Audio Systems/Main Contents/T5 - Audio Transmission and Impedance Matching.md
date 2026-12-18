# Audio Transmission
We want to achieve the best signal fidelity at each step (input, preamp, mixer, ...). On a higher level:
- *Low level*: Input & Input gain 
- *Line level*: EQ, channel level, mixer output
- *Power level:* Speaker

## Noise sources
- Inherent Noise in the Audio Signal
- Noise from Analog Equipment
- Noise from Power Amplifier Gain
- Poor Wiring
- Ground Loops
- AC Line Noise
- Radio Frequency Interference
- Computer Noise
- Transformer Noise

```ad-note
Noises can be classified based on their sound:
- **Hum**: Steady low freq sound (50Hz-60Hz) without significant harmonics
- **Buzz**: Steady-state noise with many harmonics (Touching jack tip when plugged to amp)
- **Hash**: Pulsating buzz type noise
- **Hiss**: Similar to white noise but higher pitch, often like steam or rain or a rooftop
``` 

# Conductor cables
Conductor cables are the simplest elements in a circuit, though they can introduce response problems at the frequency extremes due to their *design, length, and the circuitry to which it's connected*

See [[Connection Setups - Balanced and Unbalanced]]

## Treating noise
Denoting *electrical noise and electromagnetic interference* as *EMI*, we combat it with a **SHIELD** on the cables.
The shield surrounds the inner signal
- Reflects energy
- Conducts noise to ground
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=16&rect=53,61,683,292|AES_T5 - Audio Transmission and Impedance Matchin, p.16]]

**Shielding can have a negative impact on the cable though**, as it increases the capacitance.
- Cables have both inductance and capacitance (around $40pF / 30 cm$)
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=19&rect=39,40,669,275|AES_T5 - Audio Transmission and Impedance Matchin, p.19]]
	Reactance in capacitor-only circuit at a certain frequency
	R: Cable resistance given materials and properties
```ad-important
**Longer cable**:
- More resistance
- More capacitance (more high frequency cuts)
- More inductance (usually negligible)

Thus shielding has the same effect as increasing the capacitance, creating a high frequency cut
```


```ad-info
### Common mode signal and Common mode signal rejection ratio
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=17&rect=49,16,664,443|AES_T5 - Audio Transmission and Impedance Matchin, p.17]]
**Given that the actual signal contents are different ($+V$ and $-V$) in a balanced circuit, the common signal can be rejected as it is noise**
```

## Twisted Pair
Another possible cable that is often used are twisted pair cables. They're two conductors on a single circuit that are twisted for improved electromagnetic compatibility
*It reduces electromagnetic radiation from the pair and crosstalk between neighbouring pairs and improves rejection of external electromagnetic interference.*

```ad-info
Without twisted pairs, nearby conductors can cross-talk and create interferences with each other
```

## Balanced and unbalanced cables
**Unbalanced cables** (RCA, TS)
- Susceptible to interference and signal loss 
- Keep under 6.1 m (20 feet)
**Balanced cables** (XLR, TRS)
- Counteract interference
- Can run much longer without signal loss (double the voltage)
- Usually good under 30.5 m (100 ft)
- ==🟢Can provide phantom power==
**Speaker cables**: The length can play a role, especially regarding resistance. Resistance increases with cable length and reduces with cable width ($R = \frac{KL}{d^2}$). This is why it’s essential to choose thicker gauge cables for longer runs, to balance the resistance and avoiding making it too high. No interference issues for the voltage range in loudspeaker signals.
	*On a speaker's circuit, many high resistances in series might mean slow current*

![[T5 - Audio Transmission and Impedance Matching-1797411925903.webp]]
# Connectors
**Single ended / Assymetrical / Unbalanced (Consumer use)**
- RCA
- Tip Sleeve (*TS*)

**Differential / Symmetrical / Balanced (Professional use)**
- XLR
- Tip-Ring-Sleeve (TRS)

```ad-info
A single TRS cable can carry stereo information, as it is formed by 2 TS cables
- Each TS cable carries mono information from each channel
- Each TS is separated from each other
- All mixed into a single TRS cable, creating TS1-TRS and TS2-TRS connections
  
On mono audio though, the audio just goes through a transformer that creates the same signal but for positive and negative. **A single TS can't carry stereo**
  
https://www.instagram.com/reel/DEs_3u2gh0_/?igsh=MWxjenFiaWI2Y21kdQ%3D%3D
```

Given that both XLR and TRS use 3 pins, they are related as follows

| XLR   | TRS    | Signal | Wire   |
| ----- | ------ | ------ | ------ |
| Pin 1 | Sleeve | Ground | Shield |
| Pin 2 | Tip    | +      | Red    |
| Pin 3 | Ring   | -      | Black  |
```ad-caution
Remember balanced circuits, that sent the seignal with inverse polarity, that's the + and - signal above (sent by tip and ring respectively)

**Shield** is connected to PIN1, but it also shields the other cables
```
# Ground
Ground is a shared reference node between all parts of a circuit
- No voltage difference unless $\underline{Z_{g}}$ is considered
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=23&rect=55,22,675,357|AES_T5 - Audio Transmission and Impedance Matchin, p.23]]

| Grounding type                                                                                                                                                                    | Visualization                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| *Earth or signal ground*:<br>the return current path of a signal current back to its source.                                                                                      | ![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=24&rect=470,343,646,445\|AES_T5 - Audio Transmission and Impedance Matchin, p.24\|180]] |
| *Functional ground:* A ground for other purposes than electrical safety, e.g., for mitigating EMC and EMI issues. USED FOR GROUND LIFT                                            | ![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=24&rect=460,241,659,339\|AES_T5 - Audio Transmission and Impedance Matchin, p.24\|180]] |
| *Safety ground:* means the ground of an electrically conductive chassis or electric circuit, which protects humans against shock hazards and the electric circuit from ESD pulses | ![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=24&rect=463,123,656,233\|AES_T5 - Audio Transmission and Impedance Matchin, p.24\|180]] |
| *Chassis ground:* it refers to the connection that establishes an electrical link to a metallic enclosure. For instance, cable shields are usually connected to chassis ground.   | ![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=24&rect=481,29,639,118\|AES_T5 - Audio Transmission and Impedance Matchin, p.24\|180]]  |
## Ground loop
A ground loop occurs when a ground can be reached by more than one path, leading to a physical loop around the ground
This might occur due to careless layout, accidental or unexpected ground connections, or when two or more appliances are connected together

![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=25&rect=446,14,692,457|AES_T5 - Audio Transmission and Impedance Matchin, p.25|300]]

## Ground lift
Ground lift or earth lift is a technique used to reduce or eliminate ground-related noise arising from ground loops in audio cables.
Opens the connection between the equipment ground and the shielding conductor of audio cables attached to the equipment, leaving those cables grounded only at their opposite end, meaning, *each equipment will have its own ground*

Professional equipment used for balanced circuits often include a **ground lift switch**, eliminates unwanted hum and buzz by interrupting the ground loops between equipment, preventing current flow along the cable shield between two devices.

```ad-example
In XLR cables, this disconnects pin 1, but this is not the only ground source.

For these cables, **PIN 1 is the cable's ground and shield**, and it can conflict with the ground provided by, for instance, the AC or the rest of the circuit's ground, thus creating a ground loop.

By activating the ground lift switch, pin 1 gets disconnected from this ground loop and the microphone then only depends on the circuit's ground
- We can't only depend on the circuit's ground though, as PIN 1 also provides a **shield**, which might reduce noise even more efficiently

If the noise is due to the ground loop, we will lift the switch, and as long as this doesn't create noise due to the lack of shield we're good. On the other case, we might have a bit more noise with the ground lift switched since we now rely on the cable ground


---

- In XLR cables, pin 1 connects the cable shield to the equipment chassis.
- However, the equipment also has its own protective earth connection.
- Connecting two pieces of equipment through pin 1 can create an additional conductive path between their chassis, potentially forming a ground loop.
- By activating the ground lift, pin 1 is disconnected at one end, interrupting this unwanted current path.
- The audio signal continues through pins 2 and 3, and the equipment retains its protective earth connection.
- However, disconnecting pin 1 can reduce the effectiveness of the cable's shielding, potentially making the audio signal more susceptible to electromagnetic interference.
  
A ground lift doesn't necessarily make the shielding ineffective. The shield remains physically around the conductors, and its connection at the other end remains intact. The actual impact depends on the equipment's grounding and shielding design.
```


# Phantom power
Phantom power is required for many microphones, especially professional condenser and active direct box types
Usually a *48 Vdc* power supply applied to both polarities of the differential input (**ONLY FOR BALANCED**) through 6.8 k polarity
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=32&rect=19,29,717,238|AES_T5 - Audio Transmission and Impedance Matchin, p.32]]
	See that the actual signal input is separated from the phantom power, the latter is added on top
# Direct injection Box ([[T3 - Sound and Capturing microphones#Direct inputs (DI’s)]])

A DI box (direct input or direct inject) is used to connect a high output impedance unbalanced output signal to a low-impedance, microphone level, balanced input ($unbalanced\to balanced$)
**Active:** Based on a preamp (NEEDS PHANTOM)
**Passive**: Transformer isolation
- Less expensive
- Turns ratios from 10:1 to 20:1
- Coloured colors

```ad-example
****A high-impedance signal isn't missing power or frequencies on its own; rather, it is fragile and easily weakened** when pushed through long cables or plugged into the wrong input**
- A guitar cable's pickups are really weak, a DI box stabilizes the signal by making it less sensitive, turning it into a balanced connection (better noise control with +6dB of headroom) and increasing drive strength to avoid cable losses
```
---
# Impedances

```ad-important
Impedance peaks occuring at resonant frequencies makes sense.
When a sound is generated and it creates resonance, we find a mechanical peak. However, in response, the speaker generates **maximum electrical opposition**, that is, maximum impedance (like how a microphone reacts to sound)
Therefore, the resonance is not a consequence of the impedance, but rather the opposite. The impedance is cause dby the opposing electrical movement due to resonance 
```
**It's a measure of opposition that a circuit presents to a current when a voltage is applied**
- Combined effect of ohmnic resistance ($\Omega$) and reactance ($X$)
$$Z = R+jX$$
$$Z = \sqrt{ R^2+jX^2 }$$
$$\boxed{Z = \sqrt{ R^2+j(X_{L}-X_{C})^2}}$$
```ad-info
title: Remember
Capacitors: V is lagged $\frac{\pi}{2}$ compared to $I$
Inductors: V is anticipated (I is lagged) $\frac{\pi}{2}$ compared to $I$ 
```
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=37&rect=42,30,687,253|AES_T5 - Audio Transmission and Impedance Matchin, p.37]]
	The inverse notation for $C$ is due to the fact that the capacitor uses the inverse notation for series and parallel
$$\boxed{Z_{R} = R} \quad \quad \boxed{Z_{C} = X_{C} = \mathrm{Im}\left( -\frac{j}{wC} \right) = \frac{1}{2\pi fC}}\quad\quad \boxed{Z_{L} = X_{L} = \mathrm{Im}(jwL) = 2\pi fL}$$
## Impedance types
**Actual or Complex Z**: Measured $Z$ at a set frequency
**Nominal**: Approximated designed impedance (average)
**Z_DC**: Impedance at 0Hz
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=40&rect=19,10,719,219|AES_T5 - Audio Transmission and Impedance Matchin, p.40]]

## Impedance Matching vs Bridging 
```ad-info
For some notation on this part, given a voltage divider setup
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=42&rect=46,24,710,393|AES_T5 - Audio Transmission and Impedance Matchin, p.42]]
	We take the added resistance as the load resistance $R_L$ (usually as output)
```
Both phenomena are based on the voltage divider circuit (2 resistors)
### Impedance Bridging (Voltage bridging)
Impedance bridging means connecting a source to a load whose input impedance is **much higher** than the source's output impedance, so that almost all of the source's voltage reaches the load.
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=43&rect=52,1,682,427|AES_T5 - Audio Transmission and Impedance Matchin, p.43]]
	Maximum **voltage** transfer with lowest insertion loss ($V_{out}\gg V_{in}$)

Used in modern systems
## Impedance Matching (Power Bridging)
$Z_{L} =Z_{S}, DF = \frac{Z_{L}}{Z_{S}} = 1$
- Maximum **power** transfer ($P$ is maximum when $R_{l}$ is small while the circuit is balanced, thus $Z_{L} = Z_{S})$
- 6dB insertion loss (half voltage at each resistor)

Used in vintage systems

```ad-info
#### Insertion Loss vs Signal Loss
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=46&rect=70,21,706,277|AES_T5 - Audio Transmission and Impedance Matchin, p.46]]
$IL = -SL$, but Signal Loss is used to estimate gain factors
```
![[T5 - Audio Transmission and Impedance Matching-1797509639891.webp]]
## Impedance in the signal path
![[AES_T5 - Audio Transmission and Impedance Matchin.pdf#page=49&rect=14,51,712,426|AES_T5 - Audio Transmission and Impedance Matchin, p.49]]
CHECK FULL EXERCISE ABOUT THIS HERE https://drive.google.com/file/d/1T8F7swNcu2vlUHL-mqX9W8d285lxebXx/view

```ad-important
The load impedance between equipment is the input impedance of the next component.$Z_S$ on the other hand, is the output impedance of the previous component.
THIS IS WHY ON THE GRAPH ABOVE, THE OUTPUT IMPEDANCE IS ALWAYS SMALLER THAN THE INPUT IMPEDACE OF THE NEXT COMPONENT, for impedance bridging, to maximize voltage transfer
```
# Impedance in Headphones 
Since the headphones are the output, we see that it's a clear case of bridging, were we want to maximize the power within the device's limits. In this case, the decrease in $V$ is small given the impedance bridging setup, and $P$ increases as $R_{L}$ decreases. *The lower the impedance the higher the volume*

**Broadcast**:
- High $Z$ between 1.5 $\Omega$ and $2k\Omega$
**Professional**:
- Range from $150\Omega$ to $600\Omega$
**Portable**
- Low $8-32 \Omega$
- Intended to use with portable CD players (THAT'S WHY THEY'RE SO LOUD)
- Supply voltage of the amps is limited due to batteries, and the higher the power, the smaller the resistor.
