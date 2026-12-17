# Izmeryalka (Измерялка) | Multifunction handheld meter

[Русский](README.md) · **English**

**Izmeryalka** combines an optical tachometer, a digital measuring wheel and a laser rangefinder. Developed on a tight schedule as a college course project, it uses a single ATmega328P to handle all three measurement methods and display the results on one OLED screen.

In a woodworking shop, the wheel can measure stock length while the rangefinder helps with room layout. In a teaching lab, the meter can be used to compare shaft speed with linear surface speed. Potential manufacturing applications include measuring drive speed without contact and tracking the length of material fed through a machine.

> **Under development.** An external MPU-6050 module is planned for the electronic level.

<p align="center">
  <a href="assets/pcb-perspective.png"><img src="assets/pcb-perspective.png" width="840" alt="Oblique CAD view of the board with the OLED and breakaway modules"></a>
</p>

*Altium Designer 3D model viewed from the display side. The sensor end is at the top. Three breakaway sections run along the bottom edge.*

> **(ADD PHOTO OF THE ASSEMBLED PCB FROM THE COMPONENT SIDE)**

## One panel, four parts

The 48 × 134 mm main board and three smaller parts are fabricated together. Perforated tabs hold the set together until separation.

![Component-side detail of the optical baffle, encoder and rangefinder on their breakaway tabs](assets/breakaway-detail.png)

*The component-side view shows the optical baffle on the left, the encoder in the centre and the rangefinder on the right.*

A slot between the emitter and receiver accepts the baffle. The encoder board is designed to sit beside the measuring wheel. The rangefinder board mounts at 90° to the main board so the sensor points along its length while the display faces the operator. [Panel layout and mounting details](docs/pcb_EN.md#mechanics)

## Measurement modes

![Examples of the TACHO, ENC, DIST and LEVEL screens](assets/display-modes.png)

| Mode | Measurement | How it works |
| --- | --- | --- |
| TACHO | Shaft speed | The optical head detects each passing mark. The meter accounts for the number of marks per revolution. |
| [ENC](docs/hardware_EN.md#wheel) | Wheel speed, surface speed and travel | The slotted disk produces a pulse train. Pulse frequency gives speed and the accumulated count gives travel. |
| DIST | Distance | The VL53L1X measures the round-trip time of light reflected by the target. |
| LEVEL | Pitch and roll | An [external MPU-6050 module](docs/improvements_EN.md#mpu) is planned for the first board. Hardware testing is pending. |

A short joystick press freezes the reading (HOLD). Moving the joystick up saves a record to EEPROM. The `LOG` command exports the log over USB as CSV.

> **(ADD PHOTO OF THE METER IN DIST MODE WITH THE OLED READING AND TARGET IN VIEW)**

## Selected engineering solutions

- **[Circuit design](docs/hardware_EN.md)**. USB and battery power paths, independent optical thresholds, I²C level shifting and USB–UART backfeed protection.
- **[PCB layout](docs/pcb_EN.md)**. Placement on both sides, separation of the optical front end from the switching converter and routing around the ATmega328P.
- **[Firmware](docs/firmware_EN.md)**. Timing across multiple Timer1 overflows and an OLED page buffer that saves 896 bytes of SRAM.
- **[Modifications and the next generation](docs/improvements_EN.md)**. External module for the first board, platform selection and planned diagnostics.

## Source files

The public documentation includes selected schematic and layout details and a firmware excerpt. The complete CAD project, PCB manufacturing files, original 3D models and full firmware source remain private.

[Author · Sasich1 / GLEBAS HARDWARE](https://github.com/Sasich1) · [Terms of use](LICENSE_EN)
