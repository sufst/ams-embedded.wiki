![AMS flowchart](https://i.imgur.com/xugiKS8.png)

The flowchart as shown above describes the basic programming flow that will be implementented in the _Accumulator Management System_ (AMS). A simple system that must maintain regulation of cell voltages and total output current. Any major deviation for longer than a given period as per the regulations as shown in the diagram and stated within the regulations page, will lead to the car shutting down immedaitely.

The AMS design has been focussed on using a dual-core lockstep (DCLS) design ensuring no faults such as Stuck-At faults or Seismic Event Upset (SEUs) will affect the design or any alternative implementations (e.g. using a microcontroller).

First a microcontroller core (MSP430 / NEO430) is implemented onto an FPGA. This core is shadowed by a similar core completing the exact same instructions with a delay. If the shadowing core does not have differences in output as the original, we can say that both cores are functioning correctly (in the almost impossible event that both cores failed with time distortion in between them as well, the fault would be unseen). 

The DCLS design ensures that system integrity is maintained, and in high noise environments and safety critical scenarios that there is a way to ensure that the system is operating is intented. and a basic operation of the design can be seen in the following diagram:
![System Diagram](http://g2f.nl/03xbtx6)