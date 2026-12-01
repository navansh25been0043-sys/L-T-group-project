Arduino UNO ultrasonic + I2C LCD interface PCB
Board: 100 x 75 mm, 2-layer, 1.6 mm FR4, 1 oz copper.
Arduino is external; J1 is a 1x10 2.54 mm header. Pin order top-to-bottom: D2,D3,D4,D5,D9,D10,A4/SDA,A5/SCL,+5V,GND.
J3 HC-SR04 header top-to-bottom: +5V, TRIG(D9), ECHO(D10), GND. J4 I2C LCD header top-to-bottom: GND,+5V,SDA(A4),SCL(A5).
LEDs: fit 3 x 5mm LEDs at LED1-LED3 pads. Fit 3 x axial resistors at R1-R3 pads. Recommended 220 ohm for 5V indicator LEDs. BZ is a 2-pin passive/active buzzer footprint (2.54 mm/6 mm pad spacing as laid out).
IMPORTANT: This is an interface/breakout PCB inferred from the wiring image and confirmed Arduino pin assignments, not an electrically verified recreation of the original drawing. Check the exact LCD backpack connector order, HC-SR04 orientation, LED polarity, buzzer pin spacing and resistor value against your parts before fabrication. Gerbers are provided as a starting design; have the PCB checked in an EDA tool before ordering.
BOM: 1x 1x10 header J1; 1x 1x4 header J3; 1x 1x4 header J4; 3x 220R resistors; 3x 5mm LEDs; 1x 2-pin buzzer.
