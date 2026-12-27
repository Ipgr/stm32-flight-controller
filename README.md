# fc-v0: STM32F405 Flight Controller

A flight controller reads a drone's motion sensors and adjusts its
motors to keep it stable. I am designing one in KiCad to learn the
full hardware cycle, from reading datasheets to testing a real board.

**Status:** core power, MCU and IMU circuits are drawn and have
footprints (some still provisional). I/O and memory come next.
The board has not been built or tested yet.

## Architecture

| Block | Choice |
| --- | --- |
| MCU | STM32F405RGT6 |
| IMU | ICM-42688-P, connected over SPI |
| Power | 2–4S LiPo to 5 V and 3.3 V |
| Planned I/O | motor outputs, UART, USB-C |
| Planned storage | flight log memory |
| PCB | 4 layers, SMD assembly at JLCPCB |

## Power

![Power schematic](fc-v0/fc-v0-Power.png)

A TPS54302 buck converter produces 5 V, and an AP2112K LDO derives
3.3 V from it.

| Decision | Reasoning |
| --- | --- |
| Feedback: 100 kΩ / 13.3 kΩ | 5.08 V output (calculated) |
| 15 µH inductor | 0.59 A ripple and 3.3 A peak at 16.8 V input and 3 A load |
| EN left floating | Its 7 V rating is below battery voltage |
| Battery sense: 47 kΩ / 10 kΩ | 16.8 V becomes 2.95 V at the ADC |

## Microcontroller

![MCU schematic](fc-v0/fc-v0-MCU.png)

- 100 nF at each VDD and VBAT pin, plus 4.7 µF bulk capacitance.
- VDDA is filtered by a ferrite bead with 1 µF and 100 nF.
- 2.2 µF on each VCAP pin for the internal regulator.
- 8 MHz crystal with 15 pF load capacitors (to be checked against
  the selected part).
- SWD header for programming, and a BOOT button for USB DFU once
  USB-C is added.

## IMU

![IMU schematic](fc-v0/fc-v0-IMU.png)

The sensor uses SPI1 with a data-ready interrupt. VDD has 100 nF and
2.2 µF, VDDIO has 10 nF. Pin 9 is routed to the MCU so that frame
sync or an external clock can be tried later.

## Known limitations

- The SMBJ18A clamps at about 29 V, close to the buck converter's
  30 V absolute maximum.
- There is no low-battery cutoff, since EN is left floating.

## Errors found during design review

- A capacitor shorted by a wire, and another placed in series with VIN.
- The TVS diode installed backwards.
- EN pulled up to the battery, above its rating.
- A voltage divider that shorted the battery to ground.
- VCAP capacitors ten times too large, and a 4.7 nF capacitor where
  4.7 µF was needed.

## Roadmap

- [x] Power schematic
- [x] MCU core and IMU schematics
- [ ] I/O and memory schematics
- [ ] 4-layer layout and DRC
- [ ] Assembly, bring-up and measurements