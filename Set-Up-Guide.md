Note: These tutorials are for how you set up the non-coding portion of the project and  are written as if you are attempting to run my code or have written something similar. If you have a question about coding, my code in the github repository is pretty thoroughly commented, you can check out my list of references, or visit the [How it Works](https://github.com/ttam184/Gym-Usage-Tracker/wiki/How-it-Works) page, where the code logic is touched upon.


## Setting up the Server(Arduino Ethernet Shield):

1. Place the Arduino Ethernet Shield on top of the Arduino, while making sure that all of the pins are actually socketed into the arduino. If not careful, they could become bent out of place instead, which would leave that port inoperable.
2. Open Windows Task Manager on a computer connected to the network you are planning on hooking the arduino up to.
3. Click more details.
4. Go to the performance tab.
5. Look at ipv4 under the wireless or ethernet section.
6. Record the first 3 numbers listed (Ex. 172 25 55). 
7. Open up the project code
8. Input the three recorded numbers on the two lines IPAddress ip(); and IPAddress gateway(); each separated by a comma. (This address is specific to each network and is required for a device to be recognized by the network)
9. Insert a random number between 1 and 999 as a fourth number on these lines, also separated by a comma. (This will function as the device’s specific address on the network. If the number is already taken, another will be assigned by the network. Whether your inputted number is used or not does not affect functionality.)
10. Plug the Arduino into the network using an ethernet cable
11. Open the Arduino’s serial monitor.
12. Run the code. 
13. The ip address for the arduino will appear on the serial monitor. (Ex. 172.25.55.66)
14. Record this address.
15. Get on a computer within the same network as the Arduino Ethernet Shield.
16. Open a web browser of choice (Chrome, IE, etc.)
17. Enter the recorded IP address into the address bar of the web browser.
18. The website being hosted by the Arduino should be displayed in the browser.
19. To check current information, refresh the page. It does not automatically update.

## Transmitter Arduino and Receiver Arduino(RF24 Chips):

1. Use Male/Female wires to attach the transceiver chip to the Arduino as shown below.

![](https://cdn-images-1.medium.com/max/800/1*W76FE0DxVTVXGGC4mw-xvg.png)

[Link to Web-page Hosting the Image](https://medium.com/@benjamindavidfraser/arduino-nrf24l01-communications-947e1acb33fb)

2. Remember that if you cheaped out on the transceiver chips, you’ll need to place a 100 mf capacitor across the ground and 3.3 volts. This means that you’ll need to use a breadboard as well since you’ll need to put the ground and 3.3 volts into the board to be able to place the capacitor across them.
3. Import the RF24 library from my repository or from the repository at this link: https://github.com/nRF24/RF24

## Connecting the Receiver Arduino and Transmitter Arduino:
Due to the overlapping digital input and output pins on the Arduino Ethernet Shield and the RF24 Transceiver Chips, they can’t be hooked up to the same Arduino. However, any of the open digital pins can be used to send a high or low signal between the Arduinos. For this project, there are six different signals that need to be sent from the Receiver Arduino and the Server Arduino. These signals are the currently in use signal and currently not in use signal for each of the three pieces of gym equipment. So, they can be sent over with only 3 connecting wires sending high and low signals. Each wire represents a piece of gym equipment, with a low signal being in use and a high signal being not in use. This is a satisfactory method of communication when there are only 3 pieces of gym equipment, but for an actual gym, its likely that they'll easily have over 10 pieces of equipment. In that example, 10 pieces of gym equipment would be around 20 different signals. So, with five wires used as a five bit decoder, you could transmit up to 32 different signals. Then, whenever there was a need for more signals, you could just add another wire to double the amount of possible signals again.

## Sensor Set Up:
### Touch Sensor:

![](https://i2.wp.com/henrysbench.capnfatz.com/wp-content/uploads/2015/07/Capacitive-Touch-Sensor-Pin-Outs.png)

A relatively easy sensor to set up. Simply connect the SIG prong to whatever pin you want to use as input on the Arduino, connect the VCC prong to 5 volts, and wire the GND prong to a ground.

### Push Button:

![](https://www.allaboutcircuits.com/uploads/articles/raspberry-pi-pushbutton-fritzing.png?v=1469412071421)

You can set up this sensor exactly how its shown in the image. However, you may need to set a resistor from the power supply to between the push button prong and wire connected to the input ping.

### Photoresistor:

![](https://www.arduino.cc/en/uploads/Tutorial/PhotoCellA0.png)

Set up the photoresistor as shown in this schematic. However, it is important to note that unlike the previous sensors, this one needs to use an Analog Input Pin instead of a Digital Input Pin.