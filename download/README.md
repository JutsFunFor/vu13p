# Program a VU13P bitstream

Run these commands from the directory containing the Makefile. Replace the example path with your build.

| Operation | Command |
| --- | --- |
| Program a BIT file | `make bitname=~/work/pciex16_ddr4_x4.bit` |
| Program a BIN file | `make binname=~/work/pciex16_ddr4_x4.bin` |
| Convert a BIT file for this board | `make bit2bin bitname=~/work/pciex16_ddr4_x4.bit` |

You can also set `bitname` in the Makefile and run `make`. Conversion writes the BIN file with the same base name in the current directory. The upstream author observed intermittent Vivado errors when programming BIN files.
