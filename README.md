# Simple-LED-chaser-with-counter

Simple LED chaser that counts each round.
It works using a NE555 in asynchronous mode to generate a clock circuit for a CD4017.
The CD4017 outputs are connected to one 3mm LED each. 
The 10th output is also connected to a 4-bit counter (CD74HC93EE4). 
The 4-bit output from the counter is connected to a 7-Segment display (0-9).

Since the highest number it can display is a "9", an AND-Gate (SN74HC08NE4) is used.
10 in decimal equals 1010 in binary. Thus output Q1 & Q3 are connected to the AND-Gate, 
the output of the and gate loops back to CP1 & CP0 (used as reset).

