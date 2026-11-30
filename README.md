# CSC-571: Data Communications & Networking Senior Project
**Team 1** | **Repository:** [github.com/Be1ac/CSC571-Data-Communication](https://github.com/Be1ac/CSC571-Data-Communication)

## Project Overview
This 12-week senior engineering project explores physical-layer digital signal generation, analog waveform analysis, and drone telemetry comparison using Raspberry Pi hardware, an Adeept Ultimate Starter Learning Kit, an FNIRSI SG-003A Signal Generator, and an Abestop AT312G Oscilloscope. Our team built and validated a safe 3.3 V GPIO digital transmitter circuit, modeled real drone altitude profiles as continuous sinusoidal functions and discrete voltage steps, and analyzed multi-flight drone telemetry across varying environmental conditions.

---

## Team Members & Responsibilities
| Role | Assigned Member(s) | Primary Responsibilities |
| :--- | :--- | :--- |
| **Team Coordinator** | Quintin Ampofo | Tracked Week 3, 6, 9, and 12 deadlines; organized team meetings; verified completeness of milestone submissions. |
| **Raspberry Pi & Code Lead** | Jonah Goodwine | Configured Raspberry Pi connections to host laptop, executed and validated Python GPIO LED control scripts, and maintained repository code. |
| **Breadboard Lead** | Aniya Hopson | Constructed the GPIO18 LED transmitter circuit using a $220\ \Omega$ current-limiting resistor, verified wiring safety ($\le 3.3\text{ V}$), and captured hardware photos. |
| **Signal Lead** | Caleb Ligon | Configured the SG-003A signal generator and AT312G oscilloscope, recorded waveform captures, derived the drone altitude sine equation, and plotted two-period graphs. |
| **Drone Data Lead** | Taj Brown & Mattie Edozie | Coordinated supervised drone data collection sessions, validated raw telemetry CSVs, computed flight averages, and generated comparison charts. |
| **Documentation & Presentation Lead** | Brennen Saine & Terrance Wynn | Compiled Milestone 1–3 reports, authored the project README, organized the project folder, and prepared the final presentation slides and 5-minute demo. |

---

## Hardware & Software Stack
* **Compute:** Raspberry Pi (Raspberry Pi OS, Python 3, Thonny IDE)
* **Prototyping:** Adeept Ultimate Starter Learning Kit (Breadboard, Red LED, $220\ \Omega$ Resistor, Jumper Wires)
* **Test & Measurement:** FNIRSI SG-003A Handheld Signal Generator, Abestop AT312G Handheld Oscilloscope/Multimeter
* **Platforms & Data:** Class-shared UAVs (Drone 1 & Drone 2), CSV telemetry logs, Desmos / Excel for mathematical modeling and visualization

---
## Safety & Ethical Compliance
* All breadboard circuits were inspected prior to Raspberry Pi connection to ensure strict $\le 3.3\text{ V}$ GPIO compliance.
* Signal generator outputs were verified on the oscilloscope prior to breadboard connection.
* All drone flights were operated strictly by the instructor or designated pilot in command with a visual observer, maintaining `Ready and Locked` GPS status and keeping all breadboard/Pi hardware off the aircraft.

---

## Files in Repository
* **LED.py:** The python code file that holds the program that allows the light to blink for the breadboard, raspberry pi circuit.
* **Drone Flight Comparison Graph.png:** This file holds the graph that compares height v time for each drone flight path
* **
