# 101.02 - 

- 9V 800mAh lithium-ion battery
- DSN-VC288 Volt Amp Meter

- Multimeter

![101-02-9Vbattery-resistor-led-hw483-dsnvc288-circuit](101-02-9Vbattery-resistor-led-hw483-dsnvc288-circuit.png)


Complete Circuit Breakdown at 3.0 mA

Here is how the full 8.30 V from your battery is distributed across every component in your series loop:

| Step | Circuit Point | Measured Voltage | Voltage Drop | Component Role at 3.0 mA |
|------|---------------|------------------|--------------|--------------------------|
| 1 | Battery Positive (+) | 8.30 V | 0.00 V | Power source starting voltage. |
| 2 | After 470 Ω Resistor | 6.60 V | 1.70 V | Limits total loop current to ~3.0–3.6 mA. |
| 3 | After 5mm Red LED | 4.70 V | 1.90 V | Normal forward voltage drop for a dim red LED. |
| 4 | After DSN-VC288 Meter | 0.00 V (at Battery -) | 4.70 V | Meter's internal electronics drop the remaining 4.70 V. |

# Voltage Drop

A voltage drop is the decrease in electrical potential (voltage) as current flows from one point to another through an electrical circuit. 

Resistance and impedance: In DC circuits, voltage drop across a resistive element follows Ohm's law (V = I × R), meaning it grows as current (I) or resistance (R) increases.

* Wire length and thickness: Longer wires and thinner conductors have more resistance, causing a larger voltage drop between the power source and the load.
* Material matters too—copper has lower resistance than aluminum for the same size wire
* Connections and components: Loose or corroded terminals, worn switches, and active parts (like resistors, motors, or diodes) all account for portions of the circuit's voltage. In a simple series loop, the voltage drops across all parts add up to the total source voltage