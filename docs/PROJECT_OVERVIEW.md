# Project Overview

## Why this project matters

An ADC is the interface between a continuous-world signal and digital processing. This lab project makes that conversion process observable by building a digital-ramp conversion loop from standard logic and analog IC blocks.

## What I learned / engineering concepts demonstrated

- Binary counting and cascading synchronous counters.
- Digital-to-analog conversion using an R-2R ladder.
- Buffering and signal loading considerations.
- Comparator threshold detection.
- Clock gating and feedback between analog and digital blocks.
- ADC resolution, LSB size, quantization, and error analysis.
- Simulation-based verification and interpretation of non-ideal results.

## Important interpretation of the supplied files

The PDF report contains the complete project description and a full circuit figure on page 6. The separately supplied screenshot shows the two 74193 counters, six LED indicators, and resistor network, but does not visibly include every analog/control block described in the report. The full report circuit figure is therefore included separately in `images/`.

Before publishing, compare the full circuit figure with the actual Multisim file and ensure the final schematic is the exact version you intend to present.

## Results interpretation

The revised report records measured ADC voltages above the applied inputs by 0.125–0.25 V for the five test points. Its mean absolute error is 0.200 V and mean percentage error is approximately 3.69%. These reported deviations exceed the ideal ±0.0625 V rounding quantization bound, so they should not be described as quantization error alone.

## Scope

The project owner confirms that the breadboard implementation was tested and successfully converted input voltages into binary outputs. It is therefore appropriate to describe this as a **Multisim design, breadboard implementation, and functional test project**. The available photo supports the existence of the assembly; add a clear demonstration video, input/output test table, or measurement photos if you want stronger independently reviewable evidence. Do not claim PCB design.


## Breadboard photograph

`images/breadboard-prototype-photo.jpg` documents the physical breadboard assembly photograph supplied alongside the project. It can be used as evidence of a physical assembly attempt. The project owner confirms that the breadboard ADC was operational and displayed binary outputs for input voltages. A short demonstration video or clear input/output measurements would make this result easier for a reviewer to verify.
