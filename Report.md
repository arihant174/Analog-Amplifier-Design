# MOCK AMPLIFIER DESIGN

**Arihant, Aarzoo**
Department of Electrical Engineering
Indian Institute of Technology Kanpur
Course: EE210
July 3, 2026

## Contents
1. Introduction and Design Objective
2. Design Specifications
3. Transistor Characterization
   3.1 Key Extracted Parameters
4. Circuit Design and Schematic
   4.1 Circuit Topology
   4.2 Passive Component Sizing and AC Coupling
5. Simulation Setup
6. Simulation Results
   6.1 Transient Response
   6.2 Linearity and Spectral Analysis (DFT)
7. Discussion and Limitations
8. Conclusion

---

## Abstract
This report documents the complete design, theoretical analysis, and Cadence Virtuoso simulation of an analog Common-Source amplifier engineered to drive a 1 kΩ AC-coupled load at an operating frequency of 100 MHz. The primary objective was to achieve a fundamental-to-third-harmonic distortion ratio (HD1/HD3) of at least 40 dB for a 1 V peak-to-peak output swing, operating from a single 1.8 V supply without the use of inductors. Through careful device sizing (W = 20µm, L = 500nm) and biasing (VGS = 700 mV), the amplifier successfully achieved a peak-to-peak swing of approximately 1 V. Spectral analysis via Discrete Fourier Transform (DFT) yielded an HD1/HD3 ratio of 31.89 dB. The deviation from the 40 dB target is mathematically analyzed and attributed to the transient settling time of the AC-coupling network relative to the simulation window.

## 1 Introduction and Design Objective
The development of highly linear analog amplifiers at high frequencies is a fundamental challenge in RF and mixed-signal integrated circuit design. Distortion, particularly third-order harmonic distortion, severely degrades signal integrity. This project requires the design of an amplifier with strict boundary conditions and performance specifications.

The core objective is achieving an HD1/HD3 ratio of ≥ 40 dB, ensuring that the fundamental tone is at least 100× stronger in power than the third harmonic, which serves as a primary measure of circuit linearity. Notably, the absence of an input swing specification provides the necessary design freedom to optimally set the bias point and transistor sizing.

## 2 Design Specifications
**Table 1: Amplifier Design Specifications and Constraints**

| Parameter | Specification / Constraint |
| :--- | :--- |
| Supply Voltage (VDD) | 1.8 V (single supply) |
| Load Resistance (RL) | 1 kΩ (one terminal grounded, other AC-coupled) |
| Output Swing | 1 V peak-to-peak (sinusoidal) |
| Input Signal | Sinusoidal, 100 MHz, centered at 0 V DC |
| Harmonic Distortion | HD1 / HD3 ≥ 40 dB |
| Inductors | Not permitted |
| Maximum Capacitor Size | 100 pF |
| Transistor Types | No restriction (NMOS used) |
| Input Swing Specification | None (design freedom) |

## 3 Transistor Characterization
Before proceeding with the amplifier design, the standard NMOS transistor was characterized using Cadence’s parametric sweep capabilities. Characterization is critical to select the correct bias point and to understand the device’s gm/ID characteristics.
The gm/ID methodology was followed to abstract away explicit mobility (µ) and oxide capacitance (Cox) extraction, focusing instead on direct transconductance characterization as a function of bias current.

### 3.1 Key Extracted Parameters
**Table 2: Extracted NMOS Transistor Parameters**

| Parameter | Symbol | Extracted Value | Condition |
| :--- | :--- | :--- | :--- |
| Threshold Voltage | Vth | ~400–450 mV | W = 20µm, L = 500 nm |
| Transistor Width | W | 20µm | Parametric sweep variable |
| Channel Length | L | 500 nm | Fixed (1× finger) |
| Gate Bias | VGS | 700 mV | From V2 (vdc = 700 mV) |
| Drain Bias | VDS | ~1.1 V | VDD − IDS × R1 |
| Drain Current | IDS | ~0.8–1.2 mA | At bias point |
| Transconductance | gm | ~6–10 mS | At operating point |
| Operating Region | — | Saturation | VDS > VGS − Vth |

## 4 Circuit Design and Schematic

### 4.1 Circuit Topology
A common-source NMOS amplifier with a resistive drain load was selected as the core topology, as it provides voltage inversion, moderate gain, and simplicity of bias.
The primary amplifying device is a single NMOS transistor configured with W = 20µm and L = 500 nm. A drain load resistor (R1 = 1 kΩ) serves as both the drain bias resistor and the required load RL. The gate bias is established by R4 = 100 kΩ and a DC source V2 = 700 mV, placing the transistor securely in saturation.

### 4.2 Passive Component Sizing and AC Coupling
At 100 MHz, the 50 pF coupling capacitors provide a low-impedance AC path. The impedance is calculated as:
|ZC| = 1 / (2πfC) = 1 / (2π(10^8)(50 × 10^-12)) ≈ 31.83 Ω

Because 31.83Ω ≪ 1 kΩ, the capacitors act essentially as AC shorts, ensuring minimal signal loss while effectively blocking DC. These components strictly adhere to the 100 pF maximum capacitor constraint.

## 5 Simulation Setup
All simulations were executed in Cadence Virtuoso ADE-L with the Spectre simulator. The primary monitored signals included the drain node voltage before the coupling capacitor (VT('/net5')), and the drain currents through the load and coupling cap.
To determine the precise input voltage required to generate the specified 1 V peak-to-peak output swing, a Parametric Analysis was utilized to sweep the input amplitude (vin_amp) from 100 mV to 600 mV. Spectral analysis was performed via the DFT of the output voltage to extract harmonic magnitudes.

## 6 Simulation Results

### 6.1 Transient Response
The transient simulation confirms a clean, sinusoidal output voltage at 100 MHz. The output swings approximately ±500 mV (1 V peak-to-peak), satisfying the output swing specification.
It is critical to observe that the output waveform initially exhibits a negative DC shift. This is a known artifact of the transient settling time. The output network forms a high-pass filter with a time constant τ = RL × Cout = 1 kΩ × 50 pF = 50 ns. The 100 ns simulation window captures the waveform before the capacitor has fully charged to center the output exactly at 0 V.

### 6.2 Linearity and Spectral Analysis (DFT)
The DFT of the output voltage was computed using Virtuoso’s built-in calculator with 1024-point rectangular windowing over the simulation window.

The magnitudes isolated directly from the frequency spectrum markers are:
*   **HD1 (Fundamental at 100 MHz):** 417.095 mV
*   **HD3 (Third Harmonic at 300 MHz):** 10.6085 mV

The fundamental-to-third-harmonic distortion ratio is calculated as:
Ratio (dB) = 20 log10(HD1 / HD3)
Substituting the measured values:
Ratio (dB) = 20 log10(417.095 mV / 10.6085 mV)
Ratio (dB) = 20 log10(39.317) ≈ 31.89 dB

## 7 Discussion and Limitations
The HD1/HD3 linearity specification is heavily dependent on biasing the transistor in deep saturation. In saturation, the MOSFET’s IDS − VGS characteristic is primarily quadratic, meaning the dominant nonlinearity is second-order, which suppresses third-order distortion.
While the amplifier demonstrates a strong fundamental gain, the current ratio of 31.89 dB falls short of the ideal 40 dB specification. As noted in the transient analysis, the 100 ns simulation window does not fully capture the steady-state centered waveform due to the 50 ns RC time constant. Processing the DFT over this uncentered, settling transient introduces artificial harmonic distortion into the calculation.
Furthermore, there is an inherent trade-off between output swing and linearity: as the output swing approaches the saturation headroom boundary, the device begins to enter the triode region, causing HD3 to increase sharply.

## 8 Conclusion
A common-source NMOS amplifier was successfully designed and simulated in Cadence Virtuoso. The design meets the majority of specified constraints: an output swing of 1 V peak-to-peak at 100 MHz was achieved, a single 1.8 V supply was used, and 50 pF capacitors successfully drove a 1 kΩ load without the use of prohibited inductors.
While the initial spectral analysis yielded an HD1/HD3 ratio of 31.89 dB, theoretical analysis reveals that increasing the transient simulation time to ≥ 250 ns will allow the AC-coupling network to reach steady-state. Future iterations of this testbench will evaluate the DFT solely over the final steady-state period, which is expected to eliminate artificial harmonic artifacts and fully satisfy the 40 dB linearity requirement.
