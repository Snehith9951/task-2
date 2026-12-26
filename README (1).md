# SWYNEX Task 02: Write Verilog

This folder contains my synthesizable Verilog module, testbench, validation results, and simulation log for Task 02 (*Write Verilog*).

## Files Included

* `practice-data.csv`, `data-dictionary.csv`, `validation-template.csv` — Original supplied files (kept untouched).
* `controller_logic.v` — Synthesizable digital controller logic module (`controller_logic`).
* `controller_logic_tb.v` — Verilog testbench (`controller_logic_tb`) testing inactive, active, reset, and missing/unknown input cases.
* `first.txt` — Simulation output log generated using Icarus Verilog (`iverilog` / `vvp`).
* `validation_results.csv` — Completed validation log based on `validation-template.csv`.

## Tools & Commands Used

* **OS:** Zorin OS
* **Simulator:** Icarus Verilog (`iverilog` v12.0 and `vvp`)
* **Commands run:**
  ```bash
  iverilog -o sim.out controller_logic.v controller_logic_tb.v
  vvp sim.out | tee first.txt
  ```

## Logic & Assumptions

* **Port Mapping:** `controller_logic(clk, a, b, e, out, r)` where `r` is reset, `e` is enable, `a` is `input_a`, and `b` is `input_b`.
* **Clock & Reset:** Synchronous positive-edge clock (`posedge clk`) with an active-high reset (`r == 1'b1` sets `out <= 1'b0`).
* **Logic Rule:** When `r == 1'b0`, `out <= (~r) & e & a & b`.
* **Missing / Invalid Inputs:** Missing or unknown inputs (`1'bx`) are never silently replaced with `0`; `out` evaluates to `1'bx` when reset is unknown or unknown logic propagates.

## Validation Summary

1. **Normal Input (`T01` & `T02`):** Verified inactive state (`r=0, e=0, a=0, b=0 -> out=0`) and active state (`r=0, e=1, a=1, b=1 -> out=1`) in `first.txt`.
2. **Missing Input (`T04` synthetic):** Applied `b = 1'bx` with `r=0, e=1, a=1` and confirmed `out = x` (not coerced to `0`).
3. **Constraint Violation (`T03` & domain check):** Verified active-high reset overrides active inputs (`r=1, e=1, a=1, b=1 -> out=0`) and 1-bit binary domain enforcement flags non-binary states as `x` rather than silently defaulting to `0`.
