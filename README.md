# DC-DC Boost Converter Power Supply

A 12 V to 28 V DC-DC power supply, taken from hand calculations through Ngspice and MATLAB simulation to a breadboard build that met the specification. Built with Nicholas Geiser for ECE 214.

## Specification and result

| | Specification | Measured on the breadboard |
| --- | --- | --- |
| Output voltage | 28 V ± 0.25 V into a 15 kΩ load, from a 12 V DC input | 27.96 V |
| Output ripple | 5 mV or less | about 5 mV |

## Design

The supply has three stages:

1. **Boost converter:** an inductor charges the output capacitor in pulses, switched by a MOSFET driven with a square wave.
2. **Astable multivibrator:** generates that square wave, so the supply runs without a lab waveform generator.
3. **Low-pass filter:** removes the ripple on top of the 28 V output.

## Process

1. **Hand calculations** for each stage: energy loss in the capacitor, the inductor's charge and discharge times, maximum current, resistor choice and power, the waveform settings, the multivibrator's half-circuit and full-circuit analysis and capacitor values, and the filter.
2. **Simulation** in Ngspice, run from MATLAB: transient response and ripple, the current through the transistor, the output voltage across temperature, then the multivibrator and the filter. The calculated values were adjusted until the simulation met the specification.
3. **Breadboard build and debugging** until each stage, and then the whole supply, met the specification. The boost converter alone measured 28.03 V.
4. **Thévenin equivalent output impedance** of the finished supply, analyzed and measured.
5. **Technical report,** including a cost estimate for parts, assembly and testing.

## Measurement tools

Digilent Analog Discovery 2, a digital voltmeter, a 12 V DC power supply and an inductance meter.

## Files

| Path | What it is |
| --- | --- |
| `Lab7/` | Boost converter simulation. `simrun.sp` is the Ngspice netlist: 12 V source, IRFL110 MOSFET, 1N4004 diode, 1 mH inductor, 10 µF capacitor, 589 Ω load and a 5 V gate pulse with a 34.5 µs period, swept from -40 °C to 60 °C. With it are `Lab7.hspc`, `netlist.ngsim`, the simulation log and raw output, and a MATLAB plot script. |
| `Lab8/` | Astable multivibrator simulation: an Ngspice netlist with three 2N7000 MOSFETs, plus `Lab8.hspc`, `netlist.ngsim`, the log and raw output. |
| `TEC.m` | MATLAB plotting script for the Thévenin equivalent impedance (magnitude and phase) |
| `ECE 214 Lab Report.zip` | LaTeX source of the technical report, with its figures and bibliography. |

## Credits

Built with Nicholas Geiser, co-author of the report.
