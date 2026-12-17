# First-generation modifications and plans for the next meter

[Overview](../README_EN.md) · [Русский](improvements.md)

## First generation: ATmega328P

<a name="mpu"></a>

### External MPU-6050 module

The MPU-6050 could not be mounted on the first board. The pads of the selected QFN-24 footprint barely extended beyond the package outline, making alignment and visual inspection difficult during manual assembly.

**Modification to the existing board.** An external MPU-6050 module will connect to the first board over I²C for `LEVEL` mode. The module needs a rigid mount relative to the reference surface so that it tilts with the instrument.

The `LEVEL` mode has not yet been tested on this board. The overview shows an example of the interface.

[InvenSense, MPU-6000/MPU-6050 Product Specification, Rev. 3.4, § 11.2, p. 41, QFN-24 package drawing](https://cdn.sparkfun.com/assets/a/4/6/8/e/MPU_6050.pdf#page=41)

> **(ADD PHOTO OF THE MPU-6050 FOOTPRINT IN CLOSE-UP)**

> **(ADD PHOTO OF THE EXTERNAL MPU-6050 MODULE MOUNTED AND WIRED TO THE FIRST BOARD)**

### Input and output filter capacitors

C4 and C5 filter the input of the MT3608 boost converter. C6 filters its output. The schematic calls for three 22 µF electrolytic capacitors, but the PCB footprints were selected for ceramic chips. The first board was assembled with 10 µF ceramic capacitors in all three positions.

| First board · 3D render | Original filter circuit |
| :---: | :---: |
| <a href="../assets/mt3608-detail.png"><img src="../assets/mt3608-detail.png" width="390" alt="MT3608, C4, C5, C6"></a> | <a href="../assets/mt3608-filters.svg"><img src="../assets/mt3608-filters.svg" width="390" alt="Input and output filters"></a> |

*The drawing shows only the filters. C4 and C5 are in parallel at VIN_SW. C6 connects to the 5.1 V output. The converter is shown as a block.*

> **(ADD PHOTO OF THE ASSEMBLED MT3608 SECTION SHOWING C4, C5 AND C6 IN CLOSE-UP)**

Two properties matter here. DC bias can reduce the effective capacitance of multilayer ceramic capacitors. Some regulators are also sensitive to equivalent series resistance (ESR). Assessing the effect on ripple and stability requires the specific component data and measurements under load.

[DC bias and capacitance, Murata](https://www.murata.com/en-eu/support/faqs/capacitor/ceramiccapacitor/char/0005) · [Capacitor selection for LDOs, Analog Devices AN-1099](https://www.analog.com/en/resources/app-notes/an-1099.html)

## Second generation

The next meter will retain the measurement principles of the first model and use a newly designed board with a different microcontroller platform. The sensor mounting arrangement is still open. The external MPU-6050 module is a modification to the existing ATmega328P board.

### Test points and diagnostics

Troubleshooting an optical channel involves three events. The receiver responds to the mark, the comparator produces an edge and the microcontroller registers a pulse. Probing both sides of the comparator will show the first two events on a single scope capture. The proposed test points for the next revision are listed below.

| Circuit | Test points | Observation |
| --- | --- | --- |
| Tachometer | `TACHO_SIG`, `TACHO_PULSE` | Voltage change as the mark passes and the corresponding LM393 output edge |
| Encoder | `ENC_SIG`, `ENC_PULSE` | Optical sensor signal and output pulses as the disk moves |
| Power | `BAT+`, `VIN_SW`, 5.1 V and 3.3 V on the first schematic | Location of voltage dips during load changes |
| I²C bus | `SDA`, `SCL` | Sensor transactions and idle line levels |

Each group of test points will have a nearby ground connection for the probe. [LM393 pulse shaping](hardware_EN.md#analog)

The next revision will distinguish firmware programming, main loop activity and individual circuit faults. Toggling an LED at the end of the main loop indicates continued execution of that loop. Sensor health requires separate checks. For example, an I²C diagnostic can distinguish a missing response from an unexpected device ID when the sensor exposes an identification register.

### Silkscreen and assembly

Component selection for the new instrument will include checking capacitance and ESR requirements for each circuit against the manufacturer's documentation, then verifying package dimensions, lead spacing and polarity on the assembly drawing.

The planned silkscreen will identify the display and joystick outlines, pin 1 and pin functions on the mounting side. Labels beside the connectors should remain visible after installation.

### Microcontroller selection

On the first board, [paged OLED rendering](firmware_EN.md) reduced the frame buffer from 1024 to 128 bytes. The next revision targets more memory for the user interface and diagnostics. STM32 and ESP32 devices are under consideration. Selection criteria include Flash and SRAM headroom, hardware timer capture, power consumption and input compatibility with the measurement channels. No specific part has been selected.
