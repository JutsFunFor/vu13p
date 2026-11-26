# PCIe and DDR4 test bench for a custom design

This design is a work in progress. It sketches a hardware test bench for cases that take too long in software simulation, particularly performance tests. The example device under test (DUT) is a 33-tap FIR filter.

```mermaid
flowchart LR
    Host[Host PC] -->|PCIe| Source[Stimulus in DDR4]
    Source -->|DMA| DUT[Device under test]
    DUT --> Sink[Output capture]
    DUT --> Analyzer[Logic analyzer]
    Sink -->|DMA to host| Host
    Analyzer -->|Trace data| Host
```

## Memory layout

The host supplies stimulus and retrieves results over PCIe. DMA moves the data between DDR4 and the DUT. Control registers and an internal logic analyzer provide access to the running design.

| DDR4 channel | Intended role |
| --- | --- |
| 1 · Source | The host fills 4 GB of stimulus memory. DMA feeds the DUT at a target rate below 200 MB/s. |
| 2 · Sink | DMA stores DUT output in 4 GB of memory and interrupts the host when data is ready. |
| 3 · Logic analyzer | A separate 4 GB capture path records internal signals for host inspection. |
| 4 · Reserved | Available for designs that need their own external memory, such as a RISC-V core. |


The proposed application layer includes MATLAB, GNU Radio, sigrok and Python examples, plus a Qt register interface above a C/C++ driver. The base framework lives under `prj/07_pcie_ddr4_dma/base`; user logic sits above it.

## Iterate on the FIR filter

The upstream author used GPT-4 to help draft the filter and Python stimulus. The design exercise uses 16-bit signed samples, configurable coefficients and pipeline registers in the adder tree. The Python reference adds two sinusoids and filters out the higher-frequency component. The example also uses Alex Forencich’s I²C module.

![FIR simulation waveform](images/sim_result.png)

From the repository root, with Python, NumPy, SciPy, Matplotlib, Icarus Verilog and GTKWave installed:

```sh
cd prj/07_pcie_ddr4_dma/extn/sim
python3 gensource.py
make
```

For hardware iteration, the planned flow reuses a fixed XDMA checkpoint and a base checkpoint for the DDR4, DMA and PCIe blocks. The first configuration programs stage one into PROM over JTAG. Subsequent application builds go through MCAP over PCIe. The upstream guide leaves the Vivado acceleration procedure open.
