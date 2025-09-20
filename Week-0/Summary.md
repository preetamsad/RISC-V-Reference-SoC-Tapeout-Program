## Chip Modelling

Write application software - compile it using a compiler to get output O0.

Model the specs of the SOC in a C environment and test the same application to
get output O1.

End goal to check O0 == O1. Once this is done we freeze the specifications.

## RTL Architect

Create a soft copy of the hardware in RTL level (Bluespec, Chisel, Verilog). Run
the application on top of this to get output O2.

Make sure O1 == O2.

## SoC Design Flow

Split out Processor and Peripheral/IPs.

The RTL design of processor using verilog should be synthesizeable. That means
the verilog code for it should only contain constructs that can be easily
converted to logic gates - Gate level Synthesis.

Peripherla/IPs are divided into Macros and Analog IPs. Macros are the blocks
which are used multiple times - build it once and instantiate it multiple times.
Macros should be synthesizeable too.

Analog IPs need not be synthesizeable. We only care about the functional RTL.

## SoC Integration

Everything is integrated and the application is ran through this to get O3.

End goal O1 == O2 == O3.

## RTL2GDS

RTL is converted into gates - only metal layers and transistors. Output is a
GDSII (Graphical Data Stream Information Interchange) file.

GDSII - DRC/LVS Checks - Factory (tapeout) - Get packaged chip (tapein).

## Board Design

Design a board around the chip with other required components.

Run application on the board to get O4. Verify O1 == O2 == O3 == O4.

Whole timeline is about 14 - 16 months. Majority time 4~6 months from tapeout to
tapein.
