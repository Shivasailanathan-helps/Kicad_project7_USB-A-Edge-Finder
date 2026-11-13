# Kicad_project7_USB-A-Edge-Finder
Compact ATtiny85 USB-A edge-connector dev board designed in KiCad that doubles as a functional keychain. Features direct plug-in USB gold pads, ESD protection diodes, decoupling, status LED, split breadboard-friendly headers, a continuous B.Cu ground plane, and a 2.0mm ENIG finish with rounded edges and mounting holes.

### Features:

Microcontroller & Power Decoupling Architecture: ATtiny85-20SU 8-bit AVR Microcontroller (SOIC-8 SMD) paired with a local SMD decoupling capacitor (C1) placed directly adjacent to the VCC/GND pins to suppress high-frequency switching noise and stabilize the 5V USB bus rail.
Custom PCB Edge-Connector USB-A Interface: Custom-designed 4-pad SMD edge connector integrated directly onto the PCB substrate (+5V, D-, D+, GND), eliminating external USB plug BOM cost while featuring staggered pad lengths for safe hot-plugging.

USB ESD Suppression & Signal Conditioning: Dual SMD transient voltage suppression / Zener diodes (D1, D2) guarding the D- and D+ differential data lines against electrostatic discharge (ESD), paired with a 4-resistor SMD network (R1–R4) for USB impedance matching, device enumeration pull-up, and LED current limiting.
Split DIP-8 Breadboard Breakout Headers: Two 4-pin 2.54mm pitch vertical pin headers (J1 labeled S08-1-4 and J2 labeled S08-5-8) arranged in counter-clockwise DIP-8 pin order across the upper and lower board edges, allowing the module to straddle a solderless breadboard center trench.

Multi-Layer Grounding & Dedicated Via-Stitching Strategy: Continuous GND copper pours paired with dedicated top-to-bottom ground vias placed immediately beside SMD ground pads (USB Pad 4, D1, D2, C1, U1 Pin 4) for ultra-low-inductance return paths.
Functional Keychain Mechanical Profile: Custom Edge.Cuts USB-stick contour featuring symmetrical 1.5mm–2.0mm leading-edge fillets, curved neck strain-relief transitions, a 2.0mm FR4 stackup with ENIG gold surface finish, a THT status LED (D3), and dual plated GND-stitched keyring/mounting holes (H1, H2).

### Process:

Phase 1: Schematic Capture, Custom Symbol & Footprint Creation: 
1.1) Schematic & Custom Symbol Setup: Captured the ATtiny85 MCU circuit, USB-A edge interface, ESD protection diodes, resistor conditioning network, decoupling capacitor, and status LED indicator. Created and configured a custom 4-pin USB-A edge-connector schematic symbol (+5V, D-, D+, GND) and split the 8-pin MCU breakout across two Conn_01x04 symbols renamed to S08-1-4 (J1) and S08-5-8 (J2) to preserve logical DIP-8 pin mapping. Passed Electrical Rules Check (ERC) with 0 errors.
1.2) Custom & IPC-7351 Footprint Assignment: Created a custom 4-pad SMD USB-A edge footprint with extended outer power/ground pads (+5V, GND) and recessed inner data pads (D-, D+), and assigned standardized footprints across all remaining components (SOIC-8 for U1, SMD passives for R1–R4 and C1, SOD/SMD diodes for D1–D2, PinHeader_1x04_P2.54mm_Vertical for J1–J2, THT LED for D3, and via-stitched MountingHole_Pad footprints for H1–H2).

Phase 2: PCB Layout, Stackup Tuning & Physical Routing: 
2.1) Ratsnest-Driven Component Placement: Transferred schematic data to PCB Editor (F8). Reoriented U1 (SOIC-8) and organized D1–D2 and R1–R4 into a clean left-to-right linear signal pipeline between the USB edge pads and microcontroller, minimizing ratsnest crossovers and keeping differential data traces short. 
2.2) Custom Board Outline & Stackup Configuration: Designed the custom USB-A tongue and body perimeter on Edge.Cuts with symmetrical corner fillets and curved neck stress-relief arcs. Adjusted the Physical Stackup dielectric thickness to 1.91mm for a 2.0mm total board thickness and set the Copper Finish to ENIG (Electroless Nickel Immersion Gold).
2.3) Trace Routing, Via Stitching & DRC Verification: Routed signal and power tracks using 45-degree bends, dropped dedicated ground vias next to every SMD GND pad, poured GND copper zones, and verified the layout using Design Rules Check (DRC) with 0 errors and 0 unconnected items.

### Extras:

1) Why Use a Custom PCB Edge Connector Instead of a Standard USB-A Plug?
Integrating the USB-A male contacts directly into the PCB edge eliminates the cost, height, and solder-joint failure points of a mechanical USB connector. This keeps the board ultra-flat and rugged enough to survive daily pocket carry as a functional keychain while remaining ready to plug directly into any USB-A host port.

2) Why Are the Outer USB Pads (+5V and GND) Longer Than the Inner Data Pads (D- and D+)?
Per the USB mechanical specification, power and ground contacts must engage before the data lines during insertion and disengage after the data lines during removal (first-make, last-break). Extending Pads 1 and 4 forward ensures the ATtiny85 is solidly referenced to GND and powered at +5V before D+ and D- make electrical contact, preventing CMOS latch-up or data corruption.

3) Why Split the 8-Pin Breakout Into S08-1-4 (J1) and S08-5-8 (J2)?
Splitting an 8-pin bus into two parallel 4-pin headers positioned on opposite sides of the SOIC-8 microcontroller allows the entire board to plug directly across the center gap of a standard breadboard like a DIP-8 IC. It also enables straight-out PCB routing from Pins 1–4 and Pins 5–8 without wrapping traces around the chip or adding extra vias.

4) Why Select 2.0mm PCB Thickness and ENIG Gold Finish?
Standard 1.6mm PCBs are slightly thinner than a commercial USB-A plug tongue, which can cause a loose fit or intermittent contact inside a female USB port. Increasing the FR4 core thickness to achieve a 2.0mm stackup provides a snug, reliable mechanical friction fit, while the ENIG gold surface finish prevents copper pad oxidation and resists scratching from keys and repeated plug cycles.

### Outputs:

<img width="1600" height="769" alt="WhatsApp Image 2026-11-12 at 21 19 33" src="https://github.com/user-attachments/assets/6c2dbb14-b135-4d91-8158-9457b153f979" />

<img width="1600" height="810" alt="WhatsApp Image 2026-11-12 at 21 19 33 (1)" src="https://github.com/user-attachments/assets/cdc072ab-59b9-4694-9f87-aaa00485d39b" />

<img width="1600" height="821" alt="WhatsApp Image 2026-11-13 at 14 20 38" src="https://github.com/user-attachments/assets/3048b70e-8d77-44e1-b4e6-fda873c1fa1f" />

<img width="1336" height="744" alt="WhatsApp Image 2026-11-13 at 14 31 54" src="https://github.com/user-attachments/assets/06b17067-16b4-4ba5-b088-40dc85e172d4" />

<img width="1600" height="805" alt="WhatsApp Image 2026-11-13 at 14 33 56" src="https://github.com/user-attachments/assets/b42fbb26-082e-4c23-b1cf-af966d02d925" />



