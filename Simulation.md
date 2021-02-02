# Overview

To ensure the AMS is properly implemented, we will develop a Python simulation of an AMS. It will check for all the same conditions that the real AMS will so that we can check what the actions should be (e.g. shut down).

This will be used with test data as generated in [susft/ams-testbed](https://github.com/sufst/ams-testbed) as well as being used with serial connections for real data from the car. This could be done from a laptop, however to make things cleaner we are planning to run this on a Pi or a MCU with embedded python. This board could either be connected to a monitor or a little LED display to show what the AMS is deciding.

# To do list
To do list
- [X] Make flowchart for high level description
- [ ] Begin coding from high level description - Week of 2 February
- [ ] Finish formulating algorithm according to conditions and rules, checking with wider team
- [ ] Finish developing algorithm
- [ ] Test simulation with test data files
- [ ] Port into embedded python or transfer onto Pi for using with car
- [ ] Move on to converting to real AMS with C/C++