# MTechDrums Trigger Library

**Open-source Arduino Piezo Trigger Library for DIY Electronic Drums & Percussion**

**Developed by MTechDrums | MTech Engineering Hub**

---

## About the Project

MTechDrums Trigger Library is an open-source C++ library designed for musicians, makers, students, and developers interested in building their own electronic drum and percussion controllers using Arduino-compatible microcontrollers.

Our mission is to make electronic percussion development more accessible by providing a lightweight, understandable, and customizable piezo trigger engine.

This project is part of the MTechDrums ecosystem, dedicated to electronic percussion, musical innovation, instrument development, and DIY technology.

## Features

The initial release is planned to include:

- Analog piezoelectric sensor reading
- Adjustable Threshold
- Adjustable Gain
- Configurable Scan Time
- Configurable Mask Time
- Velocity calculation (MIDI 1–127)
- Basic MIDI Note On and Note Off generation
- Support for multiple trigger inputs
- Simple Arduino examples

The library will focus on reliable basic triggering without requiring a display or complex configuration.

## Basic Signal Processing

The trigger engine will follow a straightforward processing sequence:

`Piezo Sensor → Analog Reading → Threshold → Scan → Peak Detection → Gain / Velocity → MIDI Output`

The design prioritizes simplicity, clarity, and practical experimentation.

## Hardware

**Initial target platform:**

- Arduino Uno / Nano (ATmega328P)
- Piezoelectric trigger sensors
- Appropriate analog input protection circuitry
- MIDI connection or compatible serial MIDI interface

Additional Arduino-compatible platforms may be evaluated in future releases.

**Important:** Piezoelectric sensors can generate voltage spikes above the microcontroller's safe input range. Appropriate electrical protection is required.

## Example Projects

Planned examples include:

| Example | Description |
|---|---|
| BasicTrigger | Single piezo trigger |
| MultiTrigger | Multiple analog piezo inputs |
| VelocityTrigger | Dynamic MIDI velocity |
| BasicMidiDrums | Simple DIY MIDI drum controller |

## Project Scope

This is a free educational and maker-oriented library focused on basic electronic percussion triggering.

The following advanced systems are outside the scope of this repository:

- Hi-hat continuous control (CC4)
- Cymbal choke processing
- Positional sensing
- Advanced dual-zone articulation
- Capacitive touch sensing
- Advanced MIDI mapping and routing
- Proprietary MTechTools configuration protocols
- XCORE-SNARE firmware and advanced trigger engines

These technologies belong to separate MTech research and product development projects.

## Development Status

**Status: Planning — Initial Development**

The repository is being prepared for its first public implementation.

Features listed above describe the intended initial release and should not be considered implemented or validated until the corresponding code and examples are published.

## Contributing

Contributions, suggestions, bug reports, and educational experiments are welcome.

The goal is to encourage collaboration among electronic drum enthusiasts, Arduino developers, musicians, and instrument builders.

## About the Creator

**Mauricio Rosa | Mauricio Curimba**  
*Founder of MTechDrums — Musician, Percussionist, Electronic Drum Designer & Software Developer*

Mauricio Curimba is a Brazilian musician, drummer, percussionist, instrument builder, and independent developer dedicated to combining musical expression with electronic technology.

Through **MTechDrums**, he develops electronic percussion instruments, trigger systems, MIDI controllers, and software tools designed for musicians, makers, and electronic drumming enthusiasts.

His work includes the **MTech I.O**, **MTechTools**, and **XCORE** projects, exploring new possibilities in electronic percussion, sensor technology, and expressive musical performance.

The MTechDrums Trigger Library reflects his commitment to sharing knowledge, supporting independent innovation, and making electronic percussion technology more accessible to the maker community.

**Website:** https://mtechdrums.com.br  
**GitHub:** https://github.com/mjraogr

*Engineering technology. Inspiring rhythm.*

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

The MIT License applies to the code distributed in this repository. It does not grant rights to separate proprietary MTechDrums products, firmware, or software.

Third-party code, when included, must retain its applicable license notices and attribution.

## MTechDrums Ecosystem

**MTechDrums** — Electronic Drums, Percussion & Musical Technology

Website: https://mtechdrums.com.br

GitHub: https://github.com/mjraogr

---

**MTechDrums © 2026 — All rights reserved for proprietary products. Open-source library licensed separately under MIT.**

*Engineering the rhythm. Connecting technology and musical expression.*
