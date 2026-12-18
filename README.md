## Hi, I'm Sanyam 👋

FPGA engineer working on RTL design, timing closure and verification.

- 🔧 **Work:** RTL design, AXI / AXI-Stream datapaths, Ethernet and PCIe integration, partial reconfiguration, embedded Linux, on AMD/Xilinx FPGAs and SoCs
- 🧪 **Verification:** self-checking testbenches, cocotb, formal (SymbiYosys), mutation testing, Verilator lint
- 🎓 B.E. Electronics & Communication, Thapar Institute of Engineering & Technology (2026)
- 📫 [LinkedIn](https://www.linkedin.com/in/sanyam-aggarwal-sa1309) · [ORCID](https://orcid.org/0009-0005-9419-4225)

### Featured projects

**[FPGA Feed Handler for NASDAQ ITCH 5.0](https://github.com/openfpga-labs/fpga-itch-feed-public)** · SystemVerilog, cocotb, Python, Vivado · Apache-2.0, co-authored with Sambhav Mehta and Manan Garg

A low-latency market-data pipeline from Ethernet to best-bid/offer output: UDP/IP receive, MoldUDP64 deframer, ITCH 5.0 parser, watchlist filter, multi-stock order book in BRAM, on a 64-bit AXI-Stream datapath.

- 49-cycle latency from last input beat to first BBO output beat for a new order (simulation)
- Bit-exact against a Python golden model on a full NASDAQ trading day: 282M messages, 0 mismatches
- Timing closed at 156.25 MHz on Artix-7 (fit profile)
- 134 cocotb tests, formal proofs of the parser, mutation testing of the order book

Simulation and Vivado implementation only; not yet run on hardware.

**[Streaming FIR Filter on Intel Cyclone V](https://github.com/openfpga-labs/fpga-fir-avalon)** · SystemVerilog, Quartus Prime, Questa, Avalon-ST/MM · Apache-2.0

A 32-tap pipelined FIR filter with Avalon-ST data and Avalon-MM control interfaces, packaged as a Platform Designer component.

- Bit-exact against a Python golden model with cocotb on Questa; one sample per clock, 9-cycle latency
- Timing closed at 200 MHz on Cyclone V in Quartus Prime (Fmax 231.75 MHz, slow 85 °C corner); 16 DSP blocks, 850 ALMs
- Atomic coefficient swap while streaming

Simulation and Quartus implementation only; not run on hardware.

### Publication

[Low-Latency Stereo Vision Capture using Synchronized Dual USB Cameras on Resource-Constrained Hardware](https://link.springer.com/chapter/10.1007/978-3-032-26298-1_35), VDAT 2025 (Springer)

### Tools

Verilog · SystemVerilog · Python · C/C++ · Tcl · Vivado · Quartus Prime · Questa · cocotb · Vitis · PetaLinux · Git
