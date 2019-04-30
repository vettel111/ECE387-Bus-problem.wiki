### Basic Idea:  
LED dance floor would have 9 LEDs which are in a 3 by 3 matrix, and each LED is controlled by 3 bits so there will be 27 bits in total. For each LED, those 3 bits can dedicated to the color, x, and y coordinate of each tile from the FPGA.

### Topology Design:
In order to save wire, so I will use 8 wires to connect the LEDs，and 2 wires connect FPGA, and the last LED to the computer