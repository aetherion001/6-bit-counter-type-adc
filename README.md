  ## Project Gallery

### Complete Circuit Diagram

![Complete ADC circuit](images/full-circuit-diagram-report-page-6.png)

### Counter and R-2R Ladder Circuit

![Counter and ladder schematic](images/counter-and-ladder-schematic.png)

### Physical Breadboard Prototype

![ADC breadboard prototype](images/breadboard-prototype-photo.jpg)# 6-Bit Counter-Type Analog-to-Digital Converter (ADC)

A NI Multisim laboratory project that demonstrates analog-to-digital conversion using a counter-based (digital-ramp) architecture.

> **Project context:** ECE 2104 — Digital Electronics and Logic Circuits Laboratory  
> **Institution:** Khulna University of Engineering & Technology (KUET), Bangladesh  
> **Group:** B-15 | **Academic level:** 2nd Year, 1st Semester

## Project at a glance

This project models a 6-bit ADC with a nominal 0–8 V full-scale input range. A pair of cascaded 74193 counters generates a binary count. An R-2R ladder converts the count into a staircase voltage, which is buffered and compared with the analog input. Comparator-controlled clock gating stops the counter near the input threshold, and six LEDs display the retained binary code.

### Key specifications

| Parameter | Design value |
|---|---:|
| ADC architecture | Counter-type / digital-ramp |
| Resolution | 6 bits |
| Number of possible codes | 64 |
| Nominal full-scale range | 0–8 V |
| Ideal LSB size | 0.125 V |
| Highest code | 111111 (decimal 63) |
| Highest ideal represented voltage | 7.875 V |
| Simulation environment | NI Multisim |

## Functional architecture

1. **Clock source:** A 0–5 V square-wave function-generator signal provides clock pulses.
2. **Counter stage:** Two cascaded 74193 synchronous 4-bit up/down counters generate the six-bit count used by the design.
3. **DAC stage:** A 10 kΩ / 20 kΩ R-2R resistor network converts the counter code into a stepped analog voltage.
4. **Buffer stage:** An operational amplifier (LM741 / LM358N, as listed in the report) buffers the ladder output to reduce loading.
5. **Comparator stage:** An LM393 compares the analog input with the buffered DAC voltage.
6. **Clock control:** A 7408 AND gate gates the clock according to the comparator control signal.
7. **Display:** Six LEDs indicate the retained digital output.

The intended conversion sequence is: count upward, update the DAC staircase, compare the staircase with the input, and stop further clock pulses when the threshold is reached.

## Design calculations

For an n-bit converter:

\[
N = 2^n
\]

For six bits:

\[
N = 2^6 = 64 \text{ codes}
\]

The nominal voltage step is:

\[
V_{LSB} = \frac{V_{FSR}}{2^n}
= \frac{8}{64}
= 0.125\text{ V}
\]

The highest code is decimal 63, so the highest ideal represented voltage is:

\[
V_{max}=63(0.125)=7.875\text{ V}
\]

The ideal maximum rounding quantization error is:

\[
e_{q(max)}=\pm\frac{V_{LSB}}{2}
=\pm0.0625\text{ V}
\]

For an input of 4.0 V:

\[
D=\frac{4.0}{0.125}=32=100000_2
\]

## Reported simulation results

The following values are transcribed from the revised laboratory report. They are reported measurements, not independent re-measurements.

| Applied input (V) | Reported measured ADC voltage (V) | Absolute error (V) | Error (LSB) | Percentage error | Ideal code |
|---:|---:|---:|---:|---:|:---:|
| 4.0 | 4.25 | 0.25 | 2 | 6.25% | 100000 |
| 5.0 | 5.25 | 0.25 | 2 | 5.00% | 101000 |
| 6.0 | 6.125 | 0.125 | 1 | 2.08% | 110000 |
| 7.0 | 7.125 | 0.125 | 1 | 1.79% | 111000 |
| 7.5 | 7.75 | 0.25 | 2 | 3.33% | 111100 |

**Reported averages:**
- Mean absolute error: **0.200 V**
- Mean percentage error: **approximately 3.69%**

The report attributes the positive offsets as possible effects of comparator offset and propagation delay, amplifier behaviour, and resistor mismatch. These are proposed explanations, not separately isolated measurements.

## Limitations and possible improvements

- A six-bit output provides a relatively coarse 0.125 V nominal step.
- R-2R accuracy depends on resistor matching.
- Comparator offset and propagation delay can shift the stopping point.
- A counter-type ADC may require up to 63 clock periods for a near-full-scale conversion.
- Separate analog and digital supply requirements add setup complexity.
- Physical hardware may differ from simulation because of noise, wiring, tolerances, and device non-idealities.

Potential future improvements include precision resistors, a lower-offset comparator, a suitable amplifier with adequate output swing, and clock-rate optimization. A successive-approximation architecture could reduce conversion time.

## Repository contents

```text
6-bit-counter-type-adc/
├── README.md
├── .gitignore
├── images/
│   ├── breadboard-prototype-photo.jpg
│   ├── counter-and-ladder-schematic.png
│   └── full-circuit-diagram-report-page-6.png
├── data/
│   └── simulation-results.csv
├── docs/
│   └── PROJECT_OVERVIEW.md
└── report/
    └── ADC_Lab_Report_B-15_Revised.pdf
```

## How to view the project

- Open `report/ADC_Lab_Report_B-15_Revised.pdf` for the complete laboratory report, theory, circuit, calculations, and result discussion.
- Open `images/full-circuit-diagram-report-page-6.png` for the complete circuit figure reproduced from page 6 of the report.
- Open `images/counter-and-ladder-schematic.png` for the separately supplied counter-and-resistor-network screenshot.
- Open `images/breadboard-prototype-photo.jpg` for the breadboard assembly photograph.
- Open `data/simulation-results.csv` to inspect the reported test data.

**Physical implementation:** In addition to the NI Multisim design, the project was assembled and tested on a physical breadboard. The project owner reports that the ADC successfully converted input voltages and displayed the corresponding binary outputs. The breadboard photograph is included as implementation evidence. The numerical results in the report are identified separately as the report's recorded results; do not imply that every reported measurement came from the breadboard unless that measurement procedure was documented.

## Team and attribution

The source report identifies this as Group B-15 and lists:
- Sumaiya Jahan Mitu
- Fatin Hasnat Fahim
- Atyuttom Chakma

Please confirm the preferred attribution and obtain your teammates' agreement before publishing their names or the report publicly.

## References

The original laboratory report lists the following references:
1. R. J. Tocci, N. S. Widmer and G. L. Moss, *Digital Systems: Principles and Applications*, Pearson.
2. M. M. Mano and M. D. Ciletti, *Digital Design*, Pearson.
3. A. S. Sedra and K. C. Smith, *Microelectronic Circuits*, Oxford University Press.
4. Texas Instruments, SN74HC193 synchronous 4-bit up/down binary counter datasheet.
5. Texas Instruments, LM393 dual differential comparator datasheet.
6. Texas Instruments, LM358 dual operational amplifier datasheet.
7. Texas Instruments, SN7408 quadruple 2-input AND gates datasheet.
8. National Instruments, NI Multisim User Manual.

---
*Prepared as a portfolio-ready project archive from the supplied laboratory report and circuit screenshot. Check the schematic and component connections in Multisim before presenting the design as a verified implementation.*
