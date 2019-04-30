### Basic Idea:  
LED dance floor would have 81 LEDs which are 3*3 tile dance floor each with 9 LEDs in a 3*3 matrix per tile, and each LED is controlled by 3 bits so there will be 243 bits in total. For each LED, those 3 bits can dedicated to the color, x, and y coordinate of each tile from the FPGA.

### Topology Design:
In order to save wire, so I will use 8 wires to connect the control blocks ，and 2 wires connect FPGA, and the last LED to the computer.Total we need 3.0 m wire.

### Timing:
Propagation speed in copper is about 2x10^8 meters/s. Then we multiplie 9 (the number of microcontrollers).The protocol I use is SPI, which supply over 10 Mps transmission. So to send 27 bit only take 2.7us.

### Cost:
LEDs ~ $81; microcontrollers ~ $7 ; FPGA ~ $149 ; wires ~ $2
- Total:~$239