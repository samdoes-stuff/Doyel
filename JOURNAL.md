# 03/12/2026 

It has been quite a few days since Crossroad launched (a hackclub program). Communicating with my friends, I decided to work for Crossroad and Give my UAV a second life. 

I originally designed the motherboard of the UAV for Horizos Arcana. Now it is time to work on the other parts of it. 

This section will contain the whole journey of ESC making for my UAV. GOD SPEED!

Exploring the scopes for my project and deciding which will be better for me. Just filtering through ideas and got stuck in a specific idea. 

Rather than working on ESC first, i will work on Line follower Robot. I will try to make that work.

Most of the time spent of researching. The photo reflective sensors for LFR is a great pain. 

Rather than just copying the sensor board or buying a after market, I am trying to make my own. The biggest problem that I am gettign is the orientation of Resistor and Caps for the sensor.

There is so much you can do if you notice the small details, I am following this guide from [Pololu](https://www.pololu.com/product/4115)

Nothing for the schem right now. So update is just that

![alt text](Image/image.png)

## Recording 
https://lapse.hackclub.com/timelapse/qz0zXLF3QY7W <br>
https://lapse.hackclub.com/timelapse/qz0zXLF3QY7W

# 04/12/2026

Started to get hang of the sensors. Pololu guides are insane for study. 

For my specific use case, I am working with [QTRX-MD-16A](https://www.pololu.com/product/4456)

After some study and research, I decided to change the sensors from QRE1113GR to [DYWH-ITR1502SR40A/08T](https://www.lcsc.com/product-detail/C42422352.html)

Finally started on Schem. 

![alt text](Image/image1.png)

Such a shame for me!! I just worked for an hour without turning on lapse. I am do dumb ahh

Finished the day by working on the sensors and making some progress. Not much progress on the schematics 

## Recording 
https://lapse.hackclub.com/timelapse/p6ssY3DdQcFu <br>

# 05/12/2026

Still confused about the sensor. Safe to say I don't know a single thing about Line follower. Reviewing couple of open source project, I got to find the sensors are basically IR sensor and Ambient light. 

The main problem with my current setup is the resistor value and some reference design. Withiout that, I am finding no clue how to progress with that. 

Spending a lot of time by the way to figure out how this portion works rathen than copying and pasting.

![alt text](Image/image2.png)

Finally found some guidance on that. 

Instead of using a MUX for ADC sensors, I have decided to use 16 Independent ADC channel to my MCU so that it has faster sampling rates. 

Based on my requirements STM32G4 family is a good choice. Now looking into the datasheets. 

Also, learnt about what is DMA (Direct Memory Access). Apperently it gives faster response which is great for me. 

Now I have a serious question? As I am giving very detailed attention to detail, will they make a lfr faster? Actually what parameters make a lfr faster?


Leaving sensors for now. Focusing on devboard first. 

This devboard will be made using STM32G431RBT6

Finished the pinout of the devboard

![alt text](Image/dev1.png)

Worked on the SPI Flash, done the decoupling, vref too

![alt text](Image/dev2.png)