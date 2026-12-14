 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=220&color=0:071A2F,50:075985,100:06B6D4&text=6-BIT%20ADC&fontColor=FFFFFF&fontSize=65&fontAlignY=45&desc=COUNTER-TYPE%20ANALOG-TO-DIGITAL%20CONVERTER&descAlignY=65&descSize=15" width="100%" />

# 6-Bit Counter-Type Analog-to-Digital Converter

### From Analog Voltage to Digital Intelligence

A digital electronics laboratory project featuring circuit design, simulation, and physical breadboard implementation of a 6-bit counter-type ADC.

<p>
<img src="https://img.shields.io/badge/Project-Digital_Electronics-0B7285?style=for-the-badge" />
<img src="https://img.shields.io/badge/Resolution-6--Bit-2563EB?style=for-the-badge" />
<img src="https://img.shields.io/badge/Simulation-NI_Multisim-7C3AED?style=for-the-badge" />
</p>

**Course:** ECE 2104 — Digital Electronics and Logic Circuits Laboratory  
**Institution:** Khulna University of Engineering & Technology (KUET)  
**Academic Level:** 2nd Year, 1st Semester | **Group:** B-15

</div>

---

## 01 | Project Showcase

### Counter and R-2R Ladder Architecture

<div align="center">
<img src="images/counter-and-ladder-schematic.png" width="95%" />
<p><em>Counter and R-2R ladder circuit architecture.</em></p>
</div>

### Physical Hardware Implementation

<div align="center">
<img src="images/breadboard-prototype-photo.jpg" width="85%" />
<p><em>Physical breadboard implementation of the ADC project.</em></p>
</div>

---

## 02 | Project Overview

This project demonstrates a **6-bit Counter-Type Analog-to-Digital Converter (ADC)** using a digital-ramp conversion architecture.

The circuit generates a binary count using cascaded counters. An R-2R ladder DAC converts the digital count into a corresponding staircase voltage. A comparator monitors the relationship between the analog input and the DAC output, while clock-control logic stops the counting process when the conversion threshold is reached.

The resulting 6-bit digital value is displayed using LEDs.

### Key Specifications

| Parameter | Design Specification |
|---|---|
| ADC Architecture | Counter-Type / Digital-Ramp |
| Resolution | 6 Bits |
| Number of Digital Codes | 64 |
| Nominal Input Range | 0–8 V |
| Ideal Resolution | 0.125 V/LSB |
| Counter IC | Cascaded 74193 |
| DAC Architecture | R-2R Ladder |
| Comparator | LM393 |
| Clock Control | 7408 AND Gate |
| Simulation Platform | NI Multisim |

---

## 03 | System Architecture

The ADC consists of several functional stages working together to perform analog-to-digital conversion.

| Functional Block | Purpose |
|---|---|
| Clock Source | Generates clock pulses for the counter |
| Counter Stage | Produces the 6-bit binary count |
| R-2R Ladder DAC | Converts digital count into analog voltage |
| Op-Amp Buffer | Buffers the DAC output |
| Comparator | Compares the input voltage with the DAC output |
| Clock Control | Controls the counter clock |
| LED Display | Displays the resulting binary output |

### Conversion Sequence

1. The counter begins counting from its initial state.
2. The R-2R ladder generates a corresponding staircase voltage.
3. The buffer supplies the DAC voltage to the comparison stage.
4. The comparator compares the analog input and DAC output.
5. Clock-control logic stops further counting when the threshold is reached.
6. The retained binary count is displayed through six LEDs.

---

## 04 | Design Calculations

### Number of Digital Levels

For an \(n\)-bit ADC:

\[
N=2^n
\]

For a 6-bit converter:

\[
N=2^6=64
\]

Therefore, the ADC can represent **64 distinct digital codes**.

### Voltage Resolution

The nominal voltage resolution is:

\[
V_{LSB}=\frac{V_{FSR}}{2^n}
\]

\[
V_{LSB}=\frac{8}{64}
=\boxed{0.125\text{ V}}
\]

### Maximum Representable Voltage

The highest 6-bit binary code is:

\[
111111_2=63_{10}
\]

Therefore:

\[
V_{max}=63\times0.125
\]

\[
\boxed{V_{max}=7.875\text{ V}}
\]

### Ideal Quantization Error

\[
e_{q(max)}=\pm\frac{V_{LSB}}{2}
\]

\[
\boxed{e_{q(max)}=\pm0.0625\text{ V}}
\]

---

## 05 | Reported Simulation Results

The following measurements are transcribed from the revised laboratory report.

| Input (V) | Measured ADC Voltage (V) | Absolute Error (V) | Percentage Error |
|---:|---:|---:|---:|
| 4.0 | 4.25 | 0.25 | 6.25% |
| 5.0 | 5.25 | 0.25 | 5.00% |
| 6.0 | 6.125 | 0.125 | 2.08% |
| 7.0 | 7.125 | 0.125 | 1.79% |
| 7.5 | 7.75 | 0.25 | 3.33% |

### Reported Average Errors

- **Mean Absolute Error:** 0.200 V
- **Mean Percentage Error:** Approximately 3.69%

The report discusses comparator offset and propagation delay, amplifier behaviour, and resistor mismatch as possible sources of measurement deviation. These explanations were not independently isolated through separate measurements.

---

## 06 | Hardware and Software

### Hardware Components

- 74193 synchronous counters
- R-2R resistor network (10 kΩ and 20 kΩ)
- LM393 comparator
- Operational amplifier (as specified in the laboratory design)
- 7408 AND gate
- LEDs and supporting circuit components

### Software

- NI Multisim for circuit design and simulation

The project also includes a physical breadboard implementation. The project owner reports successful conversion of input voltages into displayed binary outputs.

---

## 07 | Learning Outcomes

Through this project, the following concepts were explored:

- Working principle of counter-type ADCs
- Digital counting using cascaded counters
- Digital-to-analog conversion using an R-2R ladder
- Comparator operation and voltage comparison
- Clock gating and digital control logic
- ADC resolution and quantization error
- Circuit simulation and physical implementation
- Practical differences between theoretical and measured results

---

## 08 | Limitations and Future Improvements

### Current Limitations

- Six-bit resolution provides a relatively coarse voltage step.
- R-2R ladder accuracy depends on resistor matching.
- Comparator offset and propagation delay can affect conversion.
- Counter-type ADC conversion time increases with the input level.
- Physical hardware can be affected by noise, wiring, and component tolerances.

### Possible Improvements

- Use precision-matched resistors.
- Select a comparator with lower input offset.
- Improve clock-rate optimization.
- Improve analog and digital supply arrangements.
- Explore a successive-approximation ADC architecture for faster conversion.

---

## 09 | Repository Structure

```text
6-bit-counter-type-adc/
│
├── README.md
├── .gitignore
│
├── images/
│   ├── counter-and-ladder-schematic.png
│   ├── breadboard-prototype-photo.jpg
│   └── full-circuit-diagram-report-page-6.png
│
├── data/
│   └── simulation-results.csv
│
├── docs/
│   └── PROJECT_OVERVIEW.md
│
└── report/
    └── ADC_Lab_Report_B-15_Revised.pdf
```

---

## 10 | Project Documentation

For additional technical details, refer to:

- **Laboratory Report:** `report/ADC_Lab_Report_B-15_Revised.pdf`
- **Project Overview:** `docs/PROJECT_OVERVIEW.md`
- **Simulation Data:** `data/simulation-results.csv`

The complete circuit figure is available in the `images/` directory. It is retained as a project file but is not displayed in the showcase above.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=100&color=0:071A2F,100:075985&section=footer&text=ENGINEERING%20%7C%20DESIGN%20%7C%20IMPLEMENTATION&fontColor=FFFFFF&fontSize=17" width="100%" />

**6-Bit Counter-Type Analog-to-Digital Converter**

*ECE 2104 — Digital Electronics and Logic Circuits Laboratory*

**Khulna University of Engineering & Technology**

</div>