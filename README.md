#  Dual Axis Solar Tracking System

## Overview
This project implements a dual-axis solar tracking system using Arduino to maximize solar energy capture by automatically aligning the panel with the sun.

## Components Used
- Arduino Uno
- LDR Sensors (4)
- Servo Motors (2)
- Solar Panels
- Breadboard & Jumper Wires
- 3D Printed Structure

## Working Principle
The system uses four LDR sensors to detect light intensity from different directions.

- Horizontal servo → adjusts left-right (azimuth)
- Vertical servo → adjusts up-down (altitude)

The system continuously moves toward the brightest light source.

## 🔧 Hardware Setup

![Solar Tracking System](Solar_Tracker.png)
![Circuit Diagram](Circuit_Diagram.png)

##  Code
The Arduino code is available in the folder.

##  Report
The Report is available in the folder

##  Results
- Successfully tracked sunlight
- Improved solar energy capture
- Demonstrated dual-axis movement

## Learnings
- Basics of embedded systems
- Sensor-based automation
- Arduino programming