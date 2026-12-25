# fc-v0: STM32F405 Flight Controller

## About the project

A flight controller is the board that reads a drone's sensors and
drives its motors. I'm designing my own to learn the whole hardware
cycle: choosing parts from datasheets, drawing schematics, laying
out a PCB, and testing the real board.

**Planned architecture:**

- **MCU:** STM32F405RGT6
- **Power:** 2–4S LiPo input, 5 V and 3.3 V rails
- **Sensors:** IMU (gyroscope and accelerometer)
- **Storage:** onboard memory for flight logs
- **I/O:** motor outputs, UART, USB-C, SWD for programming
- **PCB:** 4 layers, SMD assembly at JLCPCB

`IMU`, memory and I/O parts are not selected yet.

A 4 layer flight controller Im designing in kicad to learn engineering

**Status:** power schematic complete ERC clean. MCU sheet in progress.

![Power schematic](fc-v0/fc-v0-Power.svg)

## Power design

2–4S LiPo -> 5 V buck (TPS54302) -> 3.3 V LDO (AP2112K)

Decision  ||   Reason
------------------------
R2 = 100 kOm, R3 = 13.3 kOm || because its closer to perfect 5.0V in the datasheet.
15 µH inductor || 0.59 A ripple, 3.3 A peak at 16.8 V in, 3 A load
EN pin floating || rated for 7 V max , below battery voltage
47kOm / 10 kOm divider || scales 16.8V down to 2.95 V for the ADC

**Known limitation:** the SMBJ18A clamps at about 29 V, close to
the buck's 30 V absolute maximum

## Mistakes I caught in review

- An input capacitor was shorted by a wire across its terminals.
- EN was pulled up to the battery, above its 7 V rating.
- My first voltage divider shorted the battery to ground.




## Roadmap

- [x] Power schematic and footprints
- [ ] MCU, IMU, memory and I/O schematics
- [ ] 4-layer layout and DRC
- [ ] Assembly, bring-up and measurements
