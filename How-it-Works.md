The Gym-Usage-Tracker website uses four Arduinos. Two Arduinos linked together form the website/data uploading portion of the project and then two other Arduinos each individually collect data from sensors and then send that data to the two linked Arduinos to be placed onto a webpage.

## Receiver and Web Server Arduinos:

![](https://i.imgur.com/ta1yosC.jpg)

The above image shows a linked system of an Arduino hooked up with an Ethernet Shield and an Arduino with a transceiver chip. These two Arduinos basically work as one unit. The Arduino that is hooked up with a transceiver chip receives data from the other Arduinos that are hooked up with different sensors and then forwards that information to the Arduino that is connected to the internet with an Ethernet Shield. The Arduino with the Ethernet shield hosts a website online, that it then posts the received information to. 

## Sensor Arduinos:

![](https://i.imgur.com/lkFnIBf.jpg)

This image shows two different Arduinos that are hooked up separately, despite sharing a bread board. Each of the Arduinos are connected a transceiver chip and a sensor. These Arduinos use their transceiver chips to send signals to the Receiver Arduino, based on the different inputs that they have received from their sensors.

## Webpage:

![](https://i.imgur.com/k0boOIf.jpg)

This picture is of the website that the Arduino with the Ethernet Shield hosts. It has three different headings, which represent the three different pieces of gym equipment that are being monitored by the Sensor Arduinos. Under each header is whether the piece of equipment is in use and how many seconds its been in use for in the last minute. The line regarding whether the piece of equipment is in use was simple. It is a simple boolean that changes which line is displayed based on whether or not the last received signal said that the piece of gym equipment was in use or not. However, the amount of seconds the piece of equipment was in use for in the last minute was a bit more complicated. Instead of using a timer, it actually uses an int array of length 60. Then, every second it places a 1 into a point in the array if the equipment is in use or a 0 if it is not in use. When it reaches the end of the array, it simply loops back to the beginning and starts overwriting the values. So, the value of seconds on the page is actually the summation of the equipment's int array. This allows the system to accurately keep track of how many seconds in the last minute a piece of equipment has been in use for.

