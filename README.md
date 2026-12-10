# macronoxy
Arduino pro micro powered Macro pad, using an encoder

***WIP***  
This was a project I developed in my spare-time as an IT Assistant at my high school,
utilizing an Arduino Pro Micro as a macropad for inputting a variety of diagnostic keybinds.
I ended up producing and selling a few units to said high-school.
As I was a self-taught electronic hobbyist at the time, this project is very rudimentary, yet fully functional.
Not too many of the files have been uploaded to this project, but I plan to update this when I remember and have the spare time.

The firmware is designed to be infinitely expandable (until you hit the arduino storage limit)
utilizing manually coded commands within a switch statement, and another switch statement for displays on the 0.91 oled.
At some point, I plan to develop a PCB for this project, which will minimize the profile of the tool further.

The project utilizes common libraries within the Arduino IDE, and also uses [u8g2](https://github.com/olikraus/u8g2) to drive the display.  
You may need to install the Keyboard and EEPROM libraries within the editor if they are not bundled with the IDE.
