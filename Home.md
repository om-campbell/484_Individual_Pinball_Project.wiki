Welcome to the 484_Individual_Pinball_Project wiki!

Here I will discus my part in the pinball project separate from the group.

## Display 

The display will be positioned at the head of the pinball machine and pass information to the player via a [TFT](https://www.amazon.com/HiLetgo-Display-ILI9481-480X320-Mega2560/dp/B073R7Q8FF/ref=sr_1_6?crid=1D3QVJUC9YLO2&dib=eyJ2IjoiMSJ9.4XdANbTsatKg3IpRbPNklCKm_aGCQGUpqrqQE5YE12q3TrvVLr1u2hV_P7tmad0s_6WIA35ko_GlJGolQaktXRUfBoke-OmRFYO3tH5qlry-Teq-M0jCdqYMdufKqqPi8_cYf5nKma_8n_Z6LNyTJYWExnfhwc3CZGYcTeUlRrOHCcvIg5nbjtzDRye2W5AMGZjqOxRm2fTsPv3F_TWD6ES-F0eN4MhZ-zp-lv14oFY.321TvnoKqDWoNlMke8qqsFjiTSTcLCpLsiCPzqIIhb8&dib_tag=se&keywords=arduino+tft+screen&qid=1709512592&sprefix=arduino+tft+screen%2Caps%2C136&sr=8-6). The display is controlled by an arduino which will receive information from the various sensors to determine the state of the game including; how many balls are in the field, when a point has been scored, if there is an active multiplier, etc. From the display the player will be able to see what multiplier if any is active, the score, and graphics may possibly be added later on to match our theme. 

We used an arduino uno microcontroller clone to process the information from the game and display it to the screen. 6 Digital pins are used for the LCD and 4 are used for the various tripwire sensors receivers. 

### Schematic
The following image shows how the LCD is wired to the arduino
![image](https://github.com/om-campbell/484_Individual_Pinball_Project/assets/95777461/cbff060f-14b7-400d-baf6-167614743469)

## References
https://www.waveshare.com/wiki/2inch_LCD_Module?Amazon