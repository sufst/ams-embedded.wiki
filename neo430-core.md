The neo430 core can be found at: https://github.com/stnolting/neo430

# Introduction

The neo430 core is an open-source, customizable design suitable for FPGA applications. It is based on the Texas Instruments MSP430 ISA and is compatible with the corresponding instruction set.

It has a number of configurable, optional peripherals including GPIO, Boot ROM and UART.

# Module Definitions

## Instruction Memory

## Registers

* I/O Signals
  * clk_i -> global clock [INPUT]
  * rst_i -> global reset [INPUT]
  * alu_i -> data from ALU [INPUT]
  * addr_i -> data from address unit [INPUT]
  * flag_i -> new ALU flags [INPUT]
  * ctrl_i -> control signals [INPUT]
  * data_o -> read data [OUTPUT]
  * sreg_o -> current status register [OUTPUT]

The register file contains 16 registers with a data width of 16 bits. 

Specific purpose registers:
* R0: program counter
* R1: stack pointer - can also be general-purpose data register
* R2: status register
* R4: constant generator
The status register represents the ALU status flags as well as the CPU control flags. The architecture of the register is shown below.
    15 14 13 12 11 10 9  8  7  6  5  4  3  2  1  0
SR: R  Q  -  -  -  -  -  V  -  -  P  S  I  N  Z  C

## ALU

## Bus

## Memory

## IO Wishbone

## Bootloader ROM

## UART

## Watchdog Timer

## Systemconfig