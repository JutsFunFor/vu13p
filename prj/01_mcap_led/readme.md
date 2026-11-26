# Tandem PCIe with an LED design

At startup the host enumerates the PCIe endpoint and assigns its address ranges. Tandem configuration brings up the endpoint early, then loads the application logic in a second stage. This example uses an LED design so the effect of loading the application is easy to see.

![Tandem PCIe configuration](images/tandem_pcie.png)

| Vivado option | How the application arrives |
| --- | --- |
| Tandem PROM | Both stages load from flash. |
| Tandem PCIe | Flash supplies stage one. The PCIe link supplies stage two through MCAP. |
| Tandem PCIe with Field Updates | The predefined update region can be replaced while the link stays active. |
| DFX over PCIe | MCAP delivers partial bitstreams after normal initial configuration. |

Tandem PCIe can also precede DFX when the design defines its own dynamic regions. Reuse the same PCIe checkpoint across subsequent builds so the second-stage bitstream matches the fixed endpoint.

## Build the example

From the repository root:

```sh
cd prj/01_mcap_led
vivado -mode batch -source project.tcl
```

![Vivado block design for the LED example](images/tandem_pcie_block.png)

In Vivado, synthesize and implement the design. For separate first- and second-stage bitstreams, set the following properties on the current design before writing the bitstreams.

```tcl
launch_runs synth_1 -jobs 8
wait_on_run synth_1
set_property STEPS.WRITE_BITSTREAM.ARGS.BIN_FILE true [get_runs impl_1]
launch_runs impl_1 -to_step write_bitstream -jobs 8
wait_on_run impl_1
```

```tcl
set_property HD.OVERRIDE_PERSIST false [current_design]
set_property HD.TANDEM_BITSTREAMS Separate [current_design]
```

[XDMA settings](images/tandem_xdma_setting.png) · [Device ID](images/tandem_pcie_id.png) · [Elaborated design](images/tandem_pcie_error.png)

## Program the two stages

The build produces [two bitstreams](images/tandem_find_two_tandem.png). To generate the first-stage flash image for this board, supply absolute paths in Vivado:

```tcl
write_cfgmem -format bin -size 256 -interface SPIx4 -loadbit {up 0x00000000 "/path/to/design_tandem1.bit"} -file "/path/to/design_tandem1.bin"
```

Program the image into the board’s flash over JTAG using the matching `02g_x1_x2_x4` device, then cold-restart the card. Stage two is delivered over PCIe. The upstream author tested the host tools on Ubuntu 20 with Linux 5.15. From the repository root:

```sh
sudo apt install zlib1g
cd driver/an64761/pcieutils
source get_pciutils.sh
cd ../Linux
source compile.sh
./mcap -h
```

[Host-side check](images/tandem_linux_test.png)
