Welcome to the Reaction-Wheel wiki!

## Inspiration

A reaction wheel, or momentum wheel, uses the angular momentum generated when the motor spins the wheel mass in order to generate a reaction momentum on the frame so that it can change it's angular velocity. A device called the Cubli, created at ETH Zurich[\[1\]](http://www.idsc.ethz.ch/research-dandrea/research-projects/cubli.html), utilizes 3 of these within a cube that allows it to stabilize on an edge and even a corner, even after experiencing an excitation force or when the floor it stands on changes dynamically. It's 3 mass wheels are parallel to one plane, either the X, Y, or Z plane. By spinning these masses in accordance to it's position and the excitation it experiences it is able to balance itself in 3 dimensions. I have built a test rig based off of the 1-D Cubli test. The rig constrains a square frame by only allowing it to rotate about one corner. The motor is attached to a mount connected to the frame, this allows the wheel mass to be close to the frame.

![Test Rig](https://github.com/LoyMcGuire/Reaction-Wheel/blob/master/IMG_20170316_221148310.jpg)

![Test Rig Angled](https://github.com/LoyMcGuire/Reaction-Wheel/blob/master/IMG_20170316_221343862.jpg?raw=true)
 
## The Sensor

The sensor used is the MPU 6050 IMU(Inertial Measuring Unit). This chip has a 3 DOF accelerometer and 3 DOF gyroscope. The range of each sensor can be chosen when setting up the chip. The gyroscope ranges are 250, 500, 1000, and 2000 degrees/second, while the accelerometer ranges are 2g, 4g, 8g, and 16g. The higher the range the less precision it has, so for my purpose I chose 250 degrees/second for the gyroscope and 2g for the accelerometer.

## What I Did

#### Determining the Angle

To find the orientation of the frame, the IMU reads the accelerometer to determine how the force of gravity is affecting it. If it is reading 1g in the X direction and 0 in the Y and Z directions, it can be seen that the gravity vector is straight down in the X direction. If it is reading 0.707 in the X and Y directions and 0 in the Z direction we can calculate that it is 45 degrees in the X-Y plane.

#### Calibrating

I have incorporated a calibrate feature into my test rig for the acceleration. It is a push button, when it is held down it a counter starts. For each instance that the sensor takes a set of readings it adds one to the counter until it has counted 5 sets. The 5 sets of readings are averaged for each of their respective dimensions. This reduces the chance noise will negatively influence the calibration. The calibration then sets the current position to be its origin.

#### The Goal
The current ESC that I have set this up with is only one-directional. Because of this I have designed the test rig to reverse it's direction when excited towards only it's right side. Full balancing capabilities require a reversible ESC, so the goal became making the motor spin based on it's angular position and angular velocity in order to reverse it's direction enough to make it tip over to the opposite side of the excitation force's direction.

#### Determining Motor Speed
This was done by basing the angular position off of the G force in the Y direction. When fully upright, I have set the rig up so that it should read 1g in the X direction and 0g in the Y direction. As it rotates right the X direction decreases and the Y direction increases. At 90 degrees it reads 0g in the X direction and 1g in the Y direction. Using this knowledge I used the calibrated Y direction to determine how fast the motor needed to spin to reverse itself, since it starts at 0 it wouldn't do anything at rest, but as it rotates and increases in the Y direction, the motor speed is augmented by a multiple of Y so it increases as well, allowing it to recover from different angular displacements.

In order to determine if the frame was traveling downward, requiring the motor to spin faster in order to recover, or if the frame was heading upward recovering, the motor speed was also augmented by a multiple of the angular velocity about the Z axis.

The initial value the motor starts spinning at was 50. Through testing the motor was found to seem to stop increasing it's speed around the value 130. When testing the motor with a wheel attached, it was found that in order to keep it at a safe angular velocity that still allowed it to reverse it's direction within a reasonable angular displacement the value needed to be under about 60. There is a safety placed within the code that doesn't allow the speed to exceed the 60 value.  

## Time Breakdown

Learning concepts: 4 hours

CAD modeling testing rig: 8 hours

3D printing: 11 hours

Selecting/Purchasing parts: 2 hours

Assembling test rig: 1 hour

Coding: 8 hours

## Schematic

![Schematic](https://github.com/LoyMcGuire/Reaction-Wheel/blob/master/Schematic.jpg?raw=true)

## Video of Progress

<https://youtu.be/JNfCMK-XPKg>

## The Future

The system has room for improvement. I am going to implement a reversible ESC in order to enable it to balance upright instead of only reversing direction. Also, the system as it is now causes a lot of vibrations, and since the accelerometer is attached directly to the rig it experiences those vibrations, causing it to experience a lot of noise that interferes when trying to balance it upright. I am searching for a damping mechanism so that I can reduce these vibrations, allowing the IMU to give accurate readings. I have also been looking into creating a PID equation in order to balance the frame, and will be developing that further as I get other components to improve the performance of the reaction wheel.

### Annotated References

This resource gave me the Cubli which inspired my midterm, as well as provided me videos and publications which gave me more details about how to make and test my project.

[1] <http://www.idsc.ethz.ch/research-dandrea/research-projects/cubli.html>   2/8/17

This video laid out all the details of how to use the MPU 6050. It taught me how to reference and use the register map and how to set up the sensor, as well as provided further resources to help me use it in my code

[2] <https://www.youtube.com/watch?v=M9lZ5Qy5S2s>  2/13/17 

This is the link to the code from the video from [2]

[3] <https://github.com/VRomanov89/EEEnthusiast/blob/master/MPU-6050%20Implementation/MPU6050_Implementation/MPU6050_Implementation.ino>   2/13/17

This video taught me the basics of how to set up and run a brushless DC motor through an arduino

[4] <https://www.youtube.com/watch?v=Kp0aSLpxgEE>   3/15/17