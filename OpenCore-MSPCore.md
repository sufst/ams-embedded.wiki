# Links

OpenCore website: https://opencores.org/

openMSP430: https://opencores.org/projects/openmsp430

openMSP430 specification: https://opencores.org/websvn/filedetails?repname=openmsp430&path=%2Fopenmsp430%2Ftrunk%2Fdoc%2FopenMSP430.pdf

# Introduction

The OpenCore openMSP430 is a 16-bit microcontroller core synthesizable in verilog.

It comes with multiple peripherals and can be easily synthesized on an FPGA, helped by its low area design.

The core does not contain instruction or data memory - this must be implemented along with the core.

# Core Modules

The core is composed of the modules described below:

## Main Modules

* Frontend
  * Performs instruction fetch and decode

* Execution Unit
  * Performs ALU operations
  * Contains registers
  * Executes the current decoded instruction

* Serial Debug Interface
  * Allows for a Nexus class 3 debugging unit to be configured
  * Two-wire communication using UART or I2C

* Memory Backbone
  * Performs arbitration between the main core modules (above) and the peripherals and memory.

## Peripherals

* Basic Clock Module
  * Generates different clock signals
  * Manages low power modes

* Special Function Registers
  * Contains configuration registers

* Watchdog
  * Performs a system restart if a software error occurs

* 16x16 Multiplier
  * Performs 16-bit multiplication operations

# FPGA Implementation

The core can be implemented on FPGA easily due to its low gate count.

Below are the listed numbers of logic elements needed for some example Xilinx FPGAs configured with the full debug interface and hardware multiplier:

* Spartan 3, speed grade 5: 2459 4-LUTs
* Spartan 6, speed grade 4: 1873 6-LUTs
* Virtex 5, speed grade 1: 1881 6-LUTs

Below are the numbers of logic elements needed for similarly configured Altera FPGAs: 

* Cyclone II, speed grade 7: 2508 LEs
* Cyclone IV GX, speed grade 8: 2448 LEs
* Stratix II, speed grade 3: 1753 ALUTs

Below are the numbers of logic elements needed for similarly configured Actel FPGAs: 

* proASIC3E, speed grade std: 5747 Tiles
* IGLOOe, speed grade std: 5739 Tiles
* Fusion, speed grade 2: 5625 Tiles