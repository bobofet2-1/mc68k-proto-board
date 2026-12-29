# MC68000 Prototype 01 - Basic Bring-Up

This is the first hardware population cut derived from:

`hardware\MC68000-v5\MC68000.kicad_sch`

The goal is to verify, with legacy 74LS logic:

1. reset and clock operation;
2. reset-vector fetch from the high ROM window;
3. ROM address and byte-lane decoding;
4. `/DTACK` for ROM cycles; and
5. a software-visible LED access through the U29 decoder.

RAM, DUART, LCD, RTC, and their acknowledgement paths are not populated for
this first test. The v5 schematic remains the electrical source of truth; this
directory defines the minimum population and test configuration without
modifying the final design.

## Required population

- MC68000 CPU: U1
- Clock and reset circuitry: U2, Y1, SW1, and the associated reset parts
- Existing CPU bus interface: U3-U7
- ROM decode and byte-lane logic: U9, U10, U11, U14C, U15, U16, U25A, U25B
- ROM acknowledge and final `/DTACK`: U13C, U13D, U14A, U14B, U17A,
  U25D, U10C
- Overlay state and low-window decode retained from v5: U18C, U18D, U24A,
  U26D
- LED decoder and indicator: U29, D2, R18
- Required power bypass capacitors and all logic power connections

U24A is the 74LS74 overlay flip-flop in the current schematic. Do not use the
obsolete U32 designator from the earlier bring-up notes.

For this reduced build, configure the LED acknowledge path as follows:

- U14B pin 4 -> +5V
- U14B pin 5 -> `/CS_LED` from U29 pin 7
- U14B pin 6 -> `/IO_ACK_ALL` and then U25D pin 13
- U25D pin 12 remains `/MEM_ACK`
- U25D pin 11 -> U10C pin 5
- U10C pin 6 -> U17A pin 2

This makes the LED select itself provide I/O acknowledgement. Do not leave
U25D pin 13 connected to an unpopulated `/IO_ACK` source.

## Do not populate for this test

- U12, U20: RAM
- IC1: MC68681 DUART
- U31: RTC
- LCD circuitry
- U13A, U13B, U10A, U10B: peripheral acknowledgement gates
- Any unrelated expansion connectors

Do not leave unused TTL inputs floating. Tie unused inputs to defined logic
levels as specified by the v5 bring-up notes.

## Expected first test

After reset, the CPU must fetch its vector from the high ROM window and
receive `/DTACK`. Firmware should repeatedly access the U29 Y7 LED address
(`0x008E0000` according to the current decoder wiring) so D2 visibly blinks.

Do not test unmapped addresses until a reset method is available. An unmapped
cycle intentionally waits forever when no acknowledge source is active.

## Verification order

1. Confirm every IC supply and local bypass capacitor.
2. Confirm `/RESET`, clock, `/AS`, `/DTACK`, and ROM chip-select waveforms.
3. Confirm U11 O7 `/HIGH_WIN` reaches the ROM-select logic.
4. Confirm U25A and U25B assert the correct ROM byte-lane selects.
5. Confirm ROM cycles assert `/MEM_ACK` and then `/DTACK`.
6. Confirm U29 pin 7 `/CS_LED` asserts during the LED address access.
7. Confirm D2 polarity: `+5V -> R18 -> D2 anode`, D2 cathode to `/CS_LED`.
