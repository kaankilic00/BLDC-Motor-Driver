# BLDC Motor Driver — Hall-Based FOC

**Personal hardware design project | Rev. 0.1 | In development**

I am developing an ESP32-based BLDC motor driver with the goal of implementing Hall sensor-based field-oriented control (FOC). My current work focuses on the hardware architecture, modular schematic design, component and footprint selection, and preparation for a four-layer PCB.

![Project overview](images/project-overview.png)

## Design targets

| Parameter | Target / design choice |
| --- | --- |
| DC input voltage | 24 V DC |
| Phase current | 5 A (design target) |
| Power stage | Three-phase MOSFET inverter |
| Controller | ESP32 |
| Control method | Hall-based FOC (planned) |
| PCB | 4 layers (planned) |
| EDA | KiCad 10.0.8 |

## Hardware architecture

I organized the schematic into eight functional subsystems, covering the power stage, auxiliary supplies, control interfaces, feedback and protection.

![Three-phase inverter schematic](schematics/02-three-phase-inverter.png)

| Subsystem | Schematic |
| --- | --- |
| System overview | [View](schematics/00-system-overview.png) |
| Power supply | [View](schematics/01-power-supply.png) |
| Three-phase inverter | [View](schematics/02-three-phase-inverter.png) |
| Current sensing | [View](schematics/03-current-sensing.png) |
| MCU and control | [View](schematics/04-mcu-control.png) |
| Hall sensor interface | [View](schematics/05-hall-interface.png) |
| DC bus voltage sensing | [View](schematics/06-dc-bus-sensing.png) |
| Brake chopper | [View](schematics/07-brake-chopper.png) |
| Hardware protection | [View](schematics/08-hardware-protection.png) |

## Development status

- **Current:** Rev. 0.1 modular schematic design is available.
- **In progress:** Component and footprint selection; preparation for PCB layout.
- **Next steps:** PCB layout, circuit review and simulation, FOC firmware, prototype assembly and hardware validation.

## Technical documentation

- [Engineering portfolio (Turkish, PDF)](docs/Technical_Portfolio_TR.pdf)
- [Complete schematic appendix (PDF)](docs/Schematic_Appendix.pdf)

## Author

Kaan Kılıç — Electrical and Electronics Engineering | Power Electronics & Hardware Design
