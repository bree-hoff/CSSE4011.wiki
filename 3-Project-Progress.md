# Progress Reports

**28/4/2024 - Project Plan plus initial code developed**

* Work done on the project wiki with planning done for the design of the system
* Code started for the push button and BLE communications between the thingy52 and base node 
***

**29/4/2024 - Initial AI detection code development**

* Hand detection in each frame of webcam video completed using media pipe library
* Initial AI model trained and built to detect a range of gestures from the Hagrid dataset
* Issues remain in the differentiation between different gestures, so potentially more optimisation/ a smaller batch size would be beneficial.
![image](https://github.com/bree-hoff/CSSE4011/assets/111101248/59d41d51-0b09-4582-bd41-cca575d08f5d)
![image](https://github.com/bree-hoff/CSSE4011/assets/111101248/108c44f5-b52c-4f91-b126-ab530e299a1d)



***

**12/5/2024 - Thingy52 Firmware Completed**

* Onboard pushbutton setup with debouncing  
* Pushbutton status broadcasted using the Eddystone UID framework 
* Pushbutton press toggles the last byte in broadcasted beacon 

![IMG_5437](https://github.com/bree-hoff/CSSE4011/assets/167733609/54f61a1c-9e52-49e0-aca8-feede52d46a8)
![IMG_5436](https://github.com/bree-hoff/CSSE4011/assets/167733609/977336a6-0a29-4041-b321-d3850ec71f1d)

***

**13/5/2024 - Protocol Buffers**

* The message structure for the protocol buffers between the base and the PC setup and compiled 
* Basic code written on the python side (PC) to encode and send the message
* Basic code developed on the nRF side (base) to decode the sent message 

***

**14/5/2024 - Base Node Firmware (BT)**

* The firmware for receiving the BLE packets on the base node was completed
* Able to detected button presses from the Thingy:52 straight away on the base node

![image](https://github.com/bree-hoff/CSSE4011/assets/167733609/0dce8974-4afc-4503-b662-d04f863363cc)

***

**14/5/2024 - Ultrasonic Sensors Implementation**

* The code for the two m5 core2's has been completed
* The ultrasonic sensors use the m5's to send distance information over MQTT to the PC
* The data is formatted as follows: "a b c". Where a = x or y, b = distance (cm), c = direction of movement (1, 0, -1)

***

**14/5/2024 - HID Packet and Protocol Buffers Interfacing**

* The HID code for the base node has been completed. This includes the infrastructure around establishing and maintaining the USB connection, and the protocol to flush different Minecraft-appropriate commands through HID devices (such as clicks on a mouse and different keyboard presses). 
* Peripherals have been integrated into this HID system. The system is highly extendable to other devices as all devices simply populate an event queue that is then handled by the HID system. 
* Currently integrated systems include Bluetooth Eddystone communications from the Thingy:52 and nanopb communications from the PC (communicating ultrasonic and gesture information). 

***

**16/5/2024 - HID Packet Command tuning**

* Tuned the HID command interpretation to either 'hold down' or 'click' depending on the command. 
* Event queue populated from the nanopb message based on timing. 

***