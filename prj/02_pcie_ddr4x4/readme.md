# Four-bank DDR4 over PCIe

Check which Vivado installation your shell will use.

```shell
which -a vivado 

```

If the executable is missing from your path, load the Vivado environment.

```shell
source /opt/Xilinx/Vivado/2022.2/settings64.sh
```

For my zsh setup I added the Vivado binary directory to my path in `~/.zshrc`.
```shell
export  PATH=/opt/Xilinx/Vivado/2022.2/bin/:$PATH
```


Build from this design directory.

```shell
make
```

On a many-core machine, adjust `launch_runs synth_1 -jobs 8` in `compile.tcl`. I usually use 12 jobs on my Threadripper.


## Design and test results

* Block design
![](./images/pciex16_4xddr4_bram.png)

* Address map
![](./images/pciex16_4xddr4_bram_addr.png)
	
* MIG calibration
![](./images/pciex16_4xddr4_bram_ok.png)

* Host test result
![](./images/pciex16_4xddr4_bram_testOK.png)
