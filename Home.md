Welcome to the 484_Individual_Pinball_Project wiki!

Here I will discus my part in the pinball project separate from the group.

## Display 
![329705283-20d9a2f8-a770-4ea8-940a-2e6816f70a2d](https://github.com/om-campbell/484_Individual_Pinball_Project/assets/95777461/d9ba793c-4653-40a9-b3d3-4355fa83715d)

The display is positioned at the head of the pinball machine and provides information to the player via an LCD. The display is controlled by an arduino which receives information from the various sensors to determine the state of the game including; how many balls are in the field, when a point has been scored, if there is an active multiplier, etc. From the display the player will be able to see what multiplier if any is active, the score, and graphics may possibly be added later on to match our theme. 

![Back Of Pinball Display](https://github.com/om-campbell/484_Individual_Pinball_Project/assets/95777461/1805d10f-cbc5-4238-ac23-7842e7e45cd4)
![Under the board](https://github.com/om-campbell/484_Individual_Pinball_Project/assets/95777461/fceb112d-1c67-4ce6-9710-4e60679b43c0)


LCD INFO
Interface: SPI
LCD type: IPS
Driver: ST7789V
Resolution: 240(V) x 320 (H) RGB
Display size: 30.60（H）x 40.80（V）mm
Pixel size: 0.0975（H）x 0.0975（V）mm
Dimension: 58 x 35 (mm)

We used an arduino uno microcontroller clone to process the information from the game and display it to the screen. 6 Digital pins are used for the LCD and 4 are used for the various tripwire sensors receivers. 

### Schematic
The following image shows how the LCD is wired to the arduino
![image](https://github.com/om-campbell/484_Individual_Pinball_Project/assets/95777461/cbff060f-14b7-400d-baf6-167614743469)

### Demo
https://youtube.com/shorts/967ty7Ltx_s?feature=share

### References
https://www.waveshare.com/wiki/2inch_LCD_Module?Amazon