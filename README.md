# Acapulco Gold–Style Guitar Distortion Pedal

An Altium design for a compact, high-gain guitar distortion pedal inspired by the Acapulco Gold circuit. The audio path uses two cascaded **LM386N-4** amplifier stages, with a 9 V supply, input/output connections, and a logarithmic volume control. A separate 3PDT footswitch board is included in the repository.

The main PCB is approximately **51.7 × 26.9 mm**, sized for a 125B-style enclosure. The repository contains the schematic, PCB layout, Altium project, and manufacturing CAM job files.

## Design

The schematic shows the two LM386 stages and their surrounding coupling, gain, bias, and filtering components. The PCB layout places both amplifier stages and the enclosure-facing connections on one board.

![Acapulco-style distortion pedal schematic](docs/images/pedal-schematic.jpg)

## PCB views

**Routed board**

![Routed two-layer distortion pedal PCB layout](docs/images/pedal-pcb.jpg)

**3D assembly preview**

![3D preview of the assembled distortion pedal PCB](docs/images/pedal-3d.jpg)

These are CAD views of the design, not photographs of a manufactured or tested pedal.

## Bill of materials

- [Download the supplied BOM CSV](BOM.csv)
- [View the supplied BOM screenshot](docs/images/pedal-bom-preview.jpg)

The source export contains conflicting descriptions and part-number fields for a few entries (including the pot and resistor rows). Treat it as a draft and verify every value and footprint against the schematic before ordering parts.

## Project files

- [Main schematic](AcapulcoSchem.SchDoc)
- [Main PCB](AcapulcoPCB.PcbDoc)
- [3PDT footswitch schematic](3PDT_Board.SchDoc)
- [Altium project](Acapulko_Guitar_Pedal.PrjPcb)
- [Gerber CAM job](Acapulko_Gerber.Cam)
- [NC drill CAM job](Acapulco_NC.Cam)
