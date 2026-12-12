# alpha1 - BW Multiplier

- **Idea**: We implemented a Baugh-Wooley multiplier in system verilog. We also developed a systemverilog testbench with random stimulus generation and verification.
- **Type**: hardware.
- **Files**: In `hardware` there is a Makefile, our system-level testbench (`core_tb.v`), out part 2 verilog source (`src_verilog`), our multiplier and testbench (`bw_mult`).
- **How to run**: To run the full design head run `cd` into `hardware/sim` and run `iverilog` with the filelist. If you are interested in running our multiplier testbench, `cd` to `hardware/bw_mult` and run `make test` (note that you must have Verilator installed for this).
- **Result**: Both the output from the testbench and the output from `iverilog` will indicate that all tests pass.
