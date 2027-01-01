# uart

[![CI](https://github.com/drewbabel/uart/actions/workflows/ci.yml/badge.svg)](https://github.com/drewbabel/uart/actions/workflows/ci.yml)

A configurable 8N1 UART core verified in loopback on a Basys 3, with:

- A transmitter with a `tx_ready` handshake that frames each byte with start and stop bits.
- A receiver that oversamples the incoming line to recover each byte and flags framing errors.
- A tick generator dividing the system clock to the baud rate and the receiver oversample rate.
- A two-flop synchronizer on the asynchronous receive input.

![Block diagram](docs/block_diagram.svg)

## Verification

| Module | Method |
|--------|--------|
| `synchronizer` | Self-checking testbench |
| `tick_gen` | Self-checking testbench |
| `uart_tx` | Self-checking testbench + SymbiYosys proofs |
| `uart_rx` | Self-checking testbench + SymbiYosys proofs |
| `uart` | cocotb loopback + FPGA validation |

The proofs show that `tx_ready` stays low in the start and data states, that the idle transmit line is high, and that the receiver's valid and error pulses last 1 cycle.

## Implementation

Utilization comes from AMD Vivado 2026.1 out-of-context synthesis for the Xilinx Artix-7 XC7A35T, and the frequencies come from Vivado place-and-route of the `fmax/` harnesses.

| Module | LUTs | Flip-flops | Fmax |
|--------|------|------------|------|
| `synchronizer` | 0 | 2 | |
| `tick_gen` | 3 | 3 | |
| `uart_tx` | 29 | 26 | 318.5 MHz |
| `uart_rx` | 29 | 37 | 299.0 MHz |
| `uart` | 60 | 63 | |

## Building and running

```
make MOD=uart_rx                    # run a module's testbench
make wave MOD=uart_rx               # run the testbench and open the waveform in Surfer
make formal MOD=uart_rx             # run the module's SymbiYosys proof
make formal wave MOD=uart_rx        # run the proof and open the waveform if it fails
make formal view MOD=uart_rx        # open a past formal waveform in Surfer
make trace MOD=uart_rx              # print a formal counterexample as text
make cocotb                         # run the top-level cocotb loopback test
./fmax.sh uart_tx tt_uart_tx clk    # fmax and utilization
```

### Tool versions

Icarus Verilog 13.0, cocotb 2.0.1, Yosys 0.66, SymbiYosys 0.66 with Yices 2 and Z3, nextpnr-xilinx 0.8.2, and Surfer.
