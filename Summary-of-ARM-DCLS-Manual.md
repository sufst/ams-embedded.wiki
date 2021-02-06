## Intro 

* Dual-redundant Core Lock-step (DCLS) is one of many techniques to enhance the reliability of a Micro Controller Unit (MCU) 
* Two Cortex-M33 processor instances that execute identical code in tandem 
* A mismatch in any output from either core must then be appropriately handled in system logic 

 

## High Reliability System 

* Characteristics of a HRS: 
  * Detection of failures 
  * Correction of failures 
  * Robustness/Durability of system 
  * Reduction of failures 

* Sources of failure: 
  * Sudden change in a memory state due to interference from radioactive particles or radiofrequency (RF) waves 
  * Hardware logic failure. Detected using a scan test 
  * Software failure due to error in code 

## DCLS requirements 

* All registers in the processors should be reset to the same initial state. The Cortex-M33 processor provides RAR (Reset all register) configuration [2] that must be selected before implementation to ensure all registers are properly reset 

* Common mode failures occur when both processors are performing at the same time. Solution is to  

  * Delay redundant processor by a few clock cycles (shift register) – temporal diversity. Requires re-synchronisation of outputs 

  * Implement the cores using different hardware design (e.g. different ALU) while keeping same functionality 

 

## DCLS with Cortex-M33 processor 

* Reset all registers (RAR) parameter available 

* No SRAM for memory. But plenty of registers to store memory 

* Single clock source CLKIN for all internal logic 

* nPORESET and nSYSRESET, used for power-on reset (cold reset) and system reset (warm reset) respectively.  
{{{Reboots can be either cold (alternatively known as hard), in which the power to the system is physically turned off and back on again causing an initial boot of the machine, or warm (or soft) in which the system restarts without the need to interrupt the power.}}} 

 

## RTL Design 

* All logic of the M33 processor (TEAL) is duplicated 

* All logic shares the same external clock source CLKIN 

* The comparator logic is instantiated twice to prevent a single stuck-at-fault in the comparator logic 

* DCCMOUT[0] and DCCMOUT2[0] are fault indicator signals from the main comparator and redundant comparator respectively. 

* The DCLS processor consists of submodules:  

  * TEAL: a single Cortex-M33 processor instance 

  * tealdcctl: the DCLS controller module and resynchronization flip-flops 

  * tealdccm: the comparator logic inside the DCLS controller 

  * tealdcreg: the redundant core input delay flip-flops 

 

## DCLS Controller and Comparators 

* Fault indicator signals can only be reset using the power-on reset signal or signals from the DCLS controller (i.e. they don’t de-assert after just one clock cycle). 

  * Can be cleared by de-asserting the controller pins DCCMINP[0] and DCCMINP2[0] 

* Bogus data: After power-on reset, garbage data is output for the first 3 clock cycles due to the temporal diversity flip flops. DCLS uses a “qualification signal” so output in first 3 clock cycles is not compared. 