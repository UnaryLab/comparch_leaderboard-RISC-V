### Processor Setup
Out-of-order RISC-V RV32IMF processor (Tomasulo with a reorder buffer, register renaming, and a single-precision floating-point unit) with a 1 KB direct-mapped data cache (128-byte blocks, no prefetch). Synthesized with Yosys to the SkyWater 130 nm sky130_fd_sc_hd library (typical corner, 25 C, 1.80 V), with no place and route. All cache storage (data, tags, and valid, dirty and replacement bits) is held outside the design as SRAM and not counted, so area and power cover the core and the cache's control logic only. Area and power come from OpenROAD. Power is leakage plus dynamic power, averaged over the three programs, at a fixed 50 MHz clock. Frequency is the maximum clock from OpenROAD static timing with an ideal clock, no placement and no buffering of high-fanout nets, so it is a conservative estimate. Where a design failed a flow check or kept cache state in registers, the TAs measured a minimally corrected copy.

### Workload Setup
Three programs: 
1. Integer matrix multiply 
2. Single-precision floating-point matrix multiply, 
3. Randomly generated integer program. 

Cycle count is the sum over the three programs. 
IPC is total instructions divided by total cycles.
