# Progress Reports

**28/4/2024 - Project Plan plus initial code developed**

* Work done on the project wiki with planning done for the design of the system
* Code started for the push button and BLE communications between the thingy52 and base node 
***

**29/4/2024 - Initial AI detection code development**

* Hand detection in each frame of webcam video completed using mediapipe library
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

**15/5/2024 - Initial GUI**

* A tkinter GUI was created, containing label objects for displaying the raw ultrasonic values, frame-by-frame gestures detected and the button status.
* An MQTT handling thread was created.

***

**16/5/2024 - HID Packet Command tuning**

* Tuned the HID command interpretation to either 'hold down' or 'click' depending on the command. 
* Event queue populated from the nanopb message based on timing. 

***

**18/5/2024 - Improving DL Model Accuracy**

* The deep learning model's accuracy was improved by increasing batch size from 32 to 64, adding aug_transforms and normalising within the dataloaders stage. Aug_transforms was used to improve the generalisation of the model.
* The error rate was also lowered to 0.03 by increasing the learning rate from 0.01 to 0.025 and increasing the number of epochs from 3 to 5. The learning rate balanced the epochs appropriately here as a higher learning rate results in faster changes whilst the number of epochs is still relatively low to match.
<img width="323" alt="image" src="https://github.com/bree-hoff/CSSE4011/assets/111101248/5b1eee59-feb1-434e-a7a1-c7da8bf7edad">

***

**18/5/2024 - Initial Integration of All Components**

* First, the GUI was updated to display the ultrasonic locations, and send this data through to the nrf board via the nanopb protocol buffers.
* Next, the GUI was updated to display a filtered gesture output, which displays the most common gesture in the last 5 detected for smoothing. 
* Next, the BLE button data was used to debug the HID packets being sent between the nrf board and the PC, as well as the UART.
* The ultrasonic data was then tested for compatibility with the Minecraft^TM^ user interface.
* Finally, all components were tested in conjunction with one another, which resulted in some issues with overloading the UART. This was amended.

***

**19/5/2024 - Final Integration of All Components**

Updates to the GUI, including a user feedback section, were added. The entire system was tested with a variety of users in a well-lit environment.

***