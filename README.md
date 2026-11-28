
# SCIENTIFIC RC CIRCUIT EXPERIMENT

### Arduino-Based Experimental Study of RC Charging and Discharging

**Author:** Tedjani Abd Elkrim  
**Academic Year:** 2026–2027

---

## 1. Project Description

This scientific project investigates the charging and discharging processes of a capacitor in an RC circuit using an Arduino Uno and Python.

Experimental voltage measurements are acquired, processed, and compared with theoretical predictions to determine the time constants and evaluate the accuracy of the RC model.

The project combines experimental physics, electronic instrumentation, programming, numerical analysis, and scientific visualization.

## 2. Experimental Components

| Component | Specification |
|---|---|
| Microcontroller | Arduino Uno |
| Capacitor | 100 µF / 63 V |
| Charging resistor (Rc) | 4.7 kΩ |
| Discharging resistor (Rd) | 22 kΩ |
| Supply voltage (Vcc) | 5 V |
| Data acquisition | Arduino |
| Data processing | Python 3 |

## 3. Theoretical Model

### 3.1 Capacitor Charging

V(t) = Vcc × (1 − e^(-t/RC))

### 3.2 Capacitor Discharging

V(t) = V0 × e^(-t/RC)

### 3.3 Time Constant

τ = R × C

Theoretical charging time constant:

τc = 4.7 × 10³ × 100 × 10⁻⁶ = 0.47 s

Theoretical discharging time constant:

τd = 22 × 10³ × 100 × 10⁻⁶ = 2.20 s

## 4. Experimental Results

### 4.1 Time Constant Results

[Open Experimental CSV Data](time_constant_results.csv)

### 4.2 Voltage Comparison

![Experimental and Theoretical Voltage Comparison](voltage_comparison.png)

[View Full-Size Graph](voltage_comparison.png)

## 5. Research Objectives

- Investigate capacitor charging and discharging.
- Measure capacitor voltage as a function of time.
- Determine experimental time constants.
- Compare experimental and theoretical voltage curves.
- Evaluate measurement accuracy.
- Analyze experimental errors and deviations.
- Develop a reproducible experimental methodology.

## 6. Software and Tools

- Arduino IDE
- Python 3
- NumPy
- Pandas
- Matplotlib
- CSV data processing

## 7. Use of Artificial Intelligence (AI)

Artificial Intelligence tools were used as supporting tools during the development of this project.

Their contribution included:

- Assistance with Arduino and Python programming.
- Support in code debugging and troubleshooting.
- Assistance in organizing experimental data.
- Support in developing numerical analysis and visualization procedures.
- Assistance in preparing technical documentation and scientific explanations.

AI was used as an auxiliary tool and not as a substitute for experimental measurements or scientific verification.

The experimental data, physical measurements, interpretation, and validation of the results remain the responsibility of the project author.

## 8. Future Development

- Complete experimental datasets.
- Excel statistical analysis and tables.
- Scientific PDF report.
- Oscilloscope measurements and comparison.
- Additional experimental cycles.
- QR Code access to research results.
- Online scientific project website.

## 9. Scientific Scope

This project provides an experimental framework for studying first-order RC electrical systems.

It connects theoretical electrical circuit models with real measurements and numerical data processing.

## 10. Author

**Tedjani Abd Elkrim**

Scientific RC Circuit Research Project.

Academic Year: 2026–2027

## 11. License and Usage

This project is intended for educational and scientific research purposes.

Please acknowledge the project author when referencing or reusing this work.

---
