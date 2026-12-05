# CS 224 Computer Organization: labs

Seven lab assignments that go from MIPS assembly programming to building a MIPS processor in SystemVerilog, then cache experiments and microcontroller programming.

Bilkent University, Spring 2022. Individual work.

| Lab | Topic | Tools |
|---|---|---|
| [1](Lab%2301) | Simple MIPS assembly programs | MIPS assembly, MARS |
| [2](Lab%2302) | Subprograms, the stack, dynamic memory and bit operations | MIPS assembly, MARS |
| [3](Lab%2303) | Program-as-data, recursion and linked lists | MIPS assembly, MARS |
| [4](Lab%2304) | Single-cycle MIPS datapath and controller, extended with new instructions | SystemVerilog, Vivado, FPGA |
| [5](Lab%2305) | Pipelined MIPS processor with hazard handling | SystemVerilog, Vivado |
| [6](Lab%2306) | Effect of cache parameters and program behaviour on hit rate | MIPS assembly, MARS |
| [7](Lab%2307) | Programming a PIC32 microcontroller (seven-segment display) | C, PIC32 |

Each folder holds the preliminary work (`PRELIM`), the in-lab code (`LAB`) and, where there was one, a report.

## Running

- **Assembly labs:** open the `.asm` files in [MARS](http://courses.missouristate.edu/kenvollmar/mars/) and assemble and run them.
- **SystemVerilog labs:** the designs are in the `.txt` files (as the course asked for) and the Vivado project sources; copy them into a Vivado project and simulate or synthesise them.
- **PIC32 lab:** `seven_segment.c` targets a PIC32 board with a four-digit seven-segment display.
