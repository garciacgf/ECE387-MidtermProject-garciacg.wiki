ECE 387 Midterm Project by Carlos Garcia-Fuentes

For this project I used an MPU 6050 Accelerometer Gyroscope chip. I interfaced this chip with an Arduino UNO R3. To program the microcontroller, I opted to use the Arduino IDE since it is already tailored towards the Arduino. Other materials required were an RGB LED light, a passive buzzer, three 250 Ohm resistors for the LED light, and one 10k Ohms resistor for the push button.

The goal of this project was to:
* Retrieve data from accelerometer data registers, process that data and store it, scale that data into the units I require (g's in this case) and:
   * While push button is pressed, use accelerometer data to determine what axis gravity is most acting upon. The three axes x y and z will be represented in the RGB LED by the colors Aqua, Yellow, and Purple respectively.
   * While push button is not pressed, use accelerometer data to categorize the accelerations the x and y axes are subjected to. Depending on the accelerations they are subjected to, the buzzer will produce a sound with a corresponding pitch. The higher the acceleration, the higher the frequency of the pitch. The z axis is not included because while the device is level, there is a constant acceleration of 1g due to gravity.

How to do it?
* Connecting the MPU 6050 to the Arduino was done by following the schematic seen below, however note that in my implementation AD0 was pulled to ground through a wire (even though it is internally pulled to ground) just to be safe and the interrupt pin was not used:
![Arduino MPU 6050 schematic](http://4.bp.blogspot.com/-Wh9klIhigzw/VQmwMGbMPpI/AAAAAAAAAq8/5_wTnPG5mAQ/s1600/arduino-mpu-6050_bb.png)

* Connecting the passive buzzer to the Arduino was done as in the schematic seen below:
![Passive Buzzer Schematic](https://www.arduino.cc/en/uploads/Tutorial/Tone_Fritzing.png)

* Connecting the RGB LED light was done as follows:
![RGB LED schematic](https://cdn.sparkfun.com/assets/learn_tutorials/3/1/0/Arduino_circuit_02_01.png)

* Connecting Push Button to Arduino was done as follows:
![Push Button schematic](https://4c3q4z2euxqn29mk0e34ayce-wpengine.netdna-ssl.com/wp-content/uploads/2014/01/13-Debounce-Resized.jpg)

I used the [register map](https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Register-Map1.pdf) and the [data sheet](https://store.invensense.com/datasheets/invensense/MPU-6050_DataSheet_V3%204.pdf) a lot for this project.
The base code of each aspect of the project can be found in the code section.
Many thanks to GitHub user VRomanov89 for his code on how to read raw data from MPU 6050. I did not want to use the I2Cdev library or the MPU6050 library because I wanted to understand how to intereact with the registers at a lower level and how the accelerometer conveyed data. VRomanov89's code made it clear how the chip communicated as well as how to actually communicate with it. Therefore, the only library I used was the Wire.h library.
Many thanks as well to HowToMechatronics.com for their explanation and sample code on how to use an [RGB LED light](https://howtomechatronics.com/tutorials/arduino/how-to-use-a-rgb-led-with-arduino/).
Passive buzzers are harder to use than active buzzers, however they provide control over pitch using, in my project's case, the tone function. Credit goes to MyBGSU for the [tutorial and sample code](https://bgsu.instructure.com/courses/1157282/pages/tutorial-passive-buzzer). Also, I used the sample code from ProgrammingElectronics.com to [use the push button](https://programmingelectronics.com/tutorial-17-using-a-button-old-version/).

These sources were all accessed for the first time on March 5th.


