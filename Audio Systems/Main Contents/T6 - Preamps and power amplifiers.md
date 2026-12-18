**Why do we need amplifiers**
The necessity for amplification becomes apparent when a dynamic microphone is connected directly to a loudspeaker.
- The microphone generates voltages of 10 mV and has an internal impedance of 200Ω.
- The loudspeaker would have an impedance of 4-16Ω and an efficiency of 10%.
- The electrical power delivered to the loudspeaker would be 1.8·10-8 W while the acoustical output would only be 1.8·10-9 W

To define an amplifier, we use:
- **Nature of the active elements involved** (vacuum tube, bipolar transistor, ...)
- **Main magnitude** (voltage, current, transconductance, ...)
- **Functional response** (input - output comparison)
- **Terminal connections** (balanced or not)
# Audio Amplifiers
## Gain
Ability for the amplifier to increase the amplitude of a signal from the input to the output 
$$\text{{\color{ORANGE}Voltage Ratio (RMS)} and {\color{LIGHTGREEN}Power Ratio (W)}}$$
```ad-info
For dB addition, it's safe to add gain in dB to the digital units directly, as gain is usually a digital measure, and it's meant to be added on top of existing dB units
$$A_V = \frac{V_{out}}{V_{in}} = 10^\frac{dB}{20}$$
$$A_P = \frac{P_{out}}{P_{in}} = 10^\frac{dB}{10}$$
```

Of course, 
	**Unity gain** $\to$ $V_{out} = V_{in}$ 
	**Damping (attenuation)** $\to V_{out} < V_{in}$ or $A_{V} \text{ or } A_{P} < 1$
	**Boosting (Amplification)** $\to V_{out} > V_{in}$ or $A_{V} \text{ or } A_{P}> 1$

There isn't a single formula for *amplification factor*, we express it in terms of voltage factor, power factor and GAIN:

Gain is usually defined on a logarithmic (dB) scale, **AND NEVER NEEDS A SUFIX (not dBv, not dBm ...)**. 
$$G_{V} = 20\log_{10}\left(  \frac{V_{out}}{V_{in}} \right)$$
$$G_{P} = 10\log_{10}\left( \frac{P_{out}}{P_{in}} \right)$$
(no units as the ratio removes the $V$ units)

## Amplifier Classes
These classes are defined by the quiescent DC Operating Point (**Q-point**) of an amplifier, in other words, the conduction angle and the efficiency
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=10&rect=136,32,595,309|AES T6 - Preamps and Power Amplifiers [2026-27], p.10]]
	See that conduction angle reduces and efficiency increases
We distinguish:
- Controlled Conduction Angle Amplifiers
	- A usually used as microphone amplifiers
- Switching amplifiers (using digital circuits and Pulse Width Modulation) - Classes D, E, F, G, S, ...
	- D usually used a power amplifiers

### Class A
Most common amplifier for **preamps**, it uses a single output switching transistor, and it's considered the *best for linearity, high gain and low distortion levels*
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=12&rect=86,32,622,277|AES T6 - Preamps and Power Amplifiers [2026-27], p.12]]
```ad-danger
title: Disadvantages
Never turns OFF, and being biased around the Q point consumes even more power
```

### Class B
It solves the efficiency and heating issues of class A, and uses 2 transistors for each half of the waveform (**push-pull type arrangement**)
- Each transistor device only amplifies half the output
- DC power is small, so more efficient. It's like at DC, the circuit can't decide to which transistor to assign the voltage, therefore, no transistors are in use and WE CAN TURN IT OFF (even if signal is on with 0 Hz)
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=13&rect=85,31,621,282|AES T6 - Preamps and Power Amplifiers [2026-27], p.13]]
```ad-danger
title: Disadvantages
Can create distortion at the zero crossing point (crossover distortion), caused by this "can't decice" part on which no transistor is assigned to the signal at that frequency and level
```

### Class AB
Combination of A and B amplifiers, and the most used in *power amplifier design*. 
Both transistors can work at the same time, thus removing crossover distortion of class B, and has the linearity of A and the efficiency of B
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=14&rect=92,30,628,278|AES T6 - Preamps and Power Amplifiers [2026-27], p.14]]
	It's not the signal being cutoff, **this is just indicating that one transistor, also includes part of the other transistor, so that in these shared range no distortion can occur as in B**
	The power issue of A is reduced as now, only part of the DC signal can be amplified due to the cutoff (as in B)

### Crossover Distortion
**Class A**: Small crossover distortion
**Class B**: Large amounts of Crossover Distortion
**Class AB Amplifiers**: Some distortion if Biasing is set too low
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=15&rect=4,48,723,345|AES T6 - Preamps and Power Amplifiers [2026-27], p.15]]

## Amplifier Distortions
Due to incorrect biasing, input signal too large and lack of linearity
### Incorrect Biasing
Incorrect shifting of the signal vertically, can lead to clipping
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=17&rect=11,249,720,430|AES T6 - Preamps and Power Amplifiers [2026-27], p.17]]
### Clipping
Amplified or input signal too loud, can lead to clipping
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=17&rect=11,249,720,430|AES T6 - Preamps and Power Amplifiers [2026-27], p.17]]
### Phase Distortion due to delay
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=18&rect=44,246,672,457|AES T6 - Preamps and Power Amplifiers [2026-27], p.18]]
### Frequency distortion due to Harmonics
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=18&rect=42,23,684,216|AES T6 - Preamps and Power Amplifiers [2026-27], p.18]]

## Operational Amplifiers
Made to accomplish addition, subtraction, integration and differentiation. Due to this, they're essential in analog circuits for **power supply regulation, current amplifications, active filters, ...**

They're essentially dc-coupled voltage amplifiers with high gain, wide bandwidth, high input impedance, low output impedance
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=20&rect=4,21,711,463|AES T6 - Preamps and Power Amplifiers [2026-27], p.20]]
## Preamps vs Power Amplifiers
Both have *input* and *output* amplification
**For preamps:**
- It boosts mic / instrument (input) output signal to the line level ($\mu V\to mV$) using the **gain** formula
- Enriches and shapes the sound, and relies on **voltage** input-output amplification ($A_{V}$ will usually be used for preamps)

**For power amps:**
- Boosts signal even more, directed to loudspeakers
- Relies on **power** input-output amplification ($A_{P}$)
- Converts from *line level to power level*
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=21&rect=160,80,572,171|AES T6 - Preamps and Power Amplifiers [2026-27], p.21]]

# Microphone (Pre)Amplifiers
*Their purpose is to simply recover as much of the available microphone output as possible*

Since microphones output really low levels, we need a voltage gain of around 1000 V (60 dB) to reach **standard line levels (1.23 V)**
For that, we use a *PREAMP*

```ad-info
They're available as stand-alone devices or as part of a mixing console (or audio interface, as the knob)
```

Not only the output is really low, but it's affected by the **signal loss** ([[T5 - Audio Transmission and Impedance Matching#Impedance Matching vs Bridging]])

Microphone preamps are characterized **by the audio transformers they use**
- All of them have limitations such as limited bandwidth, high signal and phase distortion and mediocre transient responses
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=24&rect=79,34,657,210|AES T6 - Preamps and Power Amplifiers [2026-27], p.24]]
	Notice the impedance bridging, sending a lot more volts at the output ($Z_{L}$)

## Gain
As stated before, maximum gain can go up to $60 -80dB$, while as minimum, gain should be around $0-12dB$
Some microphones are highly sensitive though, *so an input attenuator / pad* might be needed before the preamp (might avoid overload if level is already high)

The preamp's input impedance can alter the mic's response
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=25&rect=106,16,640,259|AES T6 - Preamps and Power Amplifiers [2026-27], p.25]]
	Note that the impedance changes along the frequency, thus changing the voltage in the impedance bridge between the mic and preamp

A switch with the settings `Hiz`and `Loz`is often offered, and it changes the impedance of the preamp to a different graph

## Noise
The random motion of electrons inside the conductor creates a voltage called *thermal noise / white noise / Johnson noise*

We aim to minimize the SNR at the output of the preamp
- Equivalent Input Noise (EIN) (only preamp)
- Johnson noise (only microphone)
- Importance of Impedance Matching to maximize the SNR

### Bandwidth and phase distortion
Given that waveform fidelity is essential, we must avoid both **phase distortion**:
- Low frequency phase distortions: Muddy bass
- High frequency phase distortions: harshness or mid range smear

### Common Mode Rejection (CMRR), Phantom power, RF immunity
CMRR is rarely an issue because of how small the common impedances are in dynamic microphones.
- It depends on impedance balance though

```ad-caution
WITH PHANTOM POWER, HIGH CMRR CAN BE DIFFICULT TO ACHIEVE
- Since phantom power is fed to pins 2 and 3, which are supposed to carry complementary signals, the addition of an extra voltage to the signal can introduce imbalance between the two legs if the feed resistors are not perfectly matched, which reduces common-mode rejection and lets interference through as if it were signal.
```

RF Interference (unwanted radio frequency) is also a huge problem, as the amplifier is not able to fully remove it and thus, it gets demodulated 


## Soundcard
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=30&rect=17,74,710,427|AES T6 - Preamps and Power Amplifiers [2026-27], p.30]]
	**PREAMP GOES BEFORE $A/D$ CONVERTER**

## dBFS Conversions
- Voltage to $dBFS$ conversion requires a maximum input voltage of a digital system ($V_{MAX_{IN}}$)
- $dBfs$ to voltage conversion requires a maximum output voltage of a digital system

**Between conversions, only the reference voltage changes**
$$\boxed{dBFS = 20\log\left( \frac{V_{IN}}{V_{MAX_{IN}}} \right)}$$
$$\boxed{V_{OUT}= V_{MAX_{OUT}}·10^{dBFS/20}}$$

```ad-example
With a setup that uses focusrite, we can simply take the maximum input and outputs of the interface
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=32&rect=8,60,707,475|AES T6 - Preamps and Power Amplifiers [2026-27], p.32]]
```
# Power Amplifiers
Power gain is given as a function of the impedance of the load (impedance bridging)
- Part of it dissipated as heat and the rest into speaker kinetics

## Specifications
- Voltage gain and power delivery
- Sensitivity and maximum input value
- Frequency response
- Power bandwidth and maximum power 
- Slew rate (transient response)
- Distortion (THD+N, IMD)
- Damping factor (Ratio between impedance of the loudspeaker and the amp output)

## Voltage Gain and power delivery
Amplifiers usually designed for constant voltage gain, and the power depends on the  load impedance of the loud speaker (the other impedance is the input, set by the power amp output)

Given that the amplification depends on the impedances, instead of changing the resistances, **we can simply change the input**
$$A_{V} = \frac{V_{out}}{V_{in}}$$
- Decrease $V_{in}$ to increase gain
- Increase $V_{in}$ to decrease gain

## Sensitivity
**Input sensitivity tells you how much input voltage an amplifier needs to produce its rated output power.**
- If the input signal is below the sensitivity, the amplifier won't reach the rated power level
- Not usually involved in calculations, though they could ask about nominal power level only given the input and the sensitivity

```ad-example
For example, suppose:

- Rated amplifier power = 800 W
    
- Input sensitivity = +8 dBu
    
- Actual input signal = +4 dBu
    
- Amplifier gain is fixed.
    

The input signal is 4 dB below sensitivity. Therefore, assuming linear operation:
$\frac{P_{out}}{}$
$P_{\text{out}}=800\times10^{-4/10}$ 

$\boxed{P_{\text{out}}\approx318.5\,W}$ 
```

Maximum input voltage indicates the maximum allowed RMS voltage at the input and corresponds with the lowest gain value of the input potentiometer
In other words, *how much voltage the amplifier can accept at its input without exceeding its input limits*.

```ad-example
If $V_{in} > V_{MAX_IN}$ (Maximum input level)
- Amplifier might be overloaded $\to$ CLIPPING
- Harmonic Distortion apears
- Tweeter overheating
```

## Frequency response 
It extends pasts the human hearing boundaries to ensure boundary artifacts can't be heard (**flat response and linearity around the audible zone**)
- High frequency extension: Reduction of slew induced distortion (SID)
- Low frequency extension: Reduction of DC distortion (blocking capacitors)

## Power bandwidth
Power bandwidth is the frequency range for which the amplifier can maintain a power of at least HALF of the maximum output power (i.e., up to a frequency of at least -3dB of the maximum Vrms).
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=41&rect=76,19,670,238|AES T6 - Preamps and Power Amplifiers [2026-27], p.41]]

## Rated output power
Refers to the maximum continuous power a loudspeaker can delivered
- Usually measured with a sinewave, at the onset of clipping

Aproximately, it must be:
- Twice the continuous power value of the loudspeaker, to ensure headroom and avoid clipping
- Equal to the program or RMS power value of the loudspeaker to which it is connected
- Half the peak power value of the loudspeaker to which it is connected, to protect the tweeter for transient damaging

## Slew rate (Transient response)
Measures how well the amplifier responds to sudden peaks
$$SR = 2\pi f·V_{peak}·10^{-6} (V/\mu s)$$

A reduced slew rate (often the same as a bad or slow transient response) might create **slew induced distortion**, and it can lead to TRANSIENT INTERMODULATION DISTORTION (**TID**)

## Harmonic Distortion
Undesired distortions produced by **amplifier's non linearity**
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=45&rect=19,13,687,197|AES T6 - Preamps and Power Amplifiers [2026-27], p.45]]

## Intermodulation distortion
Arising from the undesired sound of frequency components that create **partial harmonics, which are more physically annoying**
![[AES T6 - Preamps and Power Amplifiers [2026-27].pdf#page=46&rect=64,36,666,229|AES T6 - Preamps and Power Amplifiers [2026-27], p.46]]
## Damping factor 
Being *the ratio between loudspeaker load impedance and output (amp) impedance $\frac{Z_{speaker}}{Z_{input}}$*, **it measures the capacity of the amplifier to control and attenuate the movement of the loudspeaker in the mechanical resonance zone**
$$DF = \frac{Z_{load_{speaker}}}{Z_{amp_{out}}} = \frac{Z_{L}}{Z_{S}}$$

Taking cable resistance into account:
$$DF = \frac{Z_{Load}}{Z_{S}+(R_{W}·2)}$$
	$Z_{load}$: Speaker's input impedance (no output impedance since circuit finishes)
	$Z_{S}$: Impedance at amplifier output (usually $< 1\Omega$)
	$R_{W}$: Cable impedance (thick section)