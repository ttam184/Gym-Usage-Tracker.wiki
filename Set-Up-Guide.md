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