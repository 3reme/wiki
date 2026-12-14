# 3reme - wiki - Electrical and Computer Engineering - 101.01

[home](../../../README.md) - [ece](../../README.md) - [101](../README.md) - 01

## 101.01 - My First Breadboard

Working with electrical circuits starts with building solderless breadboard circuits to understand the circuit basics before moving on to designing your own printed circuit boards (PCBs).

## 01 My First Breadboard

My first breadboard is a simple electrical circuit that consists of an LED with a resistor, push button and 9V battery.

![101-01-9Vbattery-resistor-led-hw483-circuit](101-01-9Vbattery-resistor-led-hw483-circuit.png)

If you built a simple breadboard circuit with a 9V 800mAh battery directly connected to a standard 5mm red LED light without a resistor, it will flash brightly for a split second before immediately burning out permanently. To control the current so the LED will not burn out, you need to know how much voltage flows through the circuit, how much voltage the LED needs and then calculate the maximum Voltage that the circuit can take by using a certain strength of resistor. To calculate the right values you use Ohm's Law.

[Open the Ohm's Law simulator](./ohms-law-simulator.html)

## 02 What is Current

Current and Voltage

## 03 What is Resistance

Resistance and Resistors

## 04 Ohm's Law

Ohm's law is a fundamental rule in electricity that shows how voltage (V), current (I), and resistance (R) relate in a circuit. Named after physicist Georg Simon Ohm (who published it in 1827), it states that the current flowing through a conductor is directly proportional to the voltage across it, as long as resistance and physical conditions like temperature stay constant.

Ohm’s Law 
R = V / I

R = Resistance, in ohms, Ω: 
R = V / I
V = Voltage, in volts, V: 
V = I × R
I = Current, in amperes, A: 
I = V / R 

For example,

Using a 9V battery (800mAh)
V=9

With a standard red 5mm LED that draws 0.02 A (20 mA)
I = 0.02A (20 mA)

Resistance is 450Ω.

R = V / I
R = 9 / 0.02 = 450Ω

### 02 What is an LED

Inside the 5mm LED a microscopic gold or aluminum wire connects the metal leg to the tiny light-emitting chip. Excess current heats that wire past its melting point, snapping the connection and leaving a permanent open circuit where electricity can no longer flow.

![standard 5mm red LED diagram](standard-5mm-red-led-diagram.png)

An anode and a cathode are the two electrical terminals of an electronic component

+ Anode
- Positive terminal when powered normally
- Usually the longer leg
- Conventional current enters

− Cathode
- Negative terminal when powered normally
- Usually the shorter leg
- Conventional current exits

![anode-cathode-simple-circuit](anode-cathode-simple-circuit.png)


## 04 What is a Resistor

Tolerance
Resistor tolerance is the allowable percentage difference between a resistor's actual resistance and its marked (nominal) value.

For example, with a brown band for tolerance, the tolerance is 1%. For a 450Ω resistor the actual current can range from 445.5Ω to 454.5Ω. With available resistors of 360Ω, 390Ω, 470Ω and 510Ω, I select 470Ω resistor which allows for a roughly 4.5% lower current than calculated.

Use a [resistor color code calculator](https://www.calculator.net/resistor-calculator.html?bandnum=5&band1=yellow&band2=violet&band3=black&multiplier=black&tolerance=brown&temperatureCoefficient=brown&type=c&x=Calculate) to determine your resistor's Ohm.

![alt text](resistor-5band-470ohm.png)

470 Ω ±1%

- Yellow: First digit (4)
- Violet: Second digit (7)
- Black: Third digit (0)
- Black: Multiplier (×1)
- Brown: Tolerance (±1%)
The actual resistance will be between 465.3 Ω and 474.7 Ω.