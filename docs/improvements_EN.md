# First PCB revision and plans for the next board

[Overview](../README_EN.md) · [Русский](improvements.md)

Two issues surfaced during assembly. The MPU-6050 could not be mounted successfully, and the power filters required substitute capacitors to fit the PCB footprints. Both issues inform the next revision.

## Mounting the MPU-6050

The first board used an existing QFN-24 footprint. The pads barely extended beyond the package outline, making it difficult to check alignment and inspect solder joints during manual assembly. The exact cause of the mounting failure remains undetermined.

**Impact.** The `LEVEL` mode has not been tested on the first board. The screen shown in the overview illustrates the user interface.

**Option for the next revision.** A separate, rigidly mounted sensor module would allow replacement without reworking the main PCB. The module orientation relative to the reference surface matters for a level. The mounting drawing should identify the sensor axes, with zero calibration performed after assembly.

[InvenSense, MPU-6000/MPU-6050 Product Specification, package drawing](https://invensense.tdk.com/wp-www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf#page=41)

## Input and output filter capacitors

The schematic specifies 22 µF electrolytic capacitors for both filters. Ceramic capacitor footprints were selected by mistake during layout. The first board was assembled with 10 µF ceramic capacitors instead.

Two properties matter here. DC bias can reduce the effective capacitance of multilayer ceramic capacitors. Some regulators are also sensitive to equivalent series resistance (ESR). Assessing the effect on ripple and stability requires the specific component data and measurements under load.

**Next revision.** The selection process will include checking capacitance and ESR requirements for each circuit against the manufacturer's documentation, then verifying package dimensions, lead spacing and polarity on the assembly drawing.

[DC bias and capacitance, Murata](https://www.murata.com/en-eu/support/faqs/capacitor/ceramiccapacitor/char/0005) · [Capacitor selection for LDOs, Analog Devices AN-1099](https://www.analog.com/en/resources/app-notes/an-1099.html)

## Test points and diagnostics

Troubleshooting an optical channel involves three events. The receiver responds to the mark, the comparator produces an edge and the microcontroller registers a pulse. Probing both sides of the comparator will show the first two events on a single scope capture. The proposed test points for the next revision are listed below.

| Circuit | Test points | Observation |
| --- | --- | --- |
| Tachometer | `TACHO_SIG`, `TACHO_PULSE` | Voltage change as the mark passes and the corresponding LM393 output edge |
| Encoder | `ENC_SIG`, `ENC_PULSE` | Optical sensor signal and output pulses as the disk moves |
| Power | `BAT+`, `VIN_SW`, 5.1 V and 3.3 V on the first schematic | Location of voltage dips during load changes |
| I²C bus | `SDA`, `SCL` | Sensor transactions and idle line levels |

Each group of test points will have a nearby ground connection for the probe. [LM393 pulse shaping](hardware_EN.md#analog)

The next revision will distinguish firmware programming, main loop activity and individual circuit faults. Toggling an LED at the end of the main loop indicates continued execution of that loop. Sensor health requires separate checks. For example, an I²C diagnostic can distinguish a missing response from an unexpected device ID when the sensor exposes an identification register.

## Silkscreen and assembly

The planned silkscreen will identify the display and joystick outlines, pin 1 and pin functions on the mounting side. Labels beside the connectors should remain visible after installation.

## Microcontroller selection

On the first board, [paged OLED rendering](firmware_EN.md) reduced the frame buffer from 1024 to 128 bytes. The next revision targets more memory for the user interface and diagnostics. STM32 and ESP32 devices are under consideration. Selection criteria include Flash and SRAM headroom, hardware timer capture, power consumption and input compatibility with the measurement channels. No specific part has been selected.
