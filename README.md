# HelioTrack
A low-cost 2-axis solar tracking system


# HelioTrack
### A Low-Cost 2-Axis Solar Tracking System

**Overview**
HelioTrack is a 2-axis solar tracking system that maximises light-to-electricity conversion by continuously orienting a solar panel toward the light source. Commercial solar tracking systems are expensive and inaccessible in many regions,HelioTrack aims to demonstrate a low-cost, open-source alternative built with accessible components.

**The Problem**
Zimbabwe experiences frequent and prolonged power outages, in areas outside central Harare, grid failure is the norm rather than the exception. As a result, many households are abandoning the grid entirely or integrating solar solutions, particularly in rural areas.

However, most small-scale solar setups are inefficient. Panels are either fixed in one position or adjusted manually, limiting charging windows to a few hours per day. For a household running a small battery (typically under 1.5kWh, enough for a TV or phone/laptop charging), every percentage of efficiency lost matters.

HelioTrack was built in response to this reality. A low-cost automatic tracking system that follows the light source throughout the day could meaningfully extend charging time without requiring expensive commercial equipment or technical expertise to maintain.

**Prototype Scope**
This prototype uses a small 10W panel to validate the tracking algorithm and mechanical design. The system is designed to be scalable, larger panels would require higher-torque servos and a more robust chassis, but the core logic remains identical.

**Components**
- Arduino Uno
- 2x MG90S Servo Motors
- 4x LDR Sensors
- 4x 10kΩ Resistors
- 2x 100µF Capacitors
- Breadboard + Jumper Wires
- 10W Solar Panel
- Cardboard Chassis

**Development Roadmap**
- Phase 1 *(current)*: MG90S servos + Arduino + cardboard chassis, validate algorithm and mechanics
- Phase 2: Worm gear + DC motors for heavier panels, stronger chassis, weatherproofing
- Phase 3: Community deployment using locally sourced materials, low-cost and low-maintenance design, sealed enclosures for dusty/wet environments

**Environmental Considerations**
Designed for dusty, high-temperature environments typical of Southern Africa. Known challenges include LDR contamination from dust and servo gear wear from sand and grit. Future versions will incorporate weatherproofing, sealed enclosures, and metal-gear motors suitable for outdoor deployment.

**Motivation**
This project is the first step toward developing accessible energy and assistive technology solutions for underserved communities. The goal is not just efficiency, it's making reliable solar technology reachable where it's needed most.
