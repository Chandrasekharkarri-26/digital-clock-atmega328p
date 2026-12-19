# Digital Clock

A fabricated and tested digital clock built around the **ATmega328P** microcontroller and **DS3231** real-time clock, driving 7-segment displays through **MAX7219** display drivers. Designed in KiCad, manufactured from Gerbers, assembled and verified working.

Electronic System Design course project, IIT Bhubaneswar.
**Team (Group 06):** Mohith, Chandra Sekhar Karri, Sai Mokshith, Kouhik

![Assembled prototype](images/prototype.jpg)

## System architecture

- **ATmega328P** — main controller, firmware flashed via AVR ISP header
- **DS3231 RTC** — accurate timekeeping and calendar, read over **I2C**
- **3 × MAX7219** — 7-segment display drivers, driven over **SPI**, multiplexing digits onto CC56-12CGKWA displays
- **AMS1117-5.0** regulator and direct +5 V Micro-USB power distribution
- **Push buttons** — SET, UP, DOWN and MODE for manual time and mode adjustment

![Architecture](images/architecture.png)

## Repository contents

- `hardware/` — KiCad schematic (`digital_clock.kicad_sch`) and PCB layout (`digital_clock.kicad_pcb`)
- `gerbers/` — fabrication outputs: copper, mask, paste, silkscreen, edge cuts, drill file and job file
- `docs/project-report.pdf` — full project report
- `images/` — architecture, schematic, PCB layout and assembled prototype

| Schematic | PCB layout |
| --- | --- |
| ![Schematic](images/schematic.jpg) | ![PCB layout](images/pcb-layout.jpg) |

## Verification

- Firmware flashed to the ATmega328P via the AVR ISP header
- I2C communication with the DS3231 verified; accurate timekeeping and calendar updates confirmed
- SPI interfacing to all three MAX7219 drivers verified with stable, uniform display illumination
- Push-button time/mode adjustment tested responsive with correct display updates
- +5 V USB power distribution verified across the board

## Skills demonstrated

Embedded C / AVR · I2C and SPI interfacing · RTC integration · KiCad schematic capture · PCB layout · Gerber generation · board fabrication and bring-up · hardware debugging
