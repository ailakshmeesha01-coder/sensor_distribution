# Sensor Distribution Board (SDB)

The SDB sits between the Nucleo-H7S3L8 and the sensors on the robot. Three cables come in from the Nucleo, and the board splits them out to the leg encoders, the IMU, the CAN transceivers and the foot switches.

There is no chip on it, only connectors, resistors and two capacitors. If something doesn't work, check the cable first.

- **Board:** 81.5 × 37.25 mm, 2 layers, 1 oz copper, four M3 holes
- **Connectors:** JST GH, 1.25 mm, all side entry
- **Designed in:** KiCad 10 (open `SDB.kicad_pro`)
- **Firmware:** [stm32_zeuss](https://github.com/vismay5559/stm32_zeuss), pins listed in `docs/PINOUT.md`

## Where everything is

Looking at the top of the board:

```
        STM32-8P-2    STM32-8P-1    FOOT_2  FOOT_1    STM32-8P-3
      +----------------------------------------------------------+
CAN_1 |                                                          | SPI_RIGHT1
      |                                                          |
CAN_2 |                                                          | 3V_OUT1
      +----------------------------------------------------------+
          CAN_3     CAN_4      IMU1      5V_OUT1     SPI_LEFT1
```

## Connector map

### From the Nucleo

Three 8-pin connectors, SM08B-GHS-TB. CN numbers are the Nucleo headers.

**STM32-8P-1: power, IMU and foot switches**

| Pin | Net | STM32 pin | Nucleo header | Goes to |
| --- | --- | --- | --- | --- |
| 1 | +5V | 5V rail | CN8-9 | pin 3 on all CAN connectors, 5V_OUT1 pin 2 |
| 2 | GPIO2 | PE4, right foot | CN11-48 | FOOT_2 pin 2, through R10 |
| 3 | GPIO1 | PE2, left foot | CN11-46 | FOOT_1 pin 2, through R9 |
| 4 | SCL | PD5, USART2_TX | CN9-6 | IMU1 pin 4 |
| 5 | SDA | PD6, USART2_RX | CN9-4 | IMU1 pin 3 |
| 6 | RST | PE3, IMU reset | CN11-47 | IMU1 pin 2 |
| 7 | +3V3 | 3V3 rail | CN8-7 | everything on 3.3 V |
| 8 | GND | GND | CN8-11 or CN8-13 | ground |

**STM32-8P-2: CAN**

| Pin | Net | STM32 pin | Nucleo header | Goes to |
| --- | --- | --- | --- | --- |
| 1 | TX4 | not assigned | | CAN_4 pin 2 |
| 2 | RX4 | not assigned | | CAN_4 pin 1 |
| 3 | TX3 | not assigned | | CAN_3 pin 2 |
| 4 | RX3 | not assigned | | CAN_3 pin 1 |
| 5 | TX2 | PB6, FDCAN2_TX | CN12-17 | CAN_2 pin 2 |
| 6 | RX2 | PB5, FDCAN2_RX | CN7-14 | CAN_2 pin 1 |
| 7 | TX1 | PD1, FDCAN1_TX | CN9-27 | CAN_1 pin 2 |
| 8 | RX1 | PB8, FDCAN1_RX | CN7-2 | CAN_1 pin 1 |

**STM32-8P-3: encoders**

| Pin | Net | STM32 pin | Nucleo header | Goes to |
| --- | --- | --- | --- | --- |
| 1 | CS4 | PF5, right knee | CN7-20 | SPI_RIGHT1 pin 7 |
| 2 | CS3 | PD14, right hip | CN7-16 | SPI_RIGHT1 pin 6 |
| 3 | MISO | PB4, SPI1_MISO | CN7-19 | pin 5 on both SPI connectors |
| 4 | MOSI | PD7, SPI1_MOSI | CN9-2 | pin 4 on both SPI connectors |
| 5 | CLK | PB3, SPI1_SCK | CN7-15 | pin 3 on both SPI connectors |
| 6 | GND | GND | CN8-11 or CN8-13 | ground |
| 7 | CS2 | PD15, left knee | CN7-18 | SPI_LEFT1 pin 2 |
| 8 | CS1 | PF1, left hip | CN9-19 | SPI_LEFT1 pin 1 |

CN11 and CN12 are the ST morpho headers. The Nucleo ships without them, so a new Nucleo needs them soldered on before PB6, PE2, PE3 and PE4 can be used.

### To the sensors

| Connector | Plugs into | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CAN_1 | left leg transceiver | RX | TX | +5V | +3V3 | GND | | |
| CAN_2 | right leg transceiver | RX | TX | +5V | +3V3 | GND | | |
| CAN_3 | nothing yet | RX | TX | +5V | +3V3 | GND | | |
| CAN_4 | nothing yet | RX | TX | +5V | +3V3 | GND | | |
| IMU1 | BNO085 | GND | RST | SDA | SCL | +3V3 | | |
| SPI_LEFT1 | left leg encoders | CS1 hip | CS2 knee | CLK | MOSI | MISO | +3V3 | GND |
| SPI_RIGHT1 | right leg encoders | GND | +3V3 | CLK | MOSI | MISO | CS3 hip | CS4 knee |
| FOOT_1 | left foot switch | GND | switch | | | | | |
| FOOT_2 | right foot switch | GND | switch | | | | | |
| 3V_OUT1 | spare 3.3 V | GND | +3V3 | | | | | |
| 5V_OUT1 | spare 5 V | GND | +5V | | | | | |

SPI_LEFT1 runs in the opposite order to SPI_RIGHT1: CS first, power last. That is on purpose, to make the routing easier. It also means the left and right encoder cables are two different cables.

## Making the cables

**CAN.** The transceiver board (`can_nexus`) has its pins in a different order, so the cable has to cross over:

| Signal | SDB pin | Transceiver J2 pin |
| --- | --- | --- |
| RX | 1 | 3 |
| TX | 2 | 2 |
| +5V | 3 | 5 |
| +3V3 | 4 | 1 |
| GND | 5 | 4 |

**IMU.** The nets are called SCL and SDA, but the BNO085 runs on UART here, with PS1 tied to 3V3 on the breakout. SCL goes to the sensor's RX and SDA to its TX. Wire it by name, not by pin number. The breakout's STEMMA QT socket is JST SH (1.0 mm), not GH, and RST needs a separate wire.

**Encoders.** About 0.5 m, wrapped in foil. Ground the foil at the encoder end only. Leave it unconnected at the SDB and keep it clear of the pins. The encoders run from 3.3 V, and each one needs its 100 nF at the leg end.

**Foot switches.** 0.7 m twisted pair, with the switch between the two pins.

## First power-up

1. With nothing plugged in, use a multimeter to check for shorts: +5V to GND, +3V3 to GND, and +5V to +3V3. 3V_OUT1 and 5V_OUT1 are the easiest places to probe.
2. Plug in the three Nucleo cables, no sensors yet. Power up and measure 5 V on 5V_OUT1 and 3.3 V on 3V_OUT1.
3. Switch off, connect the IMU, power up and check that it talks.
4. Do the same with the encoders, then the foot switches, then CAN. One at a time, with the power off while plugging in.
5. Keep an eye on LD9 on the Nucleo. The 5 V rail is USB limited, and LD9 has to stay green.

## Must fix

Sort these out before plugging in any sensors.

- [ ] **Cross the CAN cables (S15).** A straight cable puts 5 V on the transceiver's RX output. Use the table above and buzz out every cable before it goes near the board.
- [ ] **Label the cables that can be mixed up (S17).** Anything with the same pin count fits. These are the bad ones:
  - STM32-8P-1 cable in the STM32-8P-3 socket: 5 V on an encoder chip select.
  - IMU cable in a CAN socket: 5 V on the IMU's TX.
  - Left and right encoder cables swapped: the encoders get their supply pins on the chip select lines.
  - Foot switch in 3V_OUT1 or 5V_OUT1: the rail shorts to ground on every step.

  Tag both ends of every cable, and use a different colour for each of the three STM32 cables.
- [ ] **Decide what CAN_3 and CAN_4 are for (S18).** The STM32H7S3 has two CAN controllers and both are taken, so nothing drives these two. Either keep them as spares, or drop them and use their four pins on STM32-8P-2 for ground.

## Should fix

None of these stop you from using the board, but they will save time later.

- [ ] **Mark left and right on the board (S5).** Swap two legs and nothing complains, you just get good-looking data from the wrong joint. An L or R on the silkscreen next to CAN, FOOT and SPI would stop that.
- [ ] **Add 33 Ω on CLK and MOSI (S8).** Both lines split into two 0.5 m cables and run at 6.25 MHz, so ringing can clock an encoder twice. There is no footprint for the resistors yet. If the encoder parity errors climb, look here first, or lower the SPI clock.
- [ ] **Protect the long wires (S7).** The encoder and foot cables run next to the motor cables and go straight to the STM32. The foot switch lines now have 100 Ω in series (R9, R10). A TVS array on each SPI connector is still open.
- [ ] **Clean up the IMU names (S4).** Rename SCL to `IMU_RX` and SDA to `IMU_TX`. R1 and R2 are I2C pull-ups and can be left off, UART doesn't need them.
- [ ] **Turn on the IMU reset in firmware (S9).** The wire is there, but `IMU_USE_RST_PIN` is still 0. Set it to 1, with PE3 as open drain.

## Housekeeping

- [ ] **S10:** add part numbers for the resistors and capacitors. The connectors have theirs.
- [ ] **S12:** anything on 3V_OUT1 or 5V_OUT1 runs off the Nucleo's supply. Check the load before using them.

## Parts on the board

| Part | Value | What it does |
| --- | --- | --- |
| R1, R2 | 4.7k | pull-ups on SCL and SDA |
| R3, R4 | 10k | foot switch pull-ups |
| C1, C2 | 100 nF | foot switch filters, about 1 ms with the 10k |
| R9, R10 | 100 Ω | in series with the foot switches, so C1 and C2 discharge slowly and don't pull the STM32 pins below ground |
| R5 to R8 | 10k | hold CS1 to CS4 high while the STM32 resets |
| H1 to H4 | M3 | mounting holes, not connected to ground |

## Why it is built this way

- **Three 8-pin connectors, not one big one.** The first version used a single 18-pin JST PUD. Now the whole board uses GH, and CAN and the encoders each have their own cable.
- **Ground on two cables (S3).** STM32-8P-1 has a ground next to the 3.3 V, and STM32-8P-3 has one next to the SPI clock. STM32-8P-2 has none, so run that cable alongside STM32-8P-1.
- **No capacitors on the rails (S6).** Left out on purpose. The decoupling goes at the sensor end.
- **Both 3.3 V and 5 V on CAN (S2).** The transceiver boards take both. They make their own isolated supply for the bus side, and termination is on those boards and the ODrives.
- **Signals on top, power on the bottom.** Signals are 0.25 mm, +3V3 and +5V are 0.5 mm, and ground fills the rest of both layers. Press `B` in KiCad to refill the ground after moving anything.

## Review (16 Dec 2026)

Reviewed at commit `cda67fb`, against [stm32_zeuss](https://github.com/vismay5559/stm32_zeuss) `docs/PINOUT.md` and `Appli/App/imu_bno085.c`. The schematic and the routing are good. Two things need doing before the boards are ordered: key the cables by pin count (S19), and add footprints for the SPI series resistors (S20).

### What was checked

- **Schematic:** the netlist matches the connector tables above exactly: 23 nets, no dangling labels, and every pin lands on the Nucleo pin the firmware uses.
- **PCB:** checked by script, because KiCad wasn't available.
  - Every net is fully routed, with no unconnected pads.
  - The closest copper of different nets is 0.200 mm apart, which meets the 0.2 mm rule. Nothing overlaps.
  - All copper is at least 1.05 mm from the board edge (the rule is 0.5 mm).
  - No courtyards overlap, and every connector opens towards the board edge.
- **Not checked:** KiCad's own ERC and DRC. Run both and commit the reports with the next change (S23).

### IMU reset: correct as drawn

RST runs from STM32-8P-1 pin 6 to IMU1 pin 2, which is PE3 on CN11 pin 47. That is the pin the firmware reserves for it. The board needs no pull-up: the firmware drives RST open-drain, only ever pulls it low, and relies on the breakout's own pull-up. While the STM32 is in reset, PE3 floats and the breakout holds RST high, so the IMU keeps running.

Turning it on in the firmware (S9) takes more than setting `IMU_USE_RST_PIN` to 1. `imu_bno085.c` still names GPIOA / PA8 and sets the pin up as push-pull. Change it to GPIOE / `GPIO_PIN_3`, `GPIO_MODE_OUTPUT_OD`, and enable the GPIOE clock. CubeMX still sets PE3 up as `L_HEEL`, an input with pull-up. That is harmless: `imu_init()` runs after `contact_init()` and takes the pin over.

The SCL/SDA net names can stay. The firmware's `PINOUT.md` uses the breakout's labels too.

### Must fix before ordering

- [ ] **S19: key the cables by pin count, not only by labels (extends S17).** Labels and colours fade, and a plug that fits will get used. Change the pin counts so the bad pairings in S17 can't mate:
  - **SPI_LEFT1:** give it the same pinout as SPI_RIGHT1 (1 GND, 2 +3V3, 3 CLK, 4 MOSI, 5 MISO, 6 CS hip, 7 CS knee). Only pins 1–2 and 6–7 change. Swapping the two encoder cables then swaps legs, which S5's labels catch, instead of putting the encoder supplies on the chip-select lines.
  - **STM32-8P-2:** drop CAN_3 and CAN_4, and make it a 6-pin GH: TX1, RX1, GND, TX2, RX2, GND. This keys it apart from the other two 8-pin cables, gives the CAN signals their own ground return, and settles S18.
  - **IMU1:** make it a 6-pin GH, with pin 6 unconnected or GND, so the IMU cable can't go into a 5-pin CAN socket.
  - **3V_OUT1 and 5V_OUT1:** make them 3-pin GH (GND, rail, GND), so a foot switch cable can't short a rail.
- [ ] **S20: place the 33 Ω footprints on CLK and MOSI now (S8).** Put them next to STM32-8P-3, before CLK and MOSI split to the two legs, and fit 0 Ω to start. If they are added after the board is made, that corner has to be re-routed.

### Should fix

- [ ] **S21: keep copper away from the screw heads.** The holes are meant to be unconnected (S13), but the ground pour comes within 0.25 mm of each hole on both layers. An M3 head or standoff (about 5.5 mm across) then sits on ground copper, with only solder mask in between. Add a keepout about 3.5 mm in radius around H1–H4 on both layers.
- [ ] **S22: silkscreen.** Add L and R next to CAN, FOOT and SPI (S5). Also show the R and C references: they are all hidden, and R1/R2 have to be found to leave them off (S4).
- [ ] **S23: commit the ERC and DRC reports** with the next change.

### Accepted

- **S6:** no capacitors on the rails, because the decoupling goes at the sensor end. An empty 0805 footprint on each rail would cost nothing, if you want the option.
- **S13:** mounting holes not connected to ground, once S21 is done.
- **S15:** crossover CAN cables, as described under Making the cables.
- **Connector names as references:** STM32-8P-1, CAN_1 and so on, instead of J1–J10. They double as the silkscreen labels.

## Review (17 Dec 2026)

Reviewed at commit `ed85c89`. The foot switch change is good, and the board is still clean. S20 is the one item left before ordering.

### R9 and R10: accepted

- **Placement is right:** switch → 100 Ω → filter capacitor and STM32 pin. A spike on the 0.7 m lead has to pass the 100 Ω before it reaches the 100 nF capacitor, which is better than the 1 kΩ at the pin first suggested in S7.
- **Contact detection is unchanged:** a closed switch reads about 33 mV (100 Ω against the 10k pull-up), a clean 0.
- **One correction to the reasoning:** discharging C1/C2 into a switch to ground can't take the pin below 0 V by itself. Ringing between the 0.7 m lead's inductance and the capacitor can, and the 100 Ω damps it. The change stays as it is.
- This closes the foot-switch half of S7. The TVS diodes on the SPI connectors are still open.

### Board re-check

Every net is routed. The closest copper of different nets is still 0.200 mm, with nothing under the rule. Copper is still 1.05 mm from the edge, and R9/R10 sit next to their foot connectors.

### Status of the 16 Dec items

- **S19 (key the cables by pin count): dropped** by the lead. The labels and colours from S17 stay.
- **S20: still needed before ordering.** Here is why:
  - CLK (PB3) and MOSI (PD7) each leave one STM32 pin and split into two 0.5 m cables. The firmware drives them at `GPIO_SPEED_FREQ_HIGH`, which gives edges of a few nanoseconds. On a 0.5 m wire, that edge reflects from the far ends and from the split, and rings.
  - If a ringing clock edge crosses the encoder's threshold twice, the encoder counts two clocks and the reading is corrupt. This shows up as climbing encoder parity-error counters.
  - About 33 Ω in series at the driving end slows the edge slightly and absorbs the reflection. Put two 0805 footprints between STM32-8P-3 and the split and fit 0 Ω to start: the board then behaves exactly as now. If errors show up, swap in 33 Ω, with no new board.
  - **Free first step in firmware:** lower PB3 and PD7 from `GPIO_SPEED_FREQ_HIGH` to `MEDIUM` or `LOW`. At 6.25 MHz the edges are still fast enough, and they ring much less. This doesn't replace the footprints.
- **S21 (copper keepout around the mounting holes), S22 (silkscreen), S23 (ERC/DRC reports): still open.**
