Welcome to the MobileAgents wiki! This repository contains code for Arduino Romeo for Mobile Agent. 

### Connections:
Encoder left:
* A - to pin 2,
* B - to pin 8

Encoder right: (here inverse, because the right wheel will rotate in another direction than the other)
* A - to pin 9,
* B - to pin 3

Of course both to power supply.

Engines must be connected accordingly to the right sockets. 

Other connections are already made on Romeo board. IMPORTANT: To use a distance sensor the jumper with number 7 close to it has to be pull out. Then the pin number #7 needs to be connected to ECHO pin of a distance sensor and the microcontroller pin #11 to motor controller.
Pin 10 of microcontroller has to be connected to TRG of a distance sensor.

Connection pins are defined in `Defines.h`