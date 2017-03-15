![](https://github.com/wang-dw/Distance/blob/master/Media/Complete.jpg)

## Ultrasonic Ranging sensor

### How it Works
The ultrasonic sensor works by emitting an ultrasound at 40 kHz. It travels through the air and will bounce back once it collides with an object resulting in a travel time. Using the travel time and the speed of sound, you can calculate the distance by multiplying the travel time by the speed of sound and dividing it by 2.

### Parts Required
![](https://github.com/wang-dw/Distance/blob/master/Media/Components.png)
* Arduino Uno
* HC-SR04 Ultrasonic sensor
* 16x2 LCD
* Breadboard

The components I will be using are the the SunFounder HC-SR04 Ultrasonic Module, OSEPP 16x2 LCD Display, and the Arduino Uno.

### Connecting Components
![](https://github.com/wang-dw/Distance/blob/master/Media/Setup.png)
The components are connected together as shown in the diagram. 

### Code
For the code, I referenced the tutorial for ping and LCD on the official Arduino site. The ping tutorial only had 3 pins total for their ultrasonic sensor so I had to extend it and give it a echo and trigger pin instead of just a ping pin.
 
![](https://github.com/wang-dw/Distance/blob/master/Media/Pin_Code.PNG)

For displaying the distance, I displayed it in inches on one line and centimeters on another. I set it so it would display "Out of Range" if the distance was over 4 meters.

![](https://github.com/wang-dw/Distance/blob/master/Media/Pin_Code.PNG)

### Issues
There wasn't too many issues with this. The only thing is the contrast of the LCD which could be changed with a potentiometer and resistors but I did not have a potentiometer with me at the time.

### Citations
**Ultrasonic Sensor** (Accessed: 2/19/17)
* https://www.sunfounder.com/wiki/index.php?title=Ultrasonic_Module
* https://www.arduino.cc/en/Tutorial/Ping

**LCD** (Accessed: 3/12/17)
* http://www.instructables.com/id/Arduino-LCD-Project-for-Measuring-Distance/
* http://www.alliedelec.com/m/d/2e7b71edaeae8a190718d7e8ab392502.pdf
* https://www.arduino.cc/en/Tutorial/LiquidCrystalDisplay