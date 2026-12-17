# PCB layout and mechanical design

[Overview](../README_EN.md) · [Русский](pcb.md)

<a name="mechanics"></a>

## Main board and three breakaway sections

The main board measures **48 × 134 mm** after separation. The three breakaway sections along its short edge form the optical baffle, external encoder board and rangefinder board. The panel is a two-layer design on **1.6 mm FR-4**, laid out in Altium Designer 24.

![Breakaway tabs and the three sections as seen from the component side](../assets/breakaway-detail.png)

*The horizontal rows of holes mark the tabs joining the strip to the main board. The two vertical pairs of rows separate the three parts.*

| Position in this view | Part | Mounting and purpose |
| --- | --- | --- |
| Left | Optical baffle | The projecting tab fits into the slot between infrared LED HL4 and phototransistor PD1. The baffle blocks the direct light path, allowing the receiver to detect light reflected by the mark. |
| Centre | Encoder board, U1 and XS4 | The slotted disk on the measuring wheel passes through the gap in optointerrupter U1. The operator can hold the wheel against a moving surface while keeping the display in view. |
| Right | Rangefinder board, DD4 and X1 | The five contacts at X1 mate with X2 on the main board. Mounting the board at 90° points the VL53L1X along the main board’s longitudinal axis while the OLED faces the operator. |

The panel produces a matched set for each instrument. The same fabrication process forms the electrical connections on two sensor boards and the outline of a mechanical light shield. The baffle requires no separate cutting operation. [Altium’s guide to breakaway tabs](https://resources.altium.com/p/mouse-bites-and-v-scores-how-depanelize-pcbs) explains how the drilled rows define the separation lines.

> **(ADD PHOTO OF THE THREE BREAKAWAY SECTIONS AND TABS IN CLOSE-UP)**

<a name="layout"></a>

## Placement on both sides

| Component side | Display side |
| :---: | :---: |
| <a href="../assets/pcb-component-side.png"><img src="../assets/pcb-component-side.png" width="320" alt="Component side"></a> | <a href="../assets/pcb-display-side.png"><img src="../assets/pcb-display-side.png" width="320" alt="Display side"></a> |

*Component side at left, display side at right. Both views keep the sensing end at the top. Open either image to inspect the reference designators.*

> **(ADD PHOTO OF THE BARE PCB, COMPONENT SIDE)**

> **(ADD PHOTO OF THE BARE PCB, DISPLAY SIDE)**

**Optical front end.** The slot between HL4 and PD1 accepts the baffle visible at the lower left of the component-side view. Comparator DA4 and threshold trimmers R20 and R25 sit next to the optical head. The switching converter DA2 and inductor L1 sit near the battery, away from the sensitive comparator inputs.

**Rangefinder aperture.** The 90° mounting angle sets the viewing direction. An opening in front of DD4 must clear both the emitter and receiver cones. [STMicroelectronics AN5231, Fig. 16](https://www.st.com/resource/en/application_note/dm00542648-cover-window-guidelines-for-the-vl53l1x-longdistance-ranging-timeofflight-sensor-stmicroelectronics.pdf#page=15) shows the two clearance zones for the VL53L1X.

**Display and battery.** The OLED occupies the opposite face of the board behind the sensor circuitry. The area marked *Battery zone* provides clearance for the cell, with the power components grouped along its edge.

<a name="routing"></a>

## Routing around the ATmega328P-AU

| Component placement | Top copper |
| :---: | :---: |
| <a href="../assets/mcu-placement.webp"><img src="../assets/mcu-placement.webp" width="390" alt="Component placement (DD1)"></a> | <a href="../assets/mcu-routing.png"><img src="../assets/mcu-routing.png" width="390" alt="Top copper (DD1)"></a> |

*Both views show the same area. The crystal ZQ1 sits below the lower left edge of DD1, between C10 and C9.*

The 45° orientation of DD1 lets traces leave the pads diagonally and turn onto the long axis of the board. Crystal ZQ1 and capacitors C9 and C10 sit next to the oscillator pins. The short connections keep the oscillator loop compact. [Microchip AVR042, §5.6](https://ww1.microchip.com/downloads/en/appnotes/atmel-2521-avr-hardware-design-considerations_applicationnote_avr042.pdf#page=16) covers resonator placement and shielding.
