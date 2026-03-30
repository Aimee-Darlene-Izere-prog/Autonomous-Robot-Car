LC-3 assembly code for Robot Car Project
AUTHOR: AIMEE DARLENE IZERE

ABOUT THE PROJECT

The two sensor values LR are placed in the Line Sensor Data Register (LSDR),a memory-mapped device register.
The LSDR is mapped to LC-3 address 0x4000.
Bits 1-0 correspond to the LR sensor values.
The remaining bits of the LSDR are unused.
You should ignore Bits 15-2.

Wheel Drive Control Register (WDCR).
This is an output register mapped to address 0x4010.
Bits 3-0 control the left-front, right-front, left-rear, and right-rear motors respectively. For each of these control bits, setting it to zero moves it forward and setting it to one moves it backward.
For example, the binary value 0000 would steer the car forward and the value 1010 would cause the car to turn to the left.
Bits 15-4 of WDCR are unused. You can write to WDCR by storing the value you wish to address 0x4010.
