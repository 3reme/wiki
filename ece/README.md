# 3reme - wiki - Electrical and Computer Engineering

[home](../README.md)

## Table of Contents (TOC)

- [101 Electrical Circuit Prototyping](101/README.md)
    - 01 My First Breadboard
        - 01 My First Breadboard
        - 02 Current and Voltage
        - 03 Resistance
        - 04 Ohm's Law
        - What is an LED
        - What is a Resistor
    - 00 Voltage Drop, Adding DSN-VC288 Volt-Amp Meter
    - 00 Batteries: mAh, Lithium-ion and Ni-MH, Volt, AA, AAA
    - 00 Current: DC, AC
    - 00 Transistors, Adding MT3608 DC-DC Adjustable Boost Module
    - 00 
    - 00 Single Board Computer, Adding Raspberry Pi (microcomputer)

## Academic Pathway

To study robotics, satellites, factory edge devices, or oil fields and drilling rigs, power generation for gas and wind turbines, Electrical and Computer Engineering (ECE or EE/CompE) or Electrical Engineering and Computer Science (EECS) is a foundational study. Specialized fields are Instrumentation, Control and Electrical (ICE) Engineering or I&E Engineering, Oil and Gas Process Control, Power Systems & Turbine Control Engineering, Industrial Automation & Control Systems Engineering, or Controls Engineering, Industrial IoT (IIoT) Engineering, Embedded Systems Engineering. Materials are a critical element in the application of Electrical and Computer Engineering. The overarching field of study of materials is called Materials Science and Engineering (MSE). The study of power and energy within engineering is Electrical Power Engineering (or Power and Energy Systems). Both Physics and Math are critical foundations.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 12, "rankSpacing": 28, "curve": "stepAfter"}}}%%
flowchart LR

    STEM[Academic<br/>Disciplines]

    STEM --> M[Mathematics<br/>& Statistics]
    STEM --> P[Physical<br/>Sciences]
    STEM --> E[Engineering]
    STEM --> CS[Computer<br/>Science]
    STEM --> AR[Architecture<br/>& Related Services]

    M --> M1[Mathematics]
    M --> M2[Applied Mathematics]
    M --> M3[Statistics]

    P --> P1[Physics]
    P --> P2[Chemistry]

    E --> ECE[Electrical & Computer<br/>Engineering - ECE]
    E --> MSE[Materials Science &<br/>Engineering - MSE]
    E --> ME[Mechanical<br/>Engineering - ME]
    E --> AE[Aerospace Engineering]
    E --> PE[Petroleum Engineering]
    E --> RE[Mechatronics &<br/>Robotics Engineering]
    E --> CV[Civil Engineering]
    E --> ARE[Architectural Engineering]

    ECE --> EE[Electrical Engineering]
    ECE --> CE[Computer Engineering]

    EE --> CTRL[Control Systems Engineering]
    EE --> POWER[Electrical Power Engineering]
    EE --> INST[Instrumentation & Electronics]

    POWER --> PWR1[Power & Energy Systems]
    POWER --> PWR2[Power Electronics]
    POWER --> PWR3[Power Systems & Turbine Control]

    CE --> CE1[Embedded Systems Engineering]
    CE --> CE2[Computer Hardware Engineering]
    CE --> CE3[Industrial IoT Engineering]

    MSE --> MS1[Electronic & Semiconductor Materials]
    MSE --> MS2[Magnetic Materials]

    ME --> ME1[Engineering Mechanics]
    ME --> ME2[Thermal & Fluid Sciences]
    ME --> ME3[Mechanical Design]
    ME --> ME4[Manufacturing & Production]
    ME --> ME5[Mechatronics & Robotics]

    ME1 --> ME11[Statics & Dynamics<br/>Solid Mechanics]

    ME2 --> ME21[Thermodynamics<br/>Fluid Mechanics<br/>Heat Transfer<br/>Turbomachinery]

    ME3 --> ME31[Machine Design<br/>CAD & Computer-Aided Engineering]

    ME4 --> ME41[Manufacturing Processes<br/>Additive Manufacturing]

    ME5 --> ME51[Electromechanical Systems<br/>Robotic Systems & Motion Control]

    CV --> CV1[Structural Engineering]
    CV --> CV2[Geotechnical Engineering]
    CV --> CV3[Transportation Engineering]

    ARE --> ARE1[Building Structural Systems]
    ARE --> ARE2[Building Electrical Systems]
    ARE --> ARE3[Building Mechanical Systems]

    CS --> CS1[Software Engineering]
    CS --> CS2[Artificial Intelligence]

    AR --> AR1[Architecture]
    AR --> AR3[Urban & Regional Planning]
    AR --> AR4[Environmental Design]

    M1 -.-> ECE
    P1 -.-> ECE
    MSE -.-> ECE
    MSE -.-> ME
    CTRL -.-> PWR3
    ME21 -.-> PWR3
    AR1 -.-> ARE

    classDef root fill:#334155,color:#fff,stroke:#334155
    classDef science fill:#7c3aed,color:#fff,stroke:#6d28d9
    classDef engineering fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef specialty fill:#dbeafe,color:#1e3a8a,stroke:#93c5fd
    classDef materials fill:#0d9488,color:#fff,stroke:#0f766e
    classDef materialsSub fill:#ccfbf1,color:#134e4a,stroke:#5eead4
    classDef power fill:#d97706,color:#fff,stroke:#b45309
    classDef powerSub fill:#fef3c7,color:#92400e,stroke:#f59e0b
    classDef mechanical fill:#be185d,color:#fff,stroke:#9d174d
    classDef mechanicalSub fill:#fce7f3,color:#831843,stroke:#f9a8d4
    classDef architecture fill:#047857,color:#fff,stroke:#065f46
    classDef archSub fill:#d1fae5,color:#064e3b,stroke:#6ee7b7

    class STEM root
    class M,P,M1,M2,M3,P1,P2 science
    class E,ECE,EE,CE,AE,PE,RE,CS,CV,ARE engineering
    class CTRL,INST,CE1,CE2,CE3,CS1,CS2,CV1,CV2,CV3 specialty
    class MSE materials
    class MS1,MS2 materialsSub
    class POWER power
    class PWR1,PWR2,PWR3 powerSub
    class ME mechanical
    class ME1,ME2,ME3,ME4,ME5,ME11,ME21,ME31,ME41,ME51 mechanicalSub
    class AR architecture
    class AR1,AR3,AR4,ARE1,ARE2,ARE3 archSub
```
For details, see: [Academic Disciplines: Science, Engineering and Technology](engineering_academic_programs.md).
