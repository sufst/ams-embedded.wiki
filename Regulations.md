## Power Regulations
* Formula Student regulations allow for the maximum power output from the accumulator to be 80 kW.
* Power limitation is achieved by increasing the accumulator circuit's resistance, thus limiting the current output, as described by Ohm's Law.
* Using Joule's Law, it is derived that limiting current output reduces the power output from the accumulator as well as the two quantities are directly proportional.

## Measurement Regulations
* For an accumulator management system (AMS), the Formula Student regulations require voltage readings of every cell, as well as temperature readings of most cells.
* Because of this, one clock cycle may require readings from over a hundred sensors.
* A measurement system can be either centralised or decentralised:
  * A centralised system has a single processing unit that receives the outputs of all of the sensors and carries out required computation.
  * A decentralised system has multiple processing units for each of the sensors (or groups of them). The outputs of the processing units are fed to a control unit which executes a management algorithm.

## Software Regulations
* The Formula Student regulations require the display of key telemetry data from the AMS onto a laptop/PC.
* For this, an appropriate graphical user interface (GUI) needs to be designed.
* The AMS is expected to communicate with the vehicle control unit (VCU) and the inverters via a CAN communication protocol.

## Testing Regulations
* Testing the AMS acts as a functionality check once the design is completed, before implementing it on a real accumulator.
* There are two stages of testing the AMS:
  * Hardware testing to verify sensor functionality: this is carried out on a small model of the accumulator. All sensors are required to be setup as they would be when used with a real accumulator.
  * Simulation testing to verify correct AMS response to varying accumulator conditions: artificial test scenarios and test data need to be created to assess the AMS control algorithm's performance.