# sensor_distribution

## Schematic review (14 Dec 2026)

### Verdict

The schematic is a clean passive breakout and every signal goes where the firmware expects it. All 43 labels connect, nothing is shorted, and each STM32 pin in the firmware has a matching wire. The encoder supply (S1) and the CAN transceiver supply (S2) are confirmed correct. One real fix and one rename remain before layout:

1. **IMU net names (S4):** the IMU runs over UART with PS1 strapped at the sensor. Only the net names (SCL/SDA) and the I2C pull-ups R1/R2 need to change.
2. **CAN connector pin order (S15):** CAN\_1/CAN\_2 and the transceiver board's J2 have the same five signals in a different order. A straight cable puts 5 V on the transceiver's RX output and shorts the STM32's TX to ground.

### What was checked

The review covers `SDB.kicad_sch` at commit `4591049`. `SDB.kicad_pcb` is still empty, so there is no layout to review yet.

- **Firmware it must match:** [stm32\_zeuss](https://github.com/vismay5559/stm32_zeuss) at `d72e578`. The sources were `docs/PINOUT.md`, `nexus_first.ioc` (pin configuration), `enc_as5047p.c`, `contact.c` and `act_odrive.c`.
- **Method:** the netlist was extracted from the schematic file by script, because KiCad was not available. It has 24 parts and 18 nets, all 43 labels connect, and there are no single-use labels. The three PWR\_FLAGs are in place. KiCad's ERC was not run; run it and fix anything it reports.
- **Also checked:** the `can_nexus` ISO1042B transceiver board, from its Gerbers (S15).
- **Not covered:** the encoder harnesses and the IMU breakout wiring, which are not in this repo.

### Connector map

Every pin of the 18-pin `STM32` connector (JST PUD, S18B-PUDSS-1) has a firmware pin to go to. The STM32 pins and Nucleo headers come from `docs/PINOUT.md` and `nexus_first.ioc`. Which leg each line serves is assumed from the numbering, because the schematic does not say left or right (see S5).

| PUD pin | SDB net | STM32 pin and function | Nucleo header | On the SDB, goes to |
| --- | --- | --- | --- | --- |
| 1 | RX2 | PB5, FDCAN2\_RX (bus 1, right leg) | CN7-14 | CAN\_2 pin 5 |
| 2 | +3V3 | 3V3 rail | CN8-7 | all 3V3 loads |
| 3 | TX2 | PB6, FDCAN2\_TX (bus 1, right leg) | CN12-17, **morpho only** | CAN\_2 pin 4 |
| 4 | GPIO2 | PE4, R\_TOE (right foot) | CN11-48 | FOOT\_2 pin 2 |
| 5 | SDA | PD6, USART2\_RX (BNO085's TX) | CN9-4 | IMU1 pin 4 |
| 6 | SCL | PD5, USART2\_TX (BNO085's RX) | CN9-6 | IMU1 pin 3 |
| 7 | CS4 | PF5, enc\_cs\_r\_knee | CN7-20 | SPI\_RIGHT1 pin 7 |
| 8 | CS3 | PD14, enc\_cs\_r\_hip | CN7-16 | SPI\_RIGHT1 pin 6 |
| 9 | CS2 | PD15, enc\_cs\_l\_knee | CN7-18 | SPI\_LEFT1 pin 7 |
| 10 | CS1 | PF1, enc\_cs\_l\_hip | CN9-19 | SPI\_LEFT1 pin 6 |
| 11 | MISO | PB4, SPI1\_MISO | CN7-19 | both SPI connectors, pin 5 |
| 12 | MOSI | PD7, SPI1\_MOSI | CN9-2 | both SPI connectors, pin 4 |
| 13 | CLK | PB3, SPI1\_SCK | CN7-15 | both SPI connectors, pin 3 |
| 14 | GND | GND | CN8-11 | every GND |
| 15 | GPIO1 | PE2, L\_TOE (left foot) | CN11-46 | FOOT\_1 pin 2 |
| 16 | RX1 | PB8, FDCAN1\_RX (bus 0, left leg) | CN7-2 | CAN\_1 pin 5 |
| 17 | TX1 | PD1, FDCAN1\_TX (bus 0, left leg) | CN9-27 | CAN\_1 pin 4 |
| 18 | +5V | 5V rail (USB eFuse) | CN8-9 | CAN\_1/CAN\_2 pin 3, 5V\_OUT1 |

The outgoing connectors are all JST GH (1.25 mm):

- **CAN\_1, CAN\_2 (5 pins):** GND, 3V3, 5V, TX, RX.
- **IMU1 (4 pins):** GND, 3V3, SCL, SDA. R1/R2 (4.7k) pull SCL and SDA up to 3V3.
- **SPI\_LEFT1, SPI\_RIGHT1 (7 pins):** GND, 3V3, CLK, MOSI, MISO, CS hip, CS knee. R5–R8 (10k) pull each CS up to 3V3.
- **FOOT\_1, FOOT\_2 (2 pins):** GND, switch input. R3/R4 (10k) pull up to 3V3 and C1/C2 (100 nF) filter to GND.
- **3V\_OUT1, 5V\_OUT1 (2 pins):** GND and the rail.

PB6 reaches the Nucleo only through the ST morpho header CN12, which is not fitted from the factory. Solder CN12 before making the harness.

### Must fix before layout

- [x] **S1: encoder supply, closed.**
  The four AS5047P adapters run in 3.3 V mode, so +3V3 on SPI\_LEFT1 and SPI\_RIGHT1 is correct. One follow-up in the firmware repo: `docs/PINOUT.md` still describes the factory 5 V mode. Update it so the next harness isn't wired for 5 V.
- [x] **S2: CAN transceiver supply, closed.**
  Each ISO1042B board has its own isolated supply, so sending +3V3 and +5V on CAN\_1 and CAN\_2 is correct. On the bench, check the Nucleo's 5 V budget with both transceiver boards powered: it is a USB-limited eFuse rail, and LD9 must stay green.
- [ ] **S4: name the IMU lines for UART.**
  The IMU needs four lines: 3V3, GND, RX and TX. PS1 is strapped to 3V3 on the breakout, so the 4-pin IMU1 connector is enough. Two small changes remain:
  1. Rename SCL to `IMU_RX` (pin 3, the sensor's RX, driven by PD5) and SDA to `IMU_TX` (pin 4, the sensor's TX, read by PD6).
  2. Mark R1/R2 DNP. The 4.7k pull-ups do no harm on UART, but they suggest an I2C bus.

  If the cable plugs into the breakout's STEMMA QT socket, that socket is a JST SH (1.0 mm), not GH. Its pin order is GND, V+, SDA, SCL, so pins 3 and 4 must cross in the cable.
- [ ] **S15: the CAN connectors don't match the transceiver board's pin order.**
  The transceiver board (`can_nexus`, read from its Gerbers) has J2 as a 5-pin 2.54 mm header: 1 3V3, 2 TX (into the ISO1042's TXD), 3 RX (from RXD), 4 GND, 5 5V. CAN\_1 and CAN\_2 on the SDB are 1 GND, 2 3V3, 3 5V, 4 TX, 5 RX. With a straight cable, 5 V lands on the transceiver's RX output and the STM32's TX pin is shorted to GND.

  Reorder CAN\_1 and CAN\_2 to match J2: 1 3V3, 2 TX, 3 RX, 4 GND, 5 5V. Every cable is then a straight GH-to-2.54 mm lead, and nobody has to remember a crossover. The rest of the transceiver board is right: an isolated DC-DC (PS1) makes VCC2, GND2 is kept separate, and the CAN ESD diode returns to GND2.

### Should fix

- [ ] **S3: the 18-pin cable has only one ground. Test before adding wires.**
  Pin 14 is the only GND for 13 signals and all the 3V3 and 5V load current. This is a risk, not a confirmed fault: on a short Nucleo-to-SDB run, one ground can be enough. Test first: drive the motors and watch the encoder parity error counters and the IMU and CAN error counts.

  If they stay at zero, keep the harness. Make pin 14 the thickest wire in the bundle and strain-relieve it, because if it breaks every line loses its reference at once. If errors appear, move to a 22-pin PUD (S22B-PUDSS-1) with a GND beside CLK and MISO, the UART pair and each CAN pair. The Nucleo has spare GND pins for them (CN8-13, CN11-8/19/20/22).
- [ ] **S5: name everything by leg.** CAN\_1/CAN\_2, FOOT\_1/FOOT\_2, GPIO1/GPIO2 and CS1–CS4 don't say which leg they serve. In the firmware, bus 0 is the left leg, and the spring order is left hip, left knee, right hip, right knee. A swapped leg gives no error at all: the data just comes from the wrong joint. Rename the nets to match the firmware (`CAN_L_TX`, `FOOT_L`, `CS_L_HIP`, `CS_L_KNEE`, `CS_R_HIP`, `CS_R_KNEE`, and so on) and print L/R on the silkscreen at each connector.
- [ ] **S6: decouple the rails.** The board has no capacitor on +3V3 or +5V; C1/C2 belong to the foot switches. Add 10 µF + 100 nF on each rail at the STM32 connector, and 100 nF at each outgoing connector (SPI, IMU, CAN). The 100 nF at each encoder, which `PINOUT.md` asks for, still goes at the leg end.
- [ ] **S7: protect the lines that leave the board.** The encoder leads (0.5 m, foil-shielded) and the foot switch wires (0.7 m, twisted) run beside the motor cables, and nothing protects the STM32 pins on them. Add a low-capacitance TVS array at each SPI connector (5 signal lines each), and a 1 kΩ series resistor between each foot switch's RC node and its STM32 pin.
- [ ] **S8: series resistors on the SPI drive lines.** CLK and MOSI fan out from one STM32 pin into two 0.5 m legs. At 6.25 MHz, reflections on that split can double-clock the encoders. Fit 33 Ω in series on CLK and MOSI at the SDB (0 Ω is fine to start, but leave the footprint). If the parity error counters climb, these are the first values to tune, before lowering the SPI clock.
- [ ] **S9: room for later.** If the cable grows to 22 pins (S3), use the spare pins for the BNO085's INT and RST. RST allows a mode change without a power cycle, and INT allows faster reads later.
- [x] **S16: encoder cable shields, closed.**
  The foil is tied to the encoder's GND at the encoder end only, which is a valid single-point ground. Keep it unconnected at the SDB end, so ground current can't flow along the foil, and keep it clear of the signal pins at the connector.

### Housekeeping

- [ ] **S10:** no part has an MPN. Add them for the connectors, resistors and capacitors before making the BOM.
- [ ] **S11:** use `J1`–`J10` as references and move the names (CAN\_1, SPI\_LEFT1…) into the values or onto the silkscreen. KiCad, the BOM and the assembly house all expect a letter prefix.
- [ ] **S12:** 3V\_OUT1 and 5V\_OUT1 are spare outputs for future loads. Label each with its rail on the silkscreen, and keep anything plugged in within the Nucleo's rail budget (5 V is the USB-limited eFuse rail).
- [ ] **S13:** decide whether the M3 holes H1–H4 are tied to GND or left isolated, and say so in the schematic.
- [ ] **S14:** run KiCad's ERC and fix what it reports before starting the PCB.

**Already right:** the 10k pull-ups on all four chip selects keep the encoders deselected while the STM32 resets. The foot switch filter (10k + 100 nF, τ ≈ 1 ms) reports contact at once and lift-off about 1 ms late, well inside the firmware's 8 ms lift-off confirmation. The CAN TX/RX directions match the STM32 side. JST GH and PUD are good choices for a robot harness.

### System facts confirmed by the robot lead (14 Dec)

The SDB is a pass-through: the wires are already soldered to the Nucleo, and the board takes them in and feeds the sensors.

- **Encoders:** the AS5047P adapters run in 3.3 V mode (S1 closed).
- **CAN transceivers:** each has an isolated DC-DC for VCC2 (S2 closed). Its J2 pinout came from the Gerbers (S15).
- **CAN termination:** handled on the transceiver boards and the ODrives.
- **IMU:** runs over UART, with PS1 strapped to 3V3 at the sensor. It needs only 3V3, GND, RX and TX (S4).
- **Nucleo harness:** all wires are already soldered to the Nucleo, including PB6.
- **Leads:** the foot switch wires are 0.7 m and twisted. The encoder SPI leads are about 0.5 m and wrapped in aluminium foil, grounded at the encoder end (S16 closed).
- **3V\_OUT1 and 5V\_OUT1:** spares, in case something needs power later (S12).
