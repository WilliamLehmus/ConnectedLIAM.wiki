# Welcome to the ConnectedLIAM wiki!# 

This wiki explains how to connect your LIAM diy lawnmower using wifi and a IoT phone app called Blynk. 
There are two parts. If you only want to connect your lawnmower you only need to follow the guide for LIAM. 
If you also want to connect your base station you have to follow that guide as well.

Addon to LIAM diy lawnmower which adds wifi connectivity, remote monitoring and control. I´ve also created an additional mod that adds wifi to the base station for remote monitoring and control

This is a addon to Liam diy lawnmower found at: 
1) GITHUB: https://github.com/sm6yvr/liam 
2) FACEBOOK: https://www.facebook.com/groups/319588508137220/ 
3) PARTS STORE: http://www.microcutter.se/

### Parts needed:
1) a working Liam DIY Lawnmower running the original Liam Code on an arduino. This addon has been tested with the latest version 5.4
2) A Node-MCU microcontroller. It´s a 3.3v microcontroller that is 5v tolerant which makes it easy to connect to an arduino
3) male to female dupont cables (standard arduino cables..)

## Software needed:
1) BLYNK arduino library (Found in library manager in Arduino IDE)
2) BLYNK phone app
3) If you don't already know how to add support for NODE-MCU follow this guide:
https://www.instructables.com/id/Quick-Start-to-Nodemcu-ESP8266-on-Arduino-IDE/
4) ESPcoms.ino. Put this in your Liam folder.
5) Liam_ESP_addon.ino. Change the wifi details and add your Blynk token and then upload this to your ESP


## Connections:
1) NODE-MCU TX -> Morgan Shield Bluetooth RX
2) NODE-MCU RX -> Morgan shield Bluetooth TX
3) NODE-MCU GND -> Morgan shield GND.

## Modifications to original LIAM Code:
A lot of effort has been put in to making this mod as simple as possible to add but since LIAM was never meant to be connected some modifications to the code are necessary.

Look in ESPcoms.ino file and follow the instructions. You need to copy some variables to global variable space
and to void loop and also add some lines for reading the state of Liam. 



_---- THIS PART IS OUTDATED DUE TO NEW INFO, KEEPING IT HERE UNTIL CONFIRMED NEW METHOD WORKS----_
_Search for all instances of 'state' in all files through arduino IDE and add this line below all. _
_mowerData.activity = state; _
_States are the different activites of Liam. There are six of them, for instance: MOWING, LOOKING FOR BWF, DOCKING, CHARGIN etc.. To correctly make ConnectedLiam report the different states you need to fetch the states wherever they change in the original code._

_For instance, when you search for state you will find lines like:_

_`Switch(state) {`_

  _`case MOWING: `_

   _`mowerData.activity = state; //<--You need to assign the state everytime the state in the code changes `_

   _`doMowing(); `_

   _`break;`_
_------------------------------------------------------------------------------------------_