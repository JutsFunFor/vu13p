# VU13P PCIe and DDR4 reference designs

This fork collects board resources and worked Vivado designs from [maswx/vu13p](https://github.com/maswx/vu13p). The examples progress from loading firmware over PCIe to moving data between the host and DDR4.

| Design | What it explores |
| --- | --- |
| [Tandem PCIe](prj/01_mcap_led/readme.md) | Load firmware over PCIe, reuse a design checkpoint for incremental builds, and keep the fixed PCIe/DDR4 logic in PROM. |
| [Four DDR4 banks](prj/02_pcie_ddr4x4/readme.md) | Exercise the four onboard memory banks and inspect the PCIe driver setup. |
| [PCIe DMA and FIR filtering](prj/07_pcie_ddr4_dma/docs/readme.md) | Transfer data with DMA, add an FIR filter around a fixed checkpoint, and inspect MATLAB stimulus and internal signals in Simulink. |

## Credits

The upstream project thanks Zhangyuge (章鱼哥) for part of the DDR4 constraints and Dongjie Xuanlü (冻结旋律) for reverse-engineering material. [Upstream issue tracker](https://github.com/maswx/vu13p/issues).
