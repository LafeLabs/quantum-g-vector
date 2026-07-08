# [quantum-g-vector](https://github.com/lafelabs/quantum-g-vector/)

1. Measure acceleration using MEMS sensor and average it a little bit to remove noise
2. Normalize to the acceleration due to gravity on Earth, 9.8 m/s^2
3. Apply quantization rule which maps each component of the vector to an integer in the range from 0 through 4, with 0 repreenting "upside down", 4 representing "right side up", 2 representing "sideways", and 1 and 3 representing the mid way points.
4. Report these three integers as variables over serial which can be plotted in Mu
5. Report data over Bluetooth which can be read over Python 
6. Pass data from a Python loop quantum-g-vector.py to quantum-g-vector.html which runs sketch.js
7. sketch.js converts the quantized g vectors all together to a set of three quantized pendulums which can each be in eight positions
8. sketch.js turns these three numbers into frequencies of three sine tones
9. sketch.js measures fft to extract values of the three tones so that it can replicate from machine to machine with audio control

## Physical Stack

 - Stick
 - USB C cable
 - USB C to USB micro adapter
 - Adafruit Bluefruit Sense nRF5280
 - LiPo battery
 - On/off switch between EN and GND on Feater
 - electrical tape
 - Personal computer 
 - soldering iron and solder
 
## Software Stack

 - P5.JS
 - Serial
 - Web sockets
 - JSON
 - Bluetooth
 - circuit python
 - php
 - Apache
 - 


