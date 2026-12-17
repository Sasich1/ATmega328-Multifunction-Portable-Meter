# ATmega328P firmware

[Overview](../README_EN.md) · [Русский](firmware.md)

<a name="resources"></a>

## Pulse timing and external interrupts

The C++ firmware uses external interrupt INT0 for the reflective head and INT1 for the external encoder. Each interrupt handler reads Timer1 when an edge arrives. RPM calculation, sensor polling and display updates run in the main loop, so pulse timing does not depend on when the loop next polls the inputs.

### Extending Timer1 to 32 bits

At a clock frequency of 16 MHz and a prescaler of 8, Timer1 advances at 2 MHz. Each tick represents **0.5 µs**. The 16-bit counter wraps every **32.768 ms**. At 300 rpm with a single mark per revolution, consecutive edges are **200 ms** apart, spanning several timer overflows.

A software overflow counter provides the upper word of each 32-bit timestamp. An optical edge can arrive just after the timer wraps but before the overflow handler updates the upper word. The timestamp routine checks both the overflow flag and the low word to account for that interval. Missing one wrap would introduce an error of 65,536 ticks.

In normal mode, hardware sets `TOV1` on the clock cycle when `TCNT1` wraps to zero. The timing is documented in the [ATmega328P datasheet, p. 100](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf#page=100).

### Rotational speed and travel

For each channel, the firmware accumulates the number of accepted periods and their total duration. It rejects premature edges and uses the first edge after a long pause as a new timing reference. Before each calculation, it briefly disables interrupts to copy and reset both accumulators together. It performs the division after interrupts resume.

The following C++ example shows the calculation for a valid measurement. `periodCount` counts complete periods, `elapsedTicks` is their total duration in Timer1 ticks, and `marksPerTurn` is the number of marks or slots per revolution. All three values must be positive.

```cpp
constexpr float ticksPerSecond = 2000000.0f;
const float pulseHz = periodCount * (ticksPerSecond / elapsedTicks);
const float rpm = 60.0f * pulseHz / marksPerTurn;
```

**Calculation example.** Five consecutive edges delimit four periods. At 0.5 µs per tick, 40,000 ticks span 20 ms. The pulse frequency is 4 / 0.020 = 200 Hz. With two marks per revolution, this corresponds to 60 × 200 / 2 = **6,000 rpm**.

### Measuring wheel calibration

The [external encoder](pcb_EN.md#mechanics) produces one pulse per slot. With wheel diameter `D` in metres and `Z` slots, each pulse represents `π × D / Z` metres. Multiplying by pulse frequency gives speed in m/s. Multiplying by total pulse count gives travel in metres.

A 1% error in the effective wheel diameter introduces a 1% scale error in both readings, assuming no slip. Shaft speed in rpm depends on the slot count and pulse timing alone.

## OLED page buffer

A monochrome 128 × 64 frame occupies **1,024 bytes**, half of the ATmega328P’s SRAM. The firmware renders eight rows at a time, sends the page to the OLED and reuses the same 128-byte buffer. Eight page transfers cover the display.

| Rendering method | Image buffer | Share of SRAM |
| --- | ---: | ---: |
| Full frame | 1024 bytes | 50% |
| One page | 128 bytes | 6.25% |

Page rendering frees **896 bytes** for the stack, sensor data and measurement state. A full refresh transfers 8 × 128 = 1,024 bytes of pixel data. Only one page needs to reside in SRAM at a time. [ATmega328P specifications, Microchip](https://www.microchip.com/en-us/product/ATmega328P)

## Controls, sensors and measurement log

The main loop polls the joystick, takes measurements and refreshes the display at separate intervals.

**Level.** An [external MPU-6050 module](improvements_EN.md#mpu) is planned for the first board. Hardware testing is pending. The proposed complementary filter uses the gyroscope to follow rapid rotation and the accelerometer to provide a gravity reference at rest. Linear acceleration can bias the tilt estimate during motion. [Analog Devices AN-1057](https://www.analog.com/en/resources/app-notes/2020/07/22/16/49/an-1057.html)

> **(ADD PHOTO OF THE LEVEL SCREEN WITH THE SENSOR CONNECTED, BOTH FLAT AND TILTED)**

**Rangefinder.** The firmware reads the VL53L1X through [Pololu’s library](https://github.com/pololu/vl53l1x-arduino). The [STMicroelectronics datasheet](https://www.st.com/resource/en/datasheet/vl53l1x.pdf) covers time-of-flight ranging and the field of view.

**Measurement log.** HOLD freezes the displayed value. A separate save action writes the result to a circular EEPROM log. Once the log is full, each new record replaces the oldest one. The `LOG` command exports records as CSV through the USB–UART bridge. [Microchip AVR101](https://ww1.microchip.com/downloads/en/appnotes/doc2526.pdf) describes how a circular buffer distributes writes across EEPROM locations.
