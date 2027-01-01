# fc-v0: STM32F405 Flight Controller

A flight controller reads a drone's motion sensors and adjusts its
motors to keep it stable. I am designing one in KiCad to learn the
full hardware cycle, from reading datasheets to testing a real board.

**Status:** all schematic sheets are drawn. Footprint assignment and
final ERC review are in progress, PCB layout comes next. The board
has not been built or tested yet.

## Architecture

| Block | Choice |
| --- | --- |
| MCU | STM32F405RGT6 |
| IMU | ICM-42688-P on SPI1 |
| Flight log memory | W25Q128JVS on SPI2 |
| Power | 2–4S LiPo to 5 V and 3.3 V |
| Planned I/O | motor outputs, UART, USB-C |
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

![MCU schematic](fc-v0/fc-v0-MCU2.png)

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

## Memory

![Memory schematic](fc-v0/fc-v0-MEM3.png)

- 128 Mbit (16 MB) SPI NOR flash for flight logs, with 100 nF
  decoupling.
- A separate SPI2 bus, so logging does not compete with the IMU.
- A 10 kΩ pull-up keeps CS inactive while the MCU is in reset.
- WP and HOLD are tied to 3.3 V, as quad mode is not used.

## I/O

![I/O schematic](fc-v0/fc-v0-IO.png)

- USB-C (USB 2.0) with 5.1 kΩ resistors on CC1 and CC2.
- An SS14 Schottky diode stops the board's 5 V rail from feeding
  back into the computer.
- Four motor signals (M1–M4) on TIM8, on a 6-pin ESC connector.
- Two UARTs with 5 V and ground, for a receiver and GPS.


## Known limitations

- The SMBJ18A clamps at about 29 V, close to the buck converter's
  30 V absolute maximum.
- There is no low-battery cutoff, since EN is left floating.
- USB has no ESD protection yet.
- The ESC connector pinout must be matched to the chosen ESC.
- On USB power alone, 5 V may feed back through the buck converter
  to the battery input. This needs checking during bring-up.

## Errors found during design review

- A capacitor shorted by a wire, and another placed in series with VIN.
- The TVS diode installed backwards.
- EN pulled up to the battery, above its rating.
- A voltage divider that shorted the battery to ground.
- VCAP capacitors ten times too large, and a 4.7 nF capacitor where
  4.7 µF was needed.
- A CS pull-up resistor placed in series with the signal.
- 5 V wired to the ESC connector, where it could meet another supply.
## Roadmap

- [x] Power schematic
- [x] MCU, IMU and memory schematics
- [x] I/O schematic
- [ ] Footprints and final ERC
- [ ] 4-layer layout and DRC
- [ ] Assembly, bring-up and measurements