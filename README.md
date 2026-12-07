# SAB80535 Basic Development Board

![SAB80535 development board](SAB80535-Dev-Board.jpg)

A through-hole general-purpose development board for the **Infineon/Siemens SAB80C535** 8-bit microcontroller and 8051-compatible systems. The board provides an external address/data bus, 512 KB flash, 512 KB SRAM, two 82C55A programmable peripheral interfaces, LCD, serial, reset, LED, interrupt, and expansion connections.

The repository includes KiCad schematic and PCB files, Gerber production data, a bill of materials, GAL22V10 logic definitions, and assembly, C/SDCC, LCD, monitor, and Tiny BASIC examples.

## Project status

This is a hardware and firmware experimentation project. **Verify voltages, jumper settings, device orientation, and memory/peripheral chip selects before applying power.** The checked-in schematic and datasheets are the authoritative references for pin assignments and operation.

## Board capabilities

- SAB80C535 8051-family CPU in a PLCC-68 socket
- 22.1184 MHz crystal
- SST39SF040 512 KB × 8 flash ROM
- AS6C4008 512 KB × 8 SRAM
- Two 82C55A programmable peripheral interfaces (PPI), PLCC-44
- 74LS373 address latch
- 74LS273 output latch
- HD44780-compatible LCD interface
- Main and auxiliary serial headers
- RX and TX activity LEDs
- P0 through P6, PPI ports PA–PD/PF, and interrupt headers
- 34-pin expansion bus
- Reset pushbutton and reset header
- Eight-LED PE output indicators
- Barrel-jack and screw-terminal power inputs
- GAL22V10 address-decoder and serial/LCD glue logic

## Design overview

### Microcontroller

The SAB80C535 is the central processor and supplies the standard 8051 address, data, and control buses. P0 multiplexes the low address byte and data bus, P2 supplies the high address lines, and P3 provides control and serial functions.

External memory and peripherals use the conventional 8051 multiplexed-bus arrangement:

- P0 is latched by U7, a 74LS373
- P2 supplies the upper address lines
- `ALE` controls address latching
- `PSEN`, `RD`, and `WR` select external program and data operations
- MOVX instructions access memory-mapped devices
- MOVC/`PSEN` access external program memory

The fitted crystal is **22.1184 MHz**. Firmware that assumes 11.0592 MHz, 12 MHz, or another frequency must have its timer, machine-cycle, and UART baud calculations adjusted.

### Address latching

U7, a 74LS373, captures the P0 address/data multiplexed bus. P0 supplies A0–A7 during the address portion of a bus cycle and then becomes D0–D7 during the data portion. P2 supplies A8–A15. The address-decoder GAL then combines these lines with control signals to select SRAM, flash, LCD, PPI, and I/O devices.

### Power

The board accepts DC input through either:

- J1: barrel jack
- J2: two-position screw terminal labeled `9VDC`

U4, an LM7805 linear regulator, produces 5 V from the unregulated input. D1, a 1N5819 Schottky diode, provides input polarity/protection behavior according to the board schematic. Confirm the diode and regulator orientation before first power-up.

The BOM also identifies:

- 10 µF polarized decoupling capacitors
- 0.1 µF ceramic bypass capacitors
- 22 pF crystal capacitors
- 1 MΩ reset pull-up resistor
- 1 kΩ, 3.3 kΩ, 10 kΩ, 470 Ω, and 220 Ω resistors
- 820 Ω and 10 kΩ resistor networks
- 2 kΩ LCD contrast potentiometer

Before first operation:

1. Inspect all socketed ICs and polarized components for correct orientation.
2. Confirm the barrel-jack center-pin and screw-terminal polarity.
3. Verify 5 V at the regulator output and MCU power pins before inserting the MCU, if practical.
4. Confirm that ground and 5 V are not shorted.
5. Set the LCD and serial jumpers for the intended configuration.

### Reset

SW1 is the local reset pushbutton. J14 provides external interrupt/reset-related access. J20 is labeled for `~PE`/`~EA` strapping and must be configured consistently with the intended external or internal program-memory mode.

The RX/TX GAL source includes `RESET1 = !RESET`, which routes an inverted reset signal. Verify the processor reset voltage, polarity, and reset timing before changing the reset circuit or connecting external reset sources.

## Memory and address map

The exact memory and peripheral windows are determined by the GAL22V10 fuse files and the board wiring. Review `CUPL_SAB80535-CS/CUPL.PLD` and the generated `.jed` file before using inferred address values.

### Chip-select GAL22V10

U2 implements address decoding using A8–A15 and produces active-low chip-select signals for:

| Device or function | Select signal |
|---|---|
| 74LS373/latch block | `~CS-LATCH` |
| LCD | `~CS-LCD` |
| P0 peripheral window | `~CS-P0` |
| P1 peripheral window | `~CS-P1` |
| P2 peripheral window | `~CS-P2` |
| P3 peripheral window | `~CS-P3` |
| PPI0 | `~CS-PPI0` |
| PPI1 | `~CS-PPI1` |
| External RAM/ROM decode | `~CS-RAM` |

The PLD source is definitive for address decoding. The checked-in logic can be summarized as decoding A8–A15, while its SRAM/flash expression includes A11–A15 and A15-related conditions.

The LCD example directly uses these memory-mapped addresses:

- LCD command write: `0xFE00`
- LCD status read: `0xFE01`
- LCD data write: `0xFE02`
- LCD data read: `0xFE03`

### Example memory ranges

- Tiny BASIC: external variable storage begins at `0x2034`, and its `RAMLIM` is `0x3000` for its 4 KB external-RAM configuration
- PAULMON2: default user-memory scan begins at `0x1000` and ends at `0x7FFF`
- PAULMON2 external program buffer begins at `0x2000`
- LCD example executable location: `0x8000`
- PAULMON2 monitor sources are based on `0x0000`, with interrupt vectors redirected to `0x2000`

Do not assume that these addresses remain valid after modifying GAL logic or changing the board's memory map.

## LCD interface

J4 is a 14-pin, 2×7 LCD header. J46 selects LCD power, and RV1 adjusts contrast. The LCD example is written for a 16×2 HD44780-compatible display:

- 8-bit data interface
- two display lines
- 16 characters per line
- 5×7 character font
- display on
- cursor off

The LCD software waits for the busy flag before issuing commands or character writes. Status is read from `0xFE01`, commands are written to `0xFE00`, and data is written to `0xFE02`.

## PPI configuration

The board includes two 82C55A-compatible PPI devices:

- U11: PPI0
- U12: PPI1

The PPI and expansion headers expose the following groups:

- J9 and J10: PA and PB
- J11 and J12: PC and PD
- J13: PF
- J21: P0
- J22: P2
- J23: PE
- J3, J6, J7, and J8: P1, P4, P5, and P6

An 82C55A PPI can be configured for:

- all ports as inputs or outputs
- strobed or handshaken operation
- individual port-C bit control

The control-port address and PPI address window must be verified before assigning port modes. `Test-Programs/08 InitPPIs/InitPPIs.asm` provides an initialization example.

## Serial interface

The board exposes main and auxiliary serial connections:

- J16: main serial
- J17: auxiliary serial
- JP1 and JP2: serial power-selection jumpers

A second GAL22V10, `SAB80535-RX-TX`, routes RX/TX logic, LCD control, reset, and the receive/transmit LEDs.

### Serial safety

1. Match voltage levels and grounds.
2. Cross TX to RX and RX to TX.
3. Never connect TTL/CMOS UART logic directly to an RS-232 port without a suitable converter.
4. Start with 8 data bits, no parity, and 1 stop bit.
5. Verify the baud result against the 22.1184 MHz crystal.
6. Set JP1 and JP2 according to whether an external serial adapter or board power supplies the interface.

PAULMON2 has UART polling routines and can perform baud-rate detection, but terminal programs and crystal frequencies affect reliable operation. Do not copy an old 11.0592 MHz baud constant without recalculation for this board.

## Expansion bus

J5 is a 34-pin expansion header. J3, J6–J13, J14–J18, J21–J23, and J24–J44 expose or distribute additional port, interrupt, serial, power, latch, and prototyping connections.

Before attaching a peripheral:

- confirm that it uses 5 V logic levels
- verify the address window and chip-select behavior
- ensure that no two devices drive the same bus line
- avoid live insertion unless the board and peripheral support it
- check that all external loads do not exceed MCU and 74LS bus-drive capability

## GAL22V10 logic

Two GAL22V10 devices provide glue logic:

| Source file | Purpose |
|---|---|
| `CUPL_SAB80535-CS/CUPL.PLD` | Address decode and peripheral chip selects |
| `CUPL_SAB80535-RX-TX/CUPL.PLD` | UART routing, LCD control/E, reset, and RX/TX LEDs |

Generated logic artifacts include:

- `.jed` JEDEC programming files
- `.dig` Digital logic files
- `.tru`, `.csv`, and `.png` design outputs

Program a GAL only after verifying the board revision, socket pinout, and intended device in the fuse/logic source. A logic change may require updating the address map and firmware together.

## Repository contents

| Path | Purpose |
|---|---|
| `SAB80535-Dev-Board.kicad_sch` | KiCad schematic |
| `SAB80535-Dev-Board.kicad_pcb` | KiCad PCB layout |
| `SAB80535-Dev-Board.kicad_pro` | KiCad project |
| `SAB80535-Dev-Board.schematic.pdf` | Schematic PDF |
| `SAB80535-Dev-Board.PCB.pdf` | PCB drawing PDF |
| `SAB80535-Dev-Board.jpg` | Board photograph |
| `SAB80535-Dev-Board.csv` | Bill of materials |
| `bom/ibom.html` | Interactive bill of materials |
| `Gerbers/` | Production Gerber, drill, and job files |
| `SAB80535-Dev-Board V1.0 Gerbers.zip` | Gerber archive |
| `CUPL_SAB80535-CS/` | Chip-select GAL source |
| `CUPL_SAB80535-RX-TX/` | UART/LCD/RX-TX GAL source |
| `Test-Programs/` | Assembly, C, monitor, LCD, PPI, and BASIC examples |
| `8051.pdf`, `SAB80535_InfineonTechnologies.pdf`, `SAB80C515.PDF` | Microcontroller references |
| `HD44780.pdf` | LCD controller reference |

## Test programs

### LED tests

- `01 JmpLoop1` — simple loop
- `02 JmpLoop2` — alternate loop test
- `03 LEDBlink1` — SDCC C LED blink using P1
- `04 LEDBlink2` — assembly LED blink
- `10 Flasher` — flashing program
- `13 LEDBlink3` — assembly LED test

The LED-blink examples alternate P1 between `0xFF` and `0x00` with software delays.

### I/O and peripheral tests

- `05 Scream1` — I/O test
- `06 Typewriter1` — character input/output test
- `08 InitPPIs` — PPI initialization
- `12 LCDexample` — LCD initialization and serial text echo

### Monitor and interactive software

- `07 PAULMON2` — public-domain 8051 monitor
- `09 Banner` — banner output
- `11 TinyBASIC` — MCS-51/Tiny BASIC interpreter source and binaries

PAULMON2 provides monitor commands for help, directory, run, download, upload, memory location, jump, hex dump, edit, clear memory, and flash operations when enabled.

## Building firmware

The repository contains `.asm`, `.c`, `.hex`, `.lst`, `.map`, `.rel`, `.ihx`, and assembler/listing outputs. It does not contain one universal build system for all examples.

Tools represented in the repository include:

- ASEM-51 or AS31-compatible assemblers
- SDCC
- Intel HEX loaders
- PAULMON2
- External flash/RAM or in-circuit programming equipment

Example SDCC LED build:

```sh
sdcc --model-small LEDBlink1.c
```

A simple ASEM-51 or AS31 build may be performed with the assembler expected by each source and by following its `.lst` and `.hex` outputs. PAULMON2 is especially configuration-sensitive: crystal frequency, memory layout, flash presence, and interrupt vectors must be rebuilt rather than treated as a portable binary.

## First operation

1. Assemble or inspect the board using the schematic and BOM.
2. Verify the GAL devices and socketed IC orientations.
3. Insert the MCU, memory, PPI, and glue-logic devices.
4. Set reset, EA/PE, LCD, and serial straps.
5. Apply 5 V and verify regulator output and ground.
6. Verify reset remains in the expected state.
7. Load a simple LED or loop program.
8. Confirm P1 output polarity and LED operation.
9. Connect UART only after basic operation and voltage levels are stable.
10. Test LCD, PPI, expansion, and flash peripherals individually.

## First test

The simplest test is `03 LEDBlink1` or `04 LEDBlink2`:

- P1 drives the LED bank
- `0xFF` energizes the outputs according to the schematic and LED polarity
- `0x00` releases or turns off the outputs
- software delay loops create the visible switching period

If no LED operates:

- verify P1 header wiring and LED polarity
- verify clock and reset stability
- verify the program load address and execution mode
- verify EA/PE strap settings
- verify external ROM/RAM chip selects
- monitor ALE, PSEN, RD, WR, and P1 with a logic probe

## LCD test

To run `lcd_example.hex`:

1. Configure J4 and J46 for the LCD supply and data interface.
2. Set RV1 to an appropriate contrast level.
3. Load the example at `0x8000`, or rebuild it for the selected address.
4. Start PAULMON2 or another serial monitor/loader.
5. Run the LCD external command or loaded program.
6. Type characters on the serial terminal.
7. Press Esc to exit according to the example code.

The LCD example displays `Type Something`, accepts typed characters, and wraps within the 16×2 display area.

## Flash programming

The SST39SF040 external flash is U9. Verify the following before programming or erasing:

- U9 orientation and socket pin 1
- VCC and ground at U9
- GAL decoder output for the intended address window
- device part number and programming algorithm
- backup of all existing firmware
- host programmer or PAULMON2 voltage compatibility

Do not assume that all 512 KB is continuous or that address lines map directly to the MCU. Check the PLD expressions and PCB routing before selecting flash addresses.

## Schematic and PCB references

- [Schematic PDF](SAB80535-Dev-Board.schematic.pdf)
- [PCB PDF](SAB80535-Dev-Board.PCB.pdf)
- [Interactive BOM](bom/ibom.html)
- [KiCad schematic](SAB80535-Dev-Board.kicad_sch)
- [KiCad PCB](SAB80535-Dev-Board.kicad_pcb)
- [V1.0 Gerber ZIP](SAB80535-Dev-Board%20V1.0%20Gerbers.zip)
- [Board photo](SAB80535-Dev-Board.jpg)
- [Chip-select GAL source](CUPL_SAB80535-CS/CUPL.PLD)
- [RX/TX GAL source](CUPL_SAB80535-RX-TX/CUPL.PLD)

## Licenses and notices

See [LICENSE](LICENSE). Third-party monitor and example sources retain their original notices. PAULMON2 source comments identify PAULMON2 as public domain. Review individual source headers and datasheet/license restrictions before redistribution or commercial use.
