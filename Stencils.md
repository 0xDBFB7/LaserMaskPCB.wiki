Some boring preamble on my thought process:

The Particle P1 processor/wifi module that we were using had a fine-pitch leadless, non-castellated package. We had no end of difficulty soldering this device. 

Standard packages typically have some tolerance in the amount of solder paste, and allow for visual inspection of connections.

With this package, 75% of our prototype boards had invisibly shorted pins, or pins which were just barely connected, with very high impedance. 

Many days were wasted tracking down issues that didn't make any sense; in one case, an external timer interrupt fired hundreds of microseconds too late, which ended up being caused by the pin having an extremely high impedance.

https://community.particle.io/t/cant-detect-short-pulses-with-gpio/16682/2



 Standard hot-air rework was neigh impossible, and usually destroyed the prototype and module.
