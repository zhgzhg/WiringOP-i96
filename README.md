# WiringOP for the Orange Pi i96

WiringPi for the Orange Pi i96 (RDA8810PL): the C library, the device library and the `gpio` tool. It works with Linux 3.10 of the vendor's images and with Linux 6.18 of the [Legendary image](https://github.com/zhgzhg/Legendary-OrangePi-i96).

## Build and install

```sh
sudo apt install gcc make
sudo ./build clean
sudo ./build OrangePi_i96
gpio readall
```

`sudo ./build uninstall` removes it. Link own programs with `-lwiringPi`, and with `-lwiringPiDev` for the device library.

## Pins

All signals have 2.8 V. Do not connect 3.3 V or 5 V outputs to them. Pins 1 and 2 are at the end of the header next to the micro USB port.

"wPi" is the default number in programs and in `gpio`. `gpio -g` and `wiringPiSetupGpio()` take the GPIO number, `gpio -1` and `wiringPiSetupPhys()` the pin number.

| wPi | GPIO | Function | Pin | Pin | Function | GPIO | wPi |
|----:|-----:|----------|----:|:----|----------|:-----|:----|
|    |     | GND | 1 | 2 | GND | | |
| 29 | 40 (B8) | UART2 CTS | 3 | 4 | power button | | |
| 26 | 104 (C8) | UART2 TX | 5 | 6 | reset | | |
| 27 | 103 (C7) | UART2 RX | 7 | 8 | SPI2 CLK | 2 (A2) | 12 |
| 28 | 41 (B9) | UART2 RTS | 9 | 10 | SPI2 DI | 4 (A4) | 14 |
| 20 | 14 (A14) | UART1 TX | 11 | 12 | SPI2 CS | 6 (A6) | 15 |
| 21 | 102 (C6) | UART1 RX | 13 | 14 | SPI2 DO | 3 (A3) | 13 |
| 10 | 0 (A0) | I2C2 SCL | 15 | 16 | I2S LRCK | 10 (A10) | 17 |
| 11 | 1 (A1) | I2C2 SDA | 17 | 18 | I2S BCK | 9 (A9) | 16 |
| 24 | 38 (B6) | I2C3 SCL | 19 | 20 | I2S DO | 13 (A13) | 19 |
| 25 | 39 (B7) | I2C3 SDA | 21 | 22 | I2S DI | 11 (A11) | 18 |
| 0 | 15 (A15) | GPIO | 23 | 24 | GPIO | 20 (A20) | 1 |
| 2 | 56 (B24) | GPIO | 25 | 26 | GPIO | 66 (D2) | 3 |
| 23 | 67 (D3) | GPIO | 27 | 28 | GPIO | 22 (A22) | 22 |
| 4 | 30 (A30) | GPIO | 29 | 30 | GPIO | 29 (A29) | 5 |
| 6 | 28 (A28) | GPIO | 31 | 32 | GPIO | 27 (A27) | 7 |
| 8 | 26 (A26) | GPIO | 33 | 34 | GPIO | 25 (A25) | 9 |
|    |     | 2.8 V | 35 | 36 | not connected | | |
|    |     | 5 V | 37 | 38 | not connected | | |
|    |     | GND | 39 | 40 | GND | | |

The three green LEDs on the board have numbers too, 30 plus the number in their name. Soft PWM can dim them:

| LED | wPi | GPIO |
|-----|----:|------|
| LED2 | 32 | 126 (C30) |
| LED3 | 33 | 125 (C29) |
| LED5 | 35 | 101 (C5) |

- **Pins 11 and 13 belong to the Bluetooth chip.** The chip drives pin 13, so never make it an output. With pin 23 at 1, the serial port cannot send to the chip, so Bluetooth stops.
- `pinMode()` switches a pin to GPIO, also when SPI, I2C or a serial port uses it. That device then does not work until the next start. `gpio readall` shows the pins of such devices as `ALT0`.
- Pins 24 and 28 to 34 have a power supply of their own. Without it they always read 0. Both kernels switch it on at the start.

## What works

| | |
|---|---|
| Read, write, `digitalWriteByte()` | all 30 GPIO pins, 0.25 microseconds for one write |
| `wiringPiISR()`, `gpio wfi` | Pins 26 and 27 have interrupts. Pins 8, 10, 12, 14, 15, 17, 19 and 21 have them too, if SPI and I2C are not in use. The library reads all other pins every millisecond and misses shorter pulses. |
| Soft PWM, soft tone | on all GPIO pins, soft PWM also on the LEDs |
| SPI | `wiringPiSPISetup(0, speed)` with Linux 6.18, on `/dev/spidev0.0`. With Linux 3.10 the library opens `/dev/spidev1.0`, but in a test no signal reached the pins. |
| I2C | `wiringPiI2CSetup()` uses I2C2 (pins 15 and 17), `/dev/i2c-1`. I2C3 (pins 19 and 21) is `/dev/i2c-2`, for `wiringPiI2CSetupInterface()`. With Linux 3.10, `gpio i2cdetect` lists 30 to 37 and 50 to 5f even if nothing is connected. |
| Devices on SPI, I2C or GPIO | as with the original library, for example `sr595Setup()` or `mcp23017Setup()` |

The chip has no hardware PWM, clock output, analog input or pull resistor control on these pins.

Access to the pins needs root. `gpio` is installed with the necessary rights. Programs without them can use `gpio export` and `wiringPiSetupSys()`. Linux 6.18 does not export pins that SPI, I2C or a serial port uses.

## Registers

| Bank | GPIO numbers | Registers | Function of the pins (1 = GPIO) |
|------|--------------|-----------|------------------|
| A | 0 to 31 | 0x20930000 | 0x11A0900C |
| B | 32 to 63 | 0x20931000 | 0x11A09010 |
| D | 64 to 95 | 0x20932000 | 0x11A09014 |
| C | 96 to 127 | 0x11A08000 | 0x11A09008 |

The registers of a bank: 0x00 direction (1 = input), 0x04 make output, 0x08 make input, 0x0C level, 0x10 set to 1, 0x14 set to 0.

## History

The code for the i96 comes from the vendor's Debian image. [JYKeith123](https://github.com/JYKeith123/WiringPi) made the first pins work and wrote down how the numbers and registers fit together.

## README of the original WiringPi

Please note that the official way to get wiringPi is via git from
git.drogon.net and not GitHub.

ie.

  git clone git://git.drogon.net/wiringPi

The version of wiringPi held on GitHub by "Gadgetoid" is used to build the
wiringPython, Ruby, Perl, etc. wrappers for these other languages. This
version may lag the official Drogon release.  Pull requests may not be
accepted to Github....

Please see

  http://wiringpi.com/

for the official documentation, etc. and the best way to submit bug reports, etc.
is by sending an email to projects@drogon.net

Thanks!

  -Gordon
