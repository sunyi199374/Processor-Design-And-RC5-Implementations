# FPGA processor and RC5

A VHDL processor project with an RC5 assembly listing and Nexys4 DDR board constraints. Start with the [project report](docs/Final%20Project%20Report.pdf) for the design and results.

## Design map

| Location | Purpose |
| --- | --- |
| [Final_project.vhd](rtl/Final_project.vhd) | Top level connecting the processor modules and board I/O |
| [processor.vhd](rtl/processor.vhd) and [processor2.vhd](rtl/processor2.vhd) | Processor implementations |
| [inout.vhd](rtl/inout.vhd) | Switch and display interface |
| [Assembly listing](asm/Assembly%20Code.txt) | RC5 instructions, beginning with key expansion |
| [final.ucf](constraints/final.ucf) | Board pin assignments |

## Simulation and synthesis

For a processor simulation, compile `rtl/processor.vhd` and [the testbench](sim/test%20benches.vhd) into the work library. Select `project_test` as the simulation top and inspect the waveforms through the 160 µs wait. The bench instantiates `Processor` alone.

For the board build, add all four RTL files and select `Final_project`. Check the board revision and pin assignments before programming. The constraints use UCF syntax and need conversion for an XDC workflow.
