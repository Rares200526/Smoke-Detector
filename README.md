# Smoke Detector🚨

## About the Project
This project features a photoelectric smoke detector circuit designed to operate directly from a 220V AC mains supply.The core of the detection mechanism relies on an optical sensing chamber utilizing one LED and two Light Dependent Resistors (LDRs).In its physical setup, the LED must be positioned exactly midway between the LDRs.When smoke particles enter the chamber, they reflect the LED's light onto LDR2, which decreases its resistance.

The system is controlled by the **LM1801 IC**, a specialized low-power integrated circuit chosen because it requires very few external components.It continuously monitors the baseline state of the sensors.Once the smoke threshold is exceeded, the IC triggers the gate of a **TIC106M thyristor (SCR)**.Operating as a latching electronic switch, the SCR enters a forward-conducting state to power the main siren and an indicator LED.Because of this latching nature, the alarm sounds continuously until manually reset, even if the smoke clears.Additionally, the circuit includes a 10MΩ potentiometer (P1) to easily calibrate the detector's sensitivity.

## What I Did
For this academic project, I completed the full hardware design workflow using the **OrCAD** software suite:
**Schematic Design:** Created the electrical schematic using OrCAD Capture CIS.
**PCB Layout:** Designed a 2-layer (Top and Bottom) printed circuit board using OrCAD PCB Designer.All components are placed on the Top layer.
**Design Rules:** Configured specific constraints, including a 0.25 mm width for signal traces, 1.2 mm for power/ground traces, and a 0.35 mm clearance.
**Manufacturing Files:** Generated the complete Bill of Materials (BOM), Gerber files (Top, Bottom, Solder Masks, Silkscreen, Board Outline), and N.C. Drill files for fabrication.

**⚠️ Safety Warning:** This circuit is designed to operate on **220V AC mains voltage**. It is shared strictly for educational purposes. Do not attempt to build or power this circuit without proper high-voltage safety precautions.
