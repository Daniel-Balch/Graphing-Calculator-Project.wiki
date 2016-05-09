ECE387C (Embedded Systems)
Professor Yamuna Rajasekhar
Final Individual Project Report
8 May 2016

# Introduction

For my final project in ECE 387, I set out to make a relatively simple graphing calculator using an Arduino Uno, a Newhaven Display NHD‐320240WG‐BxTFH‐VZ# monochrome graphics LCD display (with built-in Epson SID13700 controller), and a Grayhill 20-button keypad. I did not use any outside libraries for the display. I did find a few libraries for the SID13700 controller (not configured for my specific display), but I wasn't sure of their quality, and felt that I could interface with the LCD using purely my own code. And perhaps my code would have worked with the LCD, but I was not able to finish it or test it before the project deadline. I also tried to write a much simpler demo version of my code to just draw some basic shapes, but unfortunately I also started on that task a little too late (it would have taken at least another hour or two to have the demo code ready for testing and to set up the hardware). The display interface was much more complicated than I had hoped for, and I feel that finishing this project on time (given all the work I needed to do in my other classes) would have been challenging even with the use of an external display library. Additionally, I realized that my conception of how the keypad needed to be wired to the Arduino was incorrect, and there simply weren't enough pins for me to use it and the display together, even if I had used the analog pins as I had planned. My attempts to figure out how to solve this problem by reducing the number of pins needed for the keypad with logic gates (it needed at least 4 pins of input, and had 4-5 outputs depending on configuration) unfortunately contributed to my inability to finish this project on time.

# Hardware Design
Below is a rough circuit diagram showing how I had planned to use the hardware:
![](https://drive.google.com/file/d/0B_E-BijOO-tcY2Rudl9IM0tBMjA/view?usp=sharing)

And here is a list of which pins on what the display pins would have been connected to:
Pin Layout:
Pin 1 Connected to Ground
Pin 2 Connected to +5V
Pin 3 Connected to Potentiometer connected to -18.8 to -24 V)
Pin 4 (A0) connected to Arduino pin 10
Pin 5 (R/W) connected to ground
pin 6 (E - falling edge) connected to Arduino pin 11 (active high, causes display to read pins on falling edge)
Pins 14-7 (DB7-0) on display connected to pins 9-2 on Arduino
Pin 15 (chip select) connected to ground? (active low; "connected to decoder"; enables SID13700F01)
Pin 16 (reset) connected to Arduino pin 12
Pins 17-20 not connected

The display connector and cable were available from the manufacturer (Newhaven Display), and did not need any soldering (they had a snap-and-clamp feature). I would have also added a logic inverter (not shown above) and AND gate to prevent power from being sent to the display during a reset (the spec sheet specifically warned against allowing voltage to run across the display during a reset). 

# Software Overview
A block diagram of my original software design is shown below:
https://drive.google.com/file/d/0B_E-BijOO-tcUUFyLWRFREdoWWs/view?usp=sharing

Ultimately, I decided to have my software use timer-based interrupts both for reading input from the keypad and for sending data (and the clock signal) to the display. The rest of my code would have been driven by user input, and would not have done much besides shown the calculator's command line prompt in the absence of any button presses.

