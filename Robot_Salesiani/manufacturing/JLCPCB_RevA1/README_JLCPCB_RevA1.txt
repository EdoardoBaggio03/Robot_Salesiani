Robot Salesiani Rev A.1 - JLCPCB production package (4 layers)
Board: Robot_Salesiani.kicad_pcb  95.0 x 84.0 mm, 1.6 mm, JLC04161H-7628 (L1 F.Cu 1 oz / L2 In1 GND 0.5 oz / L3 In2 power 0.5 oz / L4 B.Cu 1 oz)
KiCad 10.0.9 DRC on the published board, zones filled: 0 errors, 0 unconnected.
Remaining warnings: 2 silk_edge_clearance (ESP32 module outline at the antenna edge, by design),
4 silk_over_copper (SK6812MINI-012 pin-1 marks touching pad 1 - clipped by the fab), 2 lib_footprint_mismatch (D7, L1: board copies with trimmed silkscreen).

Files
- Robot_Salesiani_RevA1_JLC04161H-7628_gerbers.zip : Gerber X2 (F/In1/In2/B Cu, masks, paste, silk, Edge.Cuts) + Excellon drill (PTH+NPTH merged, mm) + job file
- BOM_JLCPCB.csv : Comment, Designator, Footprint, LCSC Part #, Quantity (210 placed parts, 74 lines; CN6 dock pads = DNP, M3 holes excluded)
- CPL_JLCPCB.csv : Designator, Mid X, Mid Y, Layer, Rotation from KiCad's own position export (page origin, Y up). NO rotation corrections applied.
- CPL_rotation_review.csv : every polarized / multi-pin part with its CPL rotation and where pad 1 sits seen from the top.

Order form (not in the files): 4 layers, 1.6 mm, impedance-controlled stackup JLC04161H-7628, outer 1 oz / inner 0.5 oz,
LeadFree HASL or ENIG, any mask colour. Via covering: tented (vias are 0.3/0.6 mm and 0.4/0.8 mm).
Min features used: track 0.20 mm, clearance 0.15 mm, via drill 0.30 mm / ring 0.15 mm, hole-to-hole 0.50 mm, copper-edge 0.30 mm
(JLCPCB 4-layer limits: 0.09/0.09 mm, via 0.15/0.25 mm, hole-to-hole 0.2 mm via / 0.45 mm pad, edge 0.2 mm).
USB D+/D-: 0.30 mm / 0.20 mm gap on L1 over In1 GND ~ 90 ohm (estimate) - confirm with JLCPCB's impedance calculator if you order impedance control.

Before ordering, check in JLCPCB's placement preview: D1-D4 (USBLC6 SOT-23-6), D5/D6/D9/D10 (SS54 SMA, cathode = pad 1), D7 (SMBJ7.0A),
LED1-LED4 (SK6812MINI-012), LED5/LED6 (0603), Q1/Q6 (SOT-23), U1 (ESP32-S3-WROOM-1, origin is not the pad centre: 3.8 mm offset),
U2, U3, U4, U5, U6 (mic, bottom port), U7, U8/U9 (DRV8873 HTSSOP-24), U13 (BQ25606 VQFN-24), U14/U16 (SOT-563), U15 (TPS61088 VQFN-HR),
SW7, USBC1 (origin offset 1.46 mm), F1-F3, and the THT connectors if JLCPCB assembles them.
