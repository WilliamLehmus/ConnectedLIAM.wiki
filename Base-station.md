# Connected Base station
### !Note. The current code might cause a timing issue with the BWF driver. 
### If you aren't sure what you´re doing wait with the base station and do only the lawnmower for now
### This will be sorted out eventually in future versions

It´s easy to add a connected base station to your LIAM lawnmower. 
Replace whatever microcontroller you currently have in your base station with a NODE-MCU. 
Connect D1 and D2 on NODE-MCU to the motordriver as shown in the image and change the wifi details in the 
basestation arduino file and upload it. 
The L298n motor shield have three ports on the power section. 
1) L298n GND - NODE-MCU GND and also power supply GND. 
2) L298n 5v out (middle connection - NODE-MCU Vin
3) L298n In - Connect your power supply to the base station here.

The configuration of the Blynk phone app is done in the same way as for the lawnmower. 
Just add the relevant modules and channels.

![ESP Base station](https://i.postimg.cc/fyqS5nc0/ESP-Basestation.jpg)