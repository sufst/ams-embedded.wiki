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

15: R | 14: Q | 13: - | 12: - | 11: - | 10: - | 9: - | 8: V | 7: - | 6: - | 5: P | 4: S | 3: I | 2: N | 1: Z | 0: C

* R: This flag allows write acces to the instruction memory. When set, it acts as RAM, otherwise is acts as a standard ROM. This flag can be set to always be zero if the user requires only true ROM operation via the constant IMEM_AS_ROM in neo430_reg_file.vhd. 

* I: This flag is the global interrupt enable. When cleared, the interrupts will be queued until the flag is set again. 

* Q: Write-only. This flag clears all pending interrupts from the queue. 

* V: ALU overflow flag. 

* P: Parity flag – only available if the extended ALU operations switch is activated. 

* S: Brings the CPU into power-down mode while all processor modules continue operation. While flag is set, the CPU is in sleep mode and will resume operations if an interrupt is requested. 

* N: ALU negative flag. 

* Z: ALU zero flag. 

* C: ALU carry flag. 

## ALU

## Bus

## Memory

## IO Wishbone

## Bootloader ROM

## UART

## Watchdog Timer

## Systemconfig