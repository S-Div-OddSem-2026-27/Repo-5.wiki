<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 1 []"><span>Pertinent Information</span></h2><h3><span>Research Questions</span></h3>
No. | Question | Findings
-- | -- | --
1 | What information sources should be searched? | Sources about components, working principles, assembly procedures, component significance, and project cost.
2 | What existing solutions address this problem? | IMU-based controllers, flex-sensor or piezoresistive gloves, and optical or infrared gesture-sensing modules.
3 | Have DIY projects been reviewed? | Yes. DIY hand gesture controlled robot projects have been reviewed.

<h3><span>Existing Solutions</span></h3><h4><span>1. Arduino Gesture-Controlled Robot</span></h4><p><span>This approach reads hand movement using sensors and maps the readings to robot movement commands. The CircuitDigest example uses an Arduino, MPU6050, nRF24L01 wireless modules, motor driver, and DC motors.</span></p><p></p><p><em><span>Image and project reference: </span></em><a href="https://circuitdigest.com/microcontroller-projects/gesture-controlled-robot-using-arduino"><em><span>CircuitDigest — Gesture Controlled Robot Using Arduino</span></em></a><em><span>.</span></em></p><h4><span>2. Accelerometer-Based Gesture Control</span></h4><p><span>An accelerometer measures hand orientation or movement. The controller interprets those readings as commands such as forward, backward, left, and right. This is a relatively direct approach for controlling a robot through hand tilt.</span></p><p><em><span>Reference: </span></em><a href="https://www.instructables.com/Gesture-Controlled-Robot-Using-Arduino-1/"><em><span>Instructables — Gesture Controlled Robot Using Arduino</span></em></a><em><span>.</span></em></p><h4><span>3. MPU6050 Hand Controller with Wireless Link</span></h4><p><span>The MPU6050 measures hand orientation and motion. A controller maps the readings to movement commands and sends them wirelessly to the robot. The Arduino Project Hub example uses the MPU6050 with nRF24L01 modules.</span></p><p><em><span>Reference: </span></em><a href="https://projecthub.arduino.cc/shreyas_arbatti/gesture-controlled-car-using-nrf24l01-and-mpu6050-8a719a"><em><span>Arduino Project Hub — Gesture Controlled Car Using nRF24L01 and MPU6050</span></em></a><em><span>.</span></em></p><h4><span>4. Flex-Sensor Glove</span></h4><p><span>Flex sensors measure finger bending. Different finger positions can be assigned to different robot commands. This approach requires the user to wear a glove</span></p><h4><span>5. Optical Gesture Sensor</span></h4><p><span>An optical gesture sensor can recognize predefined movements such as left, right, up, and down without requiring a wearable glove.</span></p><h4><span>6. Bluetooth Gesture Control</span></h4><p><span>A controller can transmit gesture commands to the robot through Bluetooth. This is an alternative wireless link to an nRF24L01 module.</span></p><!--EndFragment-->
</body>
</html>Pertinent Information

Research Questions

No.

Question

Findings

1

What information sources should be searched?

Sources about components, working principles, assembly procedures, component significance, and project cost.

2

What existing solutions address this problem?

IMU-based controllers, flex-sensor or piezoresistive gloves, and optical or infrared gesture-sensing modules.

3

Have DIY projects been reviewed?

Yes. DIY hand gesture controlled robot projects have been reviewed.

Reference Projects and Websites

Project or resource

Reference

Gesture Controlled Robot Using Arduino

[Instructables](https://www.instructables.com/Gesture-Controlled-Robot-Using-Arduino-1/)

Gesture Controlled Robot Using Arduino

[CircuitDigest](https://circuitdigest.com/microcontroller-projects/gesture-controlled-robot-using-arduino)

Gesture Controlled Car Using nRF24L01 and MPU6050

[Arduino Project Hub](https://projecthub.arduino.cc/shreyas_arbatti/gesture-controlled-car-using-nrf24l01-and-mpu6050-8a719a)

Video reference

[YouTube video 1](https://youtu.be/svJwmjplm4c?si=9l1wW5haZiSn1NuE)

Video reference

[YouTube video 2](https://youtu.be/fec-XFwayz8?si=-W9vIh9ogfE-LRhy)

Additional reference

[ChatGPT conversation](https://chatgpt.com/s/t_6ab1479c84888191ba84d13914240371)

Proposed Components

No.

Component

Purpose / Working Principle

Reference

1

Arduino Uno

Reads sensor data, processes gesture input, and sends control signals. The design may use one controller in the hand unit and another in the robot.

[Arduino Uno R3](https://probots.co.in/official-arduino-uno-r3-atmega328p-board.html)

2

MPU6050

Combines an accelerometer and gyroscope to measure hand tilt and motion along multiple axes.

[MPU6050 module](https://zbotic.in/product/gy-521-mpu-6050-module-without-soldering/)

3

nRF24L01

Provides wireless communication between the hand unit and the robot.

[nRF24L01 module](https://probots.co.in/nrf24l01-pa-lna-long-range-antenna-wireless-transceiver-module.html)

4

L298N motor driver

Interfaces the Arduino with the motors. Its H-bridge circuitry controls motor direction; PWM can control motor speed.

[L298N motor driver](https://probots.co.in/l298n-2a-dual-motor-driver-module.html)

5

DC geared motors / BO motors

Convert electrical energy into rotation. A gearbox provides higher torque at a lower speed.

[BO motor](https://probots.co.in/200-rpm-single-shaft-bo-motor-l-shaped.html)

6

Robot car chassis

Supports the motors, wheels, battery, and electronic components.

[2WD robot chassis kit](https://probots.co.in/robot-chassis-2-wheel-drive-frame-with-motors-diy-car-kit-2wd.html)

7

Wheels

Convert motor rotation into movement of the robot.

[65 mm robot wheel](https://probots.co.in/robot-wheel-for-bo-motor-65mm.html)

8

Battery

Supplies power to the robot’s electronics and motors. Confirm the required voltage and capacity before selecting a battery.

[11.1 V, 2200 mAh LiPo battery](https://probots.co.in/11-1v-2200mah-lipo-rechargeable-battery-30c.html)

9

Jumper wires (MF/FF/MM)

Provide electrical connections between components during prototyping.

[Jumper wires](https://thinkrobotics.com/collections/pcbs-breadboards-jumpers-and-wires-online/products/jumper-wires-40-pieces)

10

Breadboard

Allows circuits to be assembled and tested without soldering.

[400-point breadboard](https://probots.co.in/breadboard-for-electronics-solderless-prototyping-400-points.html)

11

Glove / hand strap

Holds the MPU6050 securely on the hand so movements can be detected consistently.

[Hand strap reference](https://amzn.in/d/06b6o2fF)

Existing Solutions

1. Arduino Gesture-Controlled Robot

This approach reads hand movement using sensors and maps the readings to robot movement commands. The CircuitDigest example uses an Arduino, MPU6050, nRF24L01 wireless modules, motor driver, and DC motors.



Image and project reference: [CircuitDigest — Gesture Controlled Robot Using Arduino](https://circuitdigest.com/microcontroller-projects/gesture-controlled-robot-using-arduino).

2. Accelerometer-Based Gesture Control

An accelerometer measures hand orientation or movement. The controller interprets those readings as commands such as forward, backward, left, and right. This is a relatively direct approach for controlling a robot through hand tilt.

Reference: [Instructables — Gesture Controlled Robot Using Arduino](https://www.instructables.com/Gesture-Controlled-Robot-Using-Arduino-1/).

3. MPU6050 Hand Controller with Wireless Link

The MPU6050 measures hand orientation and motion. A controller maps the readings to movement commands and sends them wirelessly to the robot. The Arduino Project Hub example uses the MPU6050 with nRF24L01 modules.

Reference: [Arduino Project Hub — Gesture Controlled Car Using nRF24L01 and MPU6050](https://projecthub.arduino.cc/shreyas_arbatti/gesture-controlled-car-using-nrf24l01-and-mpu6050-8a719a).

4. Flex-Sensor Glove

Flex sensors measure finger bending. Different finger positions can be assigned to different robot commands. This approach requires the user to wear a glove

5. Optical Gesture Sensor

An optical gesture sensor can recognize predefined movements such as left, right, up, and down without requiring a wearable glove.

6. Bluetooth Gesture Control

A controller can transmit gesture commands to the robot through Bluetooth. This is an alternative wireless link to an nRF24L01 module.