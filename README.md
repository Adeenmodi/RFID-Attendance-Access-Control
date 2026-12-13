# RFID Based Attendance and Access Control (AT89S52, 8051 Assembly)

A contactless card-based identification and door-access system built on the **AT89S52 (8051)** microcontroller and programmed entirely in **8051 Assembly language**. A card is tapped on an **RC522** reader, its unique ID (UID) is read and checked against a list of authorised cards, and the system shows **Access** or **Denied** on a 16x2 LCD. For an authorised card, a relay switches on for 2 seconds to operate a door lock or any other load.

> Special Assignment, Microcontroller & Interfacing (2EC701CC26)
> Nirma University, Institute of Technology, Department of Electronics & Communication Engineering
> Guided by Dr. Sumi Mam | Academic Year 2026-27

---

## Demo

![Registered vs unregistered card](MI_SA_images/2_Registered_vs_Unregistered.png)

| Registered card | Unregistered card |
|---|---|
| UID shown, LCD says **Access**, relay ON for 2 s | UID shown, LCD says **Denied**, relay stays OFF |

---

## Features

- Reads the UID of ISO/IEC 14443A (13.56 MHz) cards using the RC522 (MFRC522) reader
- **SPI and I²C are both written in software (bit-banged)**, because the AT89S52 has no hardware SPI master or I²C master
- 16x2 LCD driven in 4-bit mode through a PCF8574 I²C backpack, using only 2 port pins
- UID error check: the 4 UID bytes plus the check byte (BCC) are XOR-ed and must give zero, so corrupted reads are rejected
- Start-up self-check: the RC522 version register is read, and if no chip answers the LCD shows `RFID ERROR`
- Authorised UIDs are stored in a code-memory table (`UIDTAB`). A new card is added by adding one `DB` line and increasing `NCARDS`
- Relay output (active HIGH) on P3.4 for a door strike or any load
- No interrupts and no external memory. The whole logic lives in firmware

---

## System Overview

![Block diagram](MI_SA_images/1_Block_Diagram.png)

**Flow:** Card -> RC522 -> (level shifter) -> AT89S52 -> LCD + Relay

1. Power-up: LCD initialised, RC522 reset and configured, antenna on
2. Main loop sends **REQA** (26H). If a card answers, **ANTICOLL** (93H 20H) returns the 4-byte UID and the BCC
3. BCC is verified, the UID is shown on line 1 of the LCD
4. UID is compared with every entry in `UIDTAB`
5. Match: `Access` is shown and the relay is ON for 2 s. No match: `Denied` is shown and the relay stays OFF
6. The ready screen (`Attendance : / Scan your card`) returns and the loop repeats

---

## Hardware

| Ref | Component | Role |
|---|---|---|
| U1 | AT89S52 (40-pin DIP) | Main controller, runs the Assembly firmware |
| U2 | RC522 RFID reader (MFRC522) | Reads card UID, 3.3 V, SPI |
| U3 | Logic-level shifter (3.3 V / 5 V) | Translates signals between the 5 V MCU and the 3.3 V RC522 |
| U4 | 16x2 LCD with PCF8574 I²C backpack (address 27H) | Shows UID and result |
| K1 | 5 V relay module | Switches the load for 2 s on a valid card |
| Y1, C1, C2 | 11.0592 MHz crystal + 2 x 33 pF | Clock |
| R1, C3, SW1 | 10 kΩ, 10 µF, push-button | Power-on and manual reset |
| C4 | 100 nF | Supply decoupling |
| PS1, PS2 | 5 V and 3.3 V regulated supplies | Power |

### Pin assignment

| AT89S52 pin | Connected to | Function |
|---|---|---|
| P1.0 | RC522 SCK | SPI clock |
| P1.1 | RC522 MOSI | SPI data out |
| P1.2 | RC522 MISO | SPI data in |
| P1.3 | RC522 SDA / SS | Slave select (active low) |
| P1.4 | RC522 RST | Hardware reset |
| P1.6 | LCD SDA | Software I²C data |
| P1.7 | LCD SCL | Software I²C clock |
| P3.4 | Relay IN | Relay drive (active HIGH) |

---

## Firmware

Written in 8051 Assembly (Keil A51). Main routines:

| Routine | What it does |
|---|---|
| `SPI_XFER`, `WR_REG`, `RD_REG` | Software SPI (mode 0) and RC522 register read/write |
| `I2C_START`, `I2C_STOP`, `I2C_WRITE` | Software I²C master |
| `LCD_INIT`, `LCD_CMD`, `LCD_DAT`, `LCD_STR`, `LCD_HEX` | LCD driver through the PCF8574 |
| `RC522_INIT` | Reset, timer, modulation and CRC setup, antenna on, version check |
| `TRANSCEIVE`, `REQA`, `ANTICOLL` | ISO 14443A card communication |
| `CHECK_UID` | Compares the UID with the authorised table |
| `DELAY_MS`, `DELAY_2S` | Delays for the 11.0592 MHz clock |

---

## Build and Program

1. Open the `.asm` source in **Keil µVision** and build with the **A51** assembler to get the `.hex` file
2. Program the AT89S52 through its **ISP** pins (MOSI P1.5, MISO P1.6, SCK P1.7, RST)
3. **Disconnect the LCD SDA and SCL wires while programming**, because P1.6 and P1.7 are shared with the ISP lines. Reconnect them afterwards
4. Power the RC522 from **3.3 V** only (use the level shifter on the control lines)

---

## Limitations

- Supports 4-byte UIDs only (cascade level 1)
- Trusts the card UID, which can be cloned, so it is not suitable for high-security use
- No time-stamped attendance log is stored
- Authorised UID table is fixed in program memory
- A card held continuously in the field is read again only after it is removed and presented again
- LCD driver is write-only (no acknowledge or busy-flag check)
- Polling-based design, no interrupts

## Future Work

- Real-time clock and external EEPROM on the same I²C bus for time-stamped attendance
- UART link to a PC
- Key-based MIFARE authentication instead of the bare UID
- Support for 7-byte UIDs
- Status LEDs and buzzer feedback
- Watchdog timer and I²C acknowledge checking

---

## Repository Structure

```
.
├── README.md
├── src/            # 8051 Assembly source (Appendix A of the report)
├── docs/           # Project report (PDF)
├── images/         # Block diagram, demo photos
└── videos/         # Demo videos
```

## References

1. NXP, MFRC522 Datasheet
2. ISO/IEC 14443-3, Initialization and anticollision
3. Atmel, AT89S52 Datasheet
4. Hitachi, HD44780U Datasheet
5. NXP, PCF8574 Datasheet
6. NXP, UM10204 I²C-bus specification

## Author

**Adeen Modi**, B.Tech (EC), Nirma University, Institute of Technology
Guided by **Dr. Sumi Mam**
