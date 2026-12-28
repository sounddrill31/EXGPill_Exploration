# EXGPill_Exploration
Loosely structured notes on the Upside Down Labs EXG Pill

This follows the default config, with no resistor values changed from my end, 

This also attempts to follow the OPA4323 variant as much as possible, with the goal of getting single-channel EEG reads.

# Variants

## TL084PW Version

![EXG Pill with TL084PW](./assets/EXG_TL084PW.png)

Notes:
- JFET based and not rail to rail. 
- VS = (VCC+) – (VCC–) = 4.5 V to 40 V (±2.25 V to ±20 V) at TA = 25°C
    - Let's take supply as 4.5V as minimum (4.98 to 5V to match microcontroller's capabilities) 
- Common Mode Voltage Range is Vcc<sub>-</sub>-1.5 to Vcc<sub>+</sub>   
    - if we supply 3.3V, ignoring the supply requirements, we get 1.5V to 3.3V which is not enough range. 
- Upside Down Labs' official suggestion is to make it compatible with 3.3V as well using a voltage divider(https://docs.upsidedownlabs.tech/hardware/bioamp/bioamp-exg-pill/index.html#what-makes-it-different) but when testing this, we found that it either introduced too much noise or worse, lost a lot of data because of ADC scaling(0 to 5V to 0 to 2.5V), losing a lot of important features.

## OPA4323 Version

![EXG Pill with OPA4323](./assets/EXG_OPA4323.png)

Notes:
- CMOS based, and unlike the TL084PW variant, it's a rail to rail Op-Amp. 
- VS = (VCC+) – (VCC–) = 0 to 7 V with recommended Vs = 1.7 to 5.5V. 
    - Let's take supply as 3.3V as minimum (3.28 to 3.3V to match microcontroller's capabilities) 
- if we supply 3.3V, we get a value between 0 to 3.3V which can be matched to fit within the ESP32's ADC linear range(150–2450 mV at 11Db attenuation)
- I am unable to find a public mention of this variant anywhere. 

# Subsections

## 11x Gain Instrumentation Amplifier

![Instrumentation Amplifier](./assets/11xINA_1.png)

![Input Filter](./assets/11xINA_1.png)


With optional gain resistor $R_6$ unpopulated ($R_6 = \infty$) and matched resistor ratios $\frac{R_{10}}{R_7} = \frac{R_5}{R_2} = \frac{220\text{ k}\Omega}{22\text{ k}\Omega} = 10$:

$$G_{\text{INA}} = 1 + \frac{R_{10}}{R_7} + \frac{2 R_{10}}{R_6} = 1 + \frac{220\text{ k}\Omega}{22\text{ k}\Omega} + 0 = 11\text{ V/V} \quad (20.83\text{ dB})$$


## Band Pass Filter

![Band Pass Filter](./assets/BPF_1.png)

![Band Pass Filter extra config](./assets/BPF_2.png)

With `JP1` open and optional rear pads $C_5$ and $R_{12}$ unpopulated:

* **Effective feedback resistance:** $R_f = R_3 = 1\text{ M}\Omega$
* **Effective feedback capacitance:** $C_f = C_2 = 1\text{ nF}$
* **Input series network:** $R_1 = 1\text{ k}\Omega$, $C_1 = 47\ \mu\text{F}$

#### Transfer Function
$$H_{\text{BPF}}(s) = -\frac{s R_f C_1}{(1 + s R_1 C_1)(1 + s R_f C_f)}$$

#### High-Pass Cutoff ($f_{\text{HP}}$)
$$f_{\text{HP}} = \frac{1}{2\pi R_1 C_1} = \frac{1}{2\pi (1\text{ k}\Omega)(47\ \mu\text{F})} \approx 3.39\text{ Hz}$$

#### Low-Pass Cutoff ($f_{\text{LP}}$)
$$f_{\text{LP}} = \frac{1}{2\pi R_f C_f} = \frac{1}{2\pi (1\text{ M}\Omega)(1\text{ nF})} \approx 159.15\text{ Hz}$$

#### Band-Pass Stage & Total Midband Gain
$$|G_{\text{BPF}}| = \frac{R_f}{R_1} = \frac{1\text{ M}\Omega}{1\text{ k}\Omega} = 1{,}000\text{ V/V} \quad (60.00\text{ dB})$$

$$|G_{\text{total}}| = G_{\text{INA}} \cdot |G_{\text{BPF}}| = 11 \times 1{,}000 = 11{,}000\text{ V/V} \quad (80.83\text{ dB})$$

*(Note: Closing `JP1` places $R_4 = 220\text{ k}\Omega$ in parallel with $R_3$, giving $R_f = R_3 \parallel R_4 \approx 180.33\text{ k}\Omega$, shifting $f_{\text{LP}}$ to $882.6\text{ Hz}$ and reducing $|G_{\text{total}}|$ to $\approx 1{,}984\text{ V/V}$.)*

## Reference and Right Leg Drive

![DRL and Buffer](./assets/DRLandBuffer.png)

$$V_{\text{ampRef}} = V_{\text{CC}} \cdot \frac{R_9}{R_8 + R_9} = V_{\text{CC}} \cdot \frac{1\text{ M}\Omega}{1\text{ M}\Omega + 1\text{ M}\Omega} = \frac{V_{\text{CC}}}{2}$$

$$f_{c,\text{ref}} = \frac{1}{2\pi (R_8 \parallel R_9) C_3} = \frac{1}{2\pi (500\text{ k}\Omega)(10\ \mu\text{F})} \approx 0.032\text{ Hz} \quad (\tau = 5.0\text{ s})$$

This is mostly used to cancel out common mode noise(the most prominent being 50/60Hz mains hum) and helps biopotentials swing cleanly from 0V to VCC on the output side, since we cannot give out negative voltages.  

# Resources Used
- Schematics for EXG Pill: https://github.com/upsidedownlabs/BioAmp-EXG-Pill
- Datasheet for TL084 OpAmp: https://www.ti.com/lit/ds/symlink/tl084h.pdf
- Datasheet for OPA4323 OpAmp: https://www.ti.com/lit/ds/symlink/opa4323.pdf

# LLM Disclosure

While LLMs have been directly used for LaTeX syntax and formatting, I've cross-checked the calculations. 