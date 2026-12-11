### Processor Setup
Out-of-order RISC-V RV32IF processor (Tomasulo with a reorder buffer, register renaming, and a floating-point unit) with a 1 KB direct-mapped data cache (128-byte blocks, no prefetch). Synthesized with Yosys to the SkyWater 130 nm sky130_fd_sc_hd library (typical corner, 25 C, 1.80 V), with no place and route. Area and power come from OpenROAD and exclude the cache's SRAM storage. Power is leakage plus dynamic power, averaged over the three programs, at a fixed 50 MHz clock.

### Workload Setup
Three integer benchmark programs. Cycle count is the sum over the three programs, and IPC is total instructions divided by total cycles.
