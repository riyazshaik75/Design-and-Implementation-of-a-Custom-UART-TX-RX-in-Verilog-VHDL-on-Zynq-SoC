# Design-and-Implementation-of-a-Custom-UART-TX-RX-in-Verilog-VHDL-on-Zynq-SoC
A custom UART (8N1, 9600 baud) written in Verilog and implemented on the programmable logic of a Zynq-7000 SoC (XC7Z010CLG400-1, EDGE Zynq development board) using Xilinx Vivado. It includes a self-checking loopback test that reports pass or fail on LEDs, so the design can be checked on the board without extra equipment.

ABSTRACT:
This project implements a custom Universal Asynchronous Receiver/Transmitter (UART) in 
Verilog on the Programmable Logic (PL) of a Zynq-7000 SoC. The design contains a baud rate 
generator, a finite-state-machine (FSM) based transmitter, and an FSM-based receiver that uses 
16x oversampling with mid-bit sampling, together with a 2-flip-flop input synchronizer. The 
UART runs at 9600 baud with 8 data bits, no parity and one stop bit (8N1) from a 50 MHz 
clock. A self-checking FPGA top module sends the byte 0x41 ('A') through the transmitter, 
receives it back through an internal loopback, compares the received byte, and shows the result 
on four LEDs: all LEDs on indicates an error, while a pass alternately displays the upper nibble 
(0100) and lower nibble (0001) of 'A'. The architecture is planned to be extended with FIFO 
buffers and an AXI4-Lite wrapper so that the ARM Cortex-A9 Processing System (PS) can 
configure the UART and exchange data through memory-mapped registers, demonstrating PSPL co-design. The design is verified through simulation in Vivado and hardware testing on the 
FPGA board.


Algorithm and Flow Chart
<img width="1054" height="1014" alt="image" src="https://github.com/user-attachments/assets/5d6a25a6-1e33-4739-b087-205da95b556c" />

Timing
Item	Value
System clock	50 MHz
TX divisor	5208 -> 50 MHz / 5208 = 9600.6 baud
RX tick divisor	325 -> 153.85 kHz (about 16 x 9600)
TX/RX mismatch	about 0.16 % (well inside the half-bit sampling margin)
Bit time / frame time	104.2 us / 1.04 ms (10 bits)
Repository layout
rtl/          Verilog source (uart_system.v)
constraints/  XDC pin and clock constraints
sim/          Testbench (add yours here)
docs/         Block diagram, waveform, hardware photo, project report
extras/       Experimental modules (see "Work in progress")
How to run
In Vivado, create an RTL project for the part xc7z010clg400-1.
Add rtl/uart_system.v and constraints/uart_constraints.xdc.
Set uart_fpga_test as the top module.
Run synthesis and implementation, then generate the bitstream.
Open Hardware Manager, connect to the board and program the device.
Expected result

The DONE LED turns on after programming. After about 1 s, the user LEDs alternate between 0100 and 0001, the upper and lower nibbles of 0x41. All four LEDs on means the test failed.

Notes before using on another board
Check the board's clock frequency. For a different clock, recompute the divisors: TX = f_clk / 9600, RX = f_clk / 153,600.
Check pin assignments and reset polarity. If the reset button reads 0 when pressed, invert rst.
uart_tx must be assigned a real pin to see the signal outside the FPGA. The XDC contains a loopback-only workaround that downgrades the unconstrained-port DRC checks (UCIO-1, NSTD-1) to warnings.
Work in progress
TX/RX FIFOs (extras/uart_fifo.v) and a parameterized 16x baud generator (extras/baud_gen_16x.v): written but not yet simulated.
AXI4-Lite wrapper so the ARM Cortex-A9 can use the UART (planned).
Parity, framing-error and overrun flags, and majority voting on the three middle samples (planned).
Self-checking testbench with random data and glitch injection (planned).
Tools

Verilog HDL, Xilinx Vivado (simulation, synthesis, implementation, Hardware Manager).

Author 
Shaik Narsapuram Riyaz

