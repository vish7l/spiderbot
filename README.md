# Spider Robot

A multi-servo quadruped robot built using 3D printed components and an Arduino Nano.
This project focuses on mechanical leg actuation, modular power regulation, and embedded system integration.

---

## Current Hardware

### Actuation
- 12x Servo Motors (8 currently installed and active)

### Control & Processing
- Arduino Nano
- IO Expansion Board

### Power System
- 2x 18650 Li-ion Batteries
- 18650 Battery Holder
- 3x Buck Converters (for regulated voltage rails)
- DC Power Switch

### Sensors & Input
- IR Remote
- IR Receiver Module
- Ultrasonic Distance Sensor

---

## System Overview

The robot uses multiple servo motors to actuate leg joints.
Power is supplied via dual 18650 batteries and stepped down through buck converters to provide stable voltage rails for:

- Arduino Nano
- Servo motors
- Sensors

The IO expansion board simplifies servo and sensor connections.
Control is currently handled through an IR remote interface, with ultrasonic sensing integrated for distance measurement and obstacle awareness.

---

## Current Status

- Mechanical frame and leg structure designed and printed
- 8 servos installed
- Currently assembling electronics
- Soldering and configuring buck converters
- Power distribution wiring in progress

---

## Notes

This project is iterative and evolving. The focus is on learning full-system integration across:

- Mechanical design
- Power electronics
- Embedded programming
- Sensor interfacing

Future revisions may include improved walking stability, refined power architecture, and more autonomous behavior.
