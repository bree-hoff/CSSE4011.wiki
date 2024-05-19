# Description 

Team Tellus-Teal has nominated our own, independent project based on the knowledge and technologies we have gained familiarity with across the labs. By combining ultrasonic localisation, machine learning through computer vision, Bluetooth communications, networking over Wi-Fi and widely used system protocols, we intend to develop a 3D, real-life Minecraft controller. 

Minecraft is a massively popular sandbox game where a user can control an in-game avatar (most famously the iconic 'Steve') to explore and interact with the cuboid world around him. Typically, input is relayed through keyboard and mouse, with the majority of actions including navigation, special actions and inventory management occurring through the keyboard while direction and item usage occurs through the mouse. We intend to replace both these forms of input with the real-time movement of a human, so as the user steps through predefined movements and gestures, Steve replicates these actions in Minecraft! 

To achieve this goal, we will need to gather spatial information for movement, action information through gestures and item usage through a button click on a remotely deployed embedded platform. This information will be interpreted through an embedded platform, the nRF52840 DK board, which will send HID packets to a PC running an active Minecraft session for simulation of keyboard and mouse input based on sensor readings. 

To implement the spatial information, two ultrasonic sensors will be set up in perpendicular directions, forming an 'X' and 'Y' axis to track the lower body of the user. As the user steps forward, sideways or backward, a localisation algorithm integrating these two sensors can track the position of the user, and thus which corresponding key to be sent (i.e. sensor Y low, sensor X high - stepped forward, hold down 'W' through HID packets, etc.). 

To implement the item usage, the on-board button on the Thingy:52 will be used. The Thingy:52 will transmit the button-press to the nRF52840, which will parse it as a 'left-click' when outputting its HID packet. 

To implement the gesture recognition, a laptop face camera will be used. This camera will track the movement of the user's arms and hands using a machine learning algorithm and output a variety of other key actions over serial to the nrf board, which will then interpret this information, integrate it into its other sensor readings and output the corresponding HID packet. Examples of actions that will be mapped to gestures include 'swiping' to change the direction Steve faces, lifting both hands to indicate jumping and more. 

Through these three sensor inputs and the resulting HID interface packets, we hope to create a robust, reliable and precise system that allows effective and real-time control of the important actions Steve can execute in his Minecraft world. 

# System Overview
The serial connection between nRF52840 DK and the PC, will be utilised to send HID packets, these packets will be picked up and parsed by the computer's HID driver. Protocol buffers (Nanopb) will be utilised for all other serial communications between the PC and nRF52840 DK. 
## Hardware Architecture - System Block Diagram 
<img width="845" alt="image" src="https://github.com/bree-hoff/CSSE4011/assets/167733609/f7b58c67-e984-43cb-9e98-e5ba9247bf1f">

## Flowchart - Top Level 

### Thingy:52 Firmware 
<img width="573" alt="image" src="https://github.com/bree-hoff/CSSE4011/assets/167733609/c8bf0144-7927-47b9-bb9c-81cf847497ff">

### Base Node Firmware
<img width="737" alt="image" src="https://github.com/bree-hoff/CSSE4011/assets/167733609/e4fe9921-946b-4d5f-943a-d393367848fe">

### PC Software
![image](https://github.com/bree-hoff/CSSE4011/assets/111101248/5f801e42-a8ef-42be-82c3-d5540407ab42)

### M5 Core 2 Firmware
![flowchart_m5](https://github.com/bree-hoff/CSSE4011/assets/112945855/aef1683e-ad78-404f-ae98-a210631d8173)

# Sensor Integration

The base node, nRF52840 DK, will be used to process all sensor data and form HID packets to send to the PC. The two forms of communication to the base node will be Bluetooth and USB-UART.

The sensors used are:

- Ultrasonic sensor (HC-SR04) x 2
- Nordic Thingy:52
- Webcam

### Ultrasonic sensor

The two ultrasonic sensors are integrated with the M5 Core2 to broadcast location information to the PC using MQTT. The HC-SR04 ultrasonic sounder has four pins: VCC, TRIG, ECHO, and GND. The PORT A header on the M5 Core2 is used to connect to the four pins on the ultrasonic sensor. Pins G32 and G33 on the M5 are connected to the ECHO and TRIG pins on the sensor. The M5's will receive distance information from the ultrasonic sensors and transmit the data to the PC using MQTT. Then, the location data will be processed and sent to the base node where a HID packet will be formed and sent back to the PC.
 
![ultrasonic-m5core2](https://github.com/bree-hoff/CSSE4011/assets/112945855/575072ef-e6fd-4747-9ab1-8a61b234b38b)

### Thingy:52

The Nordic Thingy:52 uses the nRF52832 Bluetooth 5 SoC to connect to the base node. The project will use the Thingy:52's integrated push button for performing actions in the game. The Thingy:52 will tramsit the push button status to the base node where it will be processed and sent to the game as a command in the form of a HID packet.

### Webcam

The built-in computer webcam will be used to capture video for the gesture recognition function. A Machine Learning algortihm will be implemented to process the video captured by the webcam and correlate a gesture with a command in the game. Machine Learning will be implemented on the PC and the data will be sent to the base node via USB-UART for processing. If necessary, a USB webcam will be used to improve the quality of the video.

# Wireless Network Communications
The network topology will be set out as follows: 
* The communication between the Thingy:52 and nRF52840 DK will be Bluetooth Low Energy(BLE), making use of the Eddystone-UID protocol, a single beacon will be broadcast at the press of the button. As very little data is transmitted, the over air rate of 1Mbit/s which BLE provides is more then sufficient. It is noted that for the game to run well the latency between button press and the detection of a button press on the nRF52840 DK must be very low, thus, a scanning rate of 30ms (lowest possible value) is required on the nRF52840 DK. 
* For the serial connection between the PC and the nRF52840 DK Google's Protocol Buffers data format will be employed with the use of the  [Nanopb](https://jpa.kapsi.fi/nanopb/) library. A baudrate of 115200 will be sufficient.   
* The HID packets formatted using the defined HID standard protocol will sent over serial, a baudrate of 115200 is again sufficient. The HID packets if formatted correctly will be picked up and executed by the computers build in driver 
* IoT MQTT Broker will be used for the transfer of ranging and time data from the two ultrasonic nodes to the PC. As very little data is being transferred, a high data rate are not necessarily required.  
## Message Protocol Diagram
<img width="859" alt="image" src="https://github.com/bree-hoff/CSSE4011/assets/167733609/a5f737b6-6a48-4ea9-9683-9d84bdcb2af1">


# Algorithms Schemes
* Machine learning for the gesture recognition
    * fastai: A high-level deep learning library for simplifying training fast and accurate neural nets
    * mediapipe: Builds machine learning pipelines for real-time detection of pose detection, hand tracking, and object recognition.
* Time synchronization (two ultrasonic nodes plus the gestures)
* Localization (localization of a person using two ultrasonic nodes) 

# KPIs
1. Accuracy: Measures the likelihood of detecting a gesture or movement correctly. The ML gesture recognition of this model should be at least 60% accurate. The movement detection via the ultrasonic sensors should be at least 80% accurate. Button press detection via the Thingy:52 must be at least 95% accurate.
2. Latency (Sensors):  Measures the time taken for the ultrasonic sensors, webcam and Thingy:52 to detect movement, gestures and button presses. The ultrasonic sensors should detect movement in a timely manner, with a minimum of 10 samples per second. The gesture processing should run at a minimum of 5 frames per second, in high-computing conditions.
3. Latency (GUI & Communications):  Measures the time taken for the HID packets and information to appear on the GUI and Minecraft interface. A maximum 2 second latency should be exhibited during MQTT and Bluetooth packets delivery from sensor to base node to GUI.
4. Reliability: Measures the ability of the system to measure gesture and movement for environmental robustness, particularly in low-light conditions, high-activity areas, and across a variety of different subjects. A minimum 20% variation between users should be accepted, and 30% variation for diffferent environmental conditions.
5. Display: Measures the timely update rate of the GUI, and success of the Minecraft interface to detect all HID packets sent.
6. User Experience: Measures the user's satisfaction with the game and its interface. Measured using a collection of data from the review portion of the GUI.

# DIKW Pyramid
![image](https://github.com/bree-hoff/CSSE4011/assets/111101248/90990aa1-4a58-4269-afb2-8058a9e1cda9)

# Other
## Lower Level PC Flowcharts
![image](https://github.com/bree-hoff/CSSE4011/assets/111101248/22f77a4a-654c-48c6-914f-f5608e6228c4)
![image](https://github.com/bree-hoff/CSSE4011/assets/111101248/b6372ada-ccad-4398-b62a-88bff82784de)
![image](https://github.com/bree-hoff/CSSE4011/assets/111101248/ed611ff0-3849-4f43-bb9a-aa9f471eb69b)
![image](https://github.com/bree-hoff/CSSE4011/assets/111101248/6aca442f-2a53-4c57-befe-766b007dd96b)

