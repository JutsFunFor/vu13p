# Build the example designs

This Tcl build procedure covers `prj/02_pcie_ddr4x4`. Run the shell command from the repository root.

```shell
cd prj/02_pcie_ddr4x4
vivado -mode batch -source project.tcl
```

```tcl

# Run synthesis 
launch_runs synth_1 -jobs 8
wait_on_run synth_1


# Generate BIN and BIT files
set_property STEPS.WRITE_BITSTREAM.ARGS.BIN_FILE true [get_runs impl_1]

# Place and route
launch_runs impl_1 -to_step write_bitstream -jobs 8
wait_on_run impl_1

# Open the GUI
start_gui

```

### 02_pcie_ddr4x4

* Block design
![](./02_pcie_ddr4x4/images/pciex16_4xddr4_bram.png)

* Address map
![](./02_pcie_ddr4x4/images/pciex16_4xddr4_bram_addr.png)
	
* MIG calibration
![](./02_pcie_ddr4x4/images/pciex16_4xddr4_bram_ok.png)

* Host test result
![](./02_pcie_ddr4x4/images/pciex16_4xddr4_bram_testOK.png)
