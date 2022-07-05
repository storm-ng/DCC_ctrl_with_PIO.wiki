Welcome to the DCC_ctrl_with_PIO wiki!

# Introduction
I bought an Arduino Nano RP2040 Connect for this project because:
- I wanted to get familiar with the RP2040 and its components
- I like the PIO to generate DCC formatted bits and not loose CPU time on bit-banging. 
(Although bit-banging worked fine on a SAMD51, I find dedicated hardware more sophisticated.)
- It has wifi, mic and 3-axis onboard

## Getting the PIO to work with the Arduino env
Using the pico SDK enabled me to use the PIO, but it lacks the Arduino libraries for the Arduino peripherals, like the wifiNina.
The https://github.com/earlephilhower/arduino-pico setup works fine, integrating the pico SDK with the Arduino env. But I could not make the lib work with the other standard libs like wifiNina.
For me the solution was to install the Arduino RP2040 Nano RP2040 Connect board files. Then add to the pio.h the missing code to run the PIO, see file addTo_pio.h.txt for the howto. With the addition the compiler started by the Arduino env, has the necessary variables to build the project. 
The pico SDK is still required to assemble the header file for running the pio programm.

To create the DCC_tx.pio.h I used the pico SDK installed per default.
/home/ruud/pico/pico-sdk/tools/pioasm/build/pioasm DCC_tx.pio DCC_tx.pio.h
And made this file part of the Arduino header files to include.

## Speed control
For the trains I created a train class. The variables can be set per potmeter with a static address, or using mqtt received messages updating the address and speed. The potmeter is mainly for test / debug purposes

## MQTT
I tried to run the mqtt message updates in a separate task, but ran into issues. I expect that the wifinina library is not re-entrant, so checking connectivity while message updates come in, fails. 
The current solution is to put the mqtt updates in the Arduino loop.

## Future plans
- Clean up data structure
- Support Extended packet formats specified by the NMRA RP 9.2.1
- Railcom, read DCC data from a train, during pre-amble time.
- Sound controlled speed settings? No idea is that is at all possible.

## Other plans
Build a DCC programmer



