# Multi-Cell-Battery-Management-System
Multi-chemistry Battery Management System with cell balancing, protections, and telemetry.

## Overview

Designed a scalable multi-cell Battery Management System (BMS) supporting Li-ion, Li-Po, and LiFePO₄ chemistries with integrated protection, balancing, and communication interfaces.

## Description

- This BMS project focuses on creating a robust battery protection and monitoring platform for applications such as energy storage, robotics, and high-power portable devices.
- The system supports multiple lithium battery chemistries by implementing configurable voltage thresholds, temperature curves, and cell parameters.
- Core functionalities include:
- Over-voltage/under-voltage protection
- Over-current & short-circuit protection
- Passive cell balancing
- Temperature monitoring with NTC sensors
- State-of-charge (SoC) estimation
- UART/CAN telemetry
- The PCB incorporates isolated sensing, MOSFET control circuits, low-noise ADC conditioning, and reverse-polarity protection.

## Key Features

- Supports Li-ion, Li-Po, LiFePO₄
- Passive balancing system
- Multi-layer PCB with reinforced isolation
- MOSFET-based cutoff for charge/discharge
- Hardware-level safety protections
- Real-time telemetry interface
- Modular firmware for configurability

## Technologies

- STM32/ESP32
- ADC sensing
- MOSFET protection
- CAN/UART
- Altium Designer
- Control logic

## Contribution

- Hardware architecture
- PCB design and power stage
- Firmware logic for protection + balancing
- Testing and calibration
