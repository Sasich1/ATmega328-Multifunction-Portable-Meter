# Circuit design

[Overview](../README_EN.md) · [Русский](hardware.md)

## Instrument block diagram

![Instrument block diagram showing USB and battery power, four measurement modes, MCU inputs, display, sound and the link to the computer](../assets/instrument-block-en.svg)

<a name="power"></a>

## Automatic USB / Li-Pol source selection

![Original schematic extract showing USB+, diode VD1, transistor VT1, gate pull-down R4, battery GB1 and the VIN+ output](../assets/power-path.png)

*VD1 and VT1 connect the two sources to VIN+. The load switch SA1/VT2 is downstream of this node. The TP4056 charger has a separate connection to USB+.*

The instrument automatically changes power sources as USB is connected or disconnected. This behaviour was verified during hardware tests.

| Operating condition | Power path |
| --- | --- |
| USB connected | USB+ supplies VIN+ through Schottky diode VD1 (1N5819). A separate branch supplies the TP4056 battery charger. |
| USB disconnected | The Li-Pol cell GB1 supplies VIN+ through the battery branch containing VT1 (AO3480A). R4 (100 kΩ) connects the gate to ground. |
| Instrument switched off, USB connected | SA1 controls the load switch VT2 between VIN+ and VIN_SW. The TP4056 remains connected to USB+, allowing the battery to charge while the instrument is off. |

VIN_SW feeds the MT3608 boost converter, which supplies the nominal 5.1 V rail. An AMS1117-3.3 regulator provides a separate 3.3 V rail for the sensors.

**Battery monitoring.** Divider R7/R8 samples BAT+ upstream of the converter. As the cell discharges, the ADC input voltage falls even while the MT3608 maintains a steady 5.1 V output.

[Microchip AN1149, Fig. 2](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/01149c.pdf#page=2) illustrates the principle of separate paths for charging the battery and powering the load. The example uses a different charger.

> **(ADD OSCILLOSCOPE CAPTURE OF USB CONNECTION AND DISCONNECTION)**  
> CH1: USB+ after FU1. CH2: the 5.1 V rail at C6. Capture both transitions under the same load and mark the minimum output voltage during each transition.

<a name="analog"></a>

## Tachometer and encoder pulse shaping

As the edge of a reflective mark crosses the infrared spot, the phototransistor voltage changes gradually. Noise near a single switching threshold can produce a second edge. If the extra edge passes the firmware filter, the measured period decreases and the calculated speed rises. External positive feedback around the LM393 creates hysteresis, setting different thresholds for rising and falling signals.

![LM393 tachometer and encoder channels](../assets/comparator.png)

*DA4A processes the reflected signal from the shaft mark. DA4B detects interruptions of the encoder beam. Each channel has an independent threshold adjustment.*

| Function | Tachometer (DA4A) | Encoder (DA4B) |
| --- | --- | --- |
| Inverting input | TACHO_SIG, pin 2 | ENC_SIG, pin 6 |
| Threshold adjustment | R20, 10 kΩ | R25, 10 kΩ |
| Positive feedback | R21, 100 kΩ | R23, 100 kΩ |
| Pull-up to 5.1 V | R17, 10 kΩ | R24, 10 kΩ |
| Output to MCU | TACHO_PULSE, pin 1 → INT0 | ENC_PULSE, pin 7 → INT1 |

When the input rises above the upper threshold, the output transistor pulls the line low. Feedback lowers the reference voltage at the non-inverting input. The output returns high only when the signal falls below this new threshold.

[TI SBOA219, p. 1](https://www.ti.com/lit/an/sboa219/sboa219.pdf#page=1) compares the response to a noisy input with and without hysteresis. The [LM393 datasheet, §6.1](https://www.ti.com/lit/ds/symlink/lm393.pdf#page=17) describes the open-collector output stage. R17 and R24 pull the respective outputs high when the transistors turn off.

> **(ADD OSCILLOSCOPE CAPTURE OF ONE REFLECTIVE MARK PASSING THE SENSOR)**  
> CH1: TACHO_SIG at DA4A pin 2. CH2: TACHO_PULSE at pin 1. Show both edges on a common time axis and mark the input voltage at each transition.

> **(ADD PHOTO OF THE TACHOMETER HEAD AND THE REFLECTIVE MARK ON THE SHAFT)**

The reflective method is based on [AlexGyver’s tachometer](https://github.com/AlexGyver/tachometer).

<a name="wheel"></a>

### Digital measuring wheel

As the meter rolls along a surface, the wheel turns a toothed disk on the same axle. The rim passes through optical sensor U1 on the [breakaway encoder board](pcb_EN.md#mechanics). Each slot lets infrared light from the LED reach the phototransistor (PT). The next tooth blocks the beam.

![Measuring wheel, two disk positions in the sensor and ENC_PULSE waveform](../assets/encoder-en.svg)

*The red dot on the left marks the beam position. The two views on the right show the beam across the disk. The waveform below is illustrative.*

Comparator DA4B converts changes in `ENC_SIG` into `ENC_PULSE` pulses at INT1. Each passing tooth produces one count. R25 sets the threshold and R23 provides hysteresis.

**Converting pulses to millimetres.** If the wheel travels a distance `L` per revolution and produces `N` pulses, each pulse represents `L / N`. After `k` pulses, travel is `s = k × L / N`. At pulse frequency `f`, linear speed is `v = f × L / N`.

For example, a 120 mm circumference and 12 pulses per revolution give 10 mm per pulse. With no slip, 35 pulses represent 350 mm of travel. These values illustrate the calculation. A single channel measures total travel, so rolling backwards also increases the count.

When held against a rotating shaft, the wheel measures its surface speed. [Pulse timing in firmware](firmware_EN.md#resources)

> **(ADD PHOTO OF THE WHEEL ATTACHMENT FROM THE SIDE SHOWING THE AXLE AND DISK IN THE SLOT OF U1)**

> **(ADD OSCILLOSCOPE CAPTURE OF THE ENCODER SIGNALS)**  
> CH1: ENC_SIG. CH2: ENC_PULSE at INT1. Show several consecutive slots and mark the interval between two rising edges.

<a name="interfaces"></a>

## I²C level shifting and USB–UART backfeed protection

**I²C bus.** SDA and SCL each use a BSS138 stage with a pull-up to the local supply on each side. At idle, the AVR side reaches 5.1 V and the sensor side reaches 3.3 V. Either side can pull the line low. During a write, the MCU sends the byte and the sensor pulls SDA low on the ninth clock to acknowledge it. [I²C level shifting, AN10441](https://assets.nexperia.com/documents/application-note/AN10441.pdf)

The ninth clock is particularly useful for observing the change of transmitter on SDA. [NXP UM10204, §3.1.6](https://www.nxp.com/docs/en/user-guide/UM10204.pdf#page=10) defines the ACK and NACK timing.

> **(ADD OSCILLOSCOPE CAPTURE OF SDA ON BOTH SIDES OF THE LEVEL SHIFTER)**  
> CH1: SDA on the AVR side. CH2: SDA on the sensor side. Display the same byte on both channels and label the high levels. Include SCL on a third channel if available to identify ACK.

**UART line.** USB supplies the CH340N bridge. With the cable disconnected, the battery-powered AVR can still hold TX high. A direct connection to RXD could then feed current into the unpowered bridge.

Schottky diode VD3 in the **MCU TX → bridge RXD** path passes a low level to RXD. Pull-up resistor R12 on the USB+ side supplies the high level while USB is connected. With USB disconnected, the diode blocks current from the high TX output into RXD.

[TI SCDA015, Fig. 1](https://www.ti.com/lit/ab/scda015c/scda015c.pdf#page=1) illustrates how an active signal can feed an unpowered device through an input protection diode.
