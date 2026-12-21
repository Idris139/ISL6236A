ISL6236A Power-Supply PCB
Altium Designer PCB layout and manufacturing-output files for a power-supply board built around the ISL6236A power-supply controller from Intersil (now part of Renesas). The ISL6236A integrates two synchronous step-down PWM controllers, an LDO controller/regulator, reference outputs, gate-drive control, sequencing, and protection functions.
Board input naming: The positive input connection on this PCB is labelled V+. Use V+ when referring to the board-level input connection. The controller datasheet names the corresponding IC supply pin VIN (pin 6); VIN is the IC pin name, not the PCB connector label. Do not confuse the board input V+ with the IC's VCC or PVCC supply pins.

Controller: ISL6236A
The ISL6236A is a dual step-down switch-mode power-supply (SMPS) controller. Its two PWM channels use external power MOSFETs and inductors to implement synchronous buck converters. The device also includes an LDO function and two reference outputs.
Block / pin group	Datasheet function	Device-level capability
SMPS1	First synchronous buck controller	Adjustable output: 0.7 V to 5.5 V; fixed-mode options include 1.5 V or 5.0 V
SMPS2	Second synchronous buck controller	Adjustable output: 0.5 V to 2.5 V; fixed-mode options include 1.05 V or 3.3 V
LDO	Linear-regulator output	Fixed 3.3 V or 5.0 V, or adjustable output; up to 100 mA from the internal regulator, with a higher current capability in the specified BYP switchover condition
VREF3	3.3 V reference output	Up to 5 mA source current
REF	2.0 V reference output	Up to 50 µA source current
EN1 / EN2 / EN LDO	Independent enable controls	Enable/disable control for the two SMPS channels and LDO
POK1 / POK2	Open-drain power-good outputs	Indicate the respective SMPS output status
ILIM1 / ILIM2	Current-limit programming	Programmable current-limit threshold using the controller's MOSFET on-resistance sensing scheme
UGATE / LGATE, BOOT, PHASE	External MOSFET gate-drive interface	High-side and low-side gate-drive signals for the two buck stages
The values above describe the controller's datasheet capabilities. They are not a claim that every option is selected, enabled, or brought out as a separate board connector on this PCB. The actual rail setpoints, current capability, sequencing configuration, and switching frequencies depend on the board schematic, component values, and pin strapping.
Electrical reference information
Parameter	ISL6236A datasheet information
Input-voltage capability	4.5 V to 25 V, subject to the operating conditions and configuration stated in the datasheet
Absolute maximum at VIN	27 V relative to GND; this is an absolute-maximum rating, not a recommended operating voltage
SMPS1 output adjustment range	0.7 V to 5.5 V
SMPS2 output adjustment range	0.5 V to 2.5 V
LDO output	3.3 V / 5.0 V fixed options, or adjustable operation
Soft-start	1.7 ms typical
Switching-frequency selection	Set through TON; the datasheet lists SMPS1 options of 200 kHz or 400 kHz and SMPS2 options of 300 kHz or 500 kHz, depending on configuration
Operating temperature range	-40 °C to +100 °C
Important: The Gerber data does not establish the complete electrical configuration. The board's guaranteed input range at V+, output voltages, output-current ratings, thermal limits, and protection thresholds must be checked against the final schematic, BOM, and assembled hardware before power is applied. Do not use the 27 V absolute-maximum rating as a normal operating target.
PCB and fabrication data
The supplied Altium Gerber extension report identifies a six-copper-layer PCB. The board-outline Gerber describes a nominal 49.9 mm × 49.9 mm square outline.
Copper layers
PCB layer	Gerber file	Description
L1	PCB_Main.GTL	Top copper
L2	PCB_Main.GP1	Internal copper layer 2
L3	PCB_Main.G1	Internal copper layer 3
L4	PCB_Main.G2	Internal copper layer 4
L5	PCB_Main.GP2	Internal copper layer 5
L6	PCB_Main.GBL	Bottom copper
Additional manufacturing layers and reports
File	Description
PCB_Main.GTO	Top silkscreen / overlay
PCB_Main.GBO	Bottom silkscreen / overlay
PCB_Main.GTS	Top solder mask
PCB_Main.GBS	Bottom solder mask
PCB_Main.GTP	Top solder paste
PCB_Main.GBP	Bottom solder paste
PCB_Main.GM4	Board outline
PCB_Main.GM	Board profile
PCB_Main.apr	Gerber aperture information
PCB_Main.REP	Gerber generation report
PCB_Main.EXTREP	Gerber file-extension / layer mapping report
The Gerber headers identify Altium Designer 26.7.1 as the generation software. The extension report is dated 15 August 2026.
Repository contents and current limitations
The supplied release contains the Gerber artwork and Gerber-generation reports listed above, together with the ISL6236A datasheet. The following source/manufacturing items were not present in the supplied file set:
- Native Altium project and editable PCB source (.PrjPcb, .PcbDoc).
- Schematic source (.SchDoc).
- Bill of materials (BOM) and component-placement / pick-and-place file.
- NC drill outputs and drill-tool map (for example, PTH / NPTH drill files).
- A PCB stack-up specification defining finished board thickness, copper weights, dielectric materials, impedance requirements, and surface finish.
- A PCB design-rule-check (DRC) or electrical-rules-check (ERC) report for this PCB_Main design. The supplied .REP is a Gerber-generation report, not a DRC/ERC result.
The Gerber set therefore documents the copper, mask, paste, overlay, and board-profile artwork, but by itself is not a complete fabrication-and-assembly package. Export the missing drill data and provide the final stack-up and fabrication notes before submitting the board to a PCB manufacturer. Provide the BOM and placement data for assembly.
Design bring-up notes
1. Review the final schematic and BOM to confirm the circuit configuration and all IC pin connections.
2. Confirm the permitted input voltage at the PCB terminal labelled V+; check polarity and the return connection before applying power.
3. Verify the SMPS1, SMPS2, and LDO setpoints from their feedback and reference networks. Do not infer the selected outputs from the controller's list of supported modes.
4. Check external MOSFET, inductor, bootstrap-capacitor, input-capacitor, and output-capacitor ratings against the design requirements.
5. Check the EN, TON, SKIP, ILIM, POK, BYP, and reference-pin configurations against the ISL6236A datasheet.
6. Before normal operation, inspect for shorts, confirm ground continuity, and bring the board up using a current-limited bench supply while monitoring the input current, switching nodes, output rails, and component temperature.
Reference
- ISL6236A datasheet (Renesas / Intersil, FN6453, Rev. 3.00)
The datasheet describes the IC's supported functions and electrical limits. The actual PCB implementation must be verified from the design schematic, bill of materials, and assembled board.
