This page is a list of all the Verilog modules we have created so far.

# FA1bit.v
* A single, 1-bit Full Adder

# FAnbit_RCA.v
* N bit ripple carry adder

# HA.v
* A single Half Adder

# mux_nx1.v
* N bit number of input mux

# ssd_driver.v
* 7 segment display driver

# shlr_n.v
* n-bit right shifter

# ucb.v
* Up-counter BCD; counts from 0 to 9 and resets - based on uch.v

# uch.v
* Up-counter hex; counts from 0 to F and resets

# uch_ucd_ssd.v
* A combination of `ucb.v`, `uch.v` and `ssd_driver.v`. Uses a mux to switch whether the UCB or the UCH is outputting to the 7 segment display and has an internal clock divider based on the parameter **`clk_counter_value`**.

# d_ff.v
* Implementation of D flip flops

# nd_ff.v
N bit D flip flop

# n-2n__dec.v
N-bit input decoder