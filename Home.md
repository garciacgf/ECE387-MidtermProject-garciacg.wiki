ECE 387 Midterm Project by Carlos Garcia-Fuentes

For this project I used an MPU 6050 Accelerometer Gyroscope chip. I interfaced this chip with an Arduino UNO R3. To program the microcontroller, I opted to use the Arduino IDE since it is already tailored towards the Arduino. Other materials required were an RGB LED light, a passive buzzer and a push button.

The goal of this project was to:
* Retrieve data from accelerometer data registers, process that data and store it, scale that data into the units I require (g's in this case) and:
   * While push button is pressed, use accelerometer data to determine what axis gravity is most acting upon. The three axes x y and z will be represented in the RGB LED by the colors Aqua, Yellow, and Purple respectively.
   *While push button is not pressed, use accelerometer data to categorize the accelerations the x and y axes are subjected to. Depending on the accelerations they are subjected to, the buzzer will produce a sound with a corresponding pitch. The higher the acceleration, the higher the frequency of the pitch. The z axis is not included because while the device is level, there is a constant acceleration of 1g due to gravity.

How to do it?
*Connecting the MPU 6050 to the Arduino was done by following the schematic seen below:
![Arduino MPU 6050 schematic](http://4.bp.blogspot.com/-Wh9klIhigzw/VQmwMGbMPpI/AAAAAAAAAq8/5_wTnPG5mAQ/s1600/arduino-mpu-6050_bb.png)

