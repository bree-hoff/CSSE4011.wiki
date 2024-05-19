# Accuracy
## Webcam Gesture Detection Accuracy
Through qualitative observation, in good conditions, the misclassification rate was particularly low and the gestures were accurately classified ~70% of the time. Like/dislike and stop/stop_inverted returned the lowest accuracy. At a distance, the likelihood of hand detection (not the gesture classification/prediction) was reduced. The high accuracy of the gesture and button press detection can be seen in Video 2: "Minecraft Gesture and Button Press Detection" below.   

## Ultrasonic Movement Accuracy
Through qualitative observation, the movement accuracy exceeded the 80% KPI initially, as seen in Video 1: "Minecraft Movement Detection" below.

## BLE Button Press Accuracy
Timing the response time is difficult as the Thingy:52 clock is not synchronised with the GUI application, but through qualitative observation the button response is registered very quickly on the Minecraft interface, due to a fast scanning time (scanning every 60ms) and transmit time (transmitting every ~150ms). Evidence of the button press can be seen in Video 2. 

# Latency (Sensors)
## Webcam Gesture Detection Latency
Each frame is processed to retrieve the gesture prediction. The frame rate - including processing - is approximately 8 frames per second, as seen below. Note that the time shown is produced from the time.time() function and as such, is displayed in seconds.

<img src="https://github.com/bree-hoff/CSSE4011/assets/111101248/3e64f771-ce73-4bba-a4c9-95d7baafbbc2" alt="webcam latency" width="30%">

## Ultrasonic Distance Detection Latency
The sample rate of the ultrasonic sensor is about 5 samples per second. Note that the time shown is produced from the millis() function, and hence is displayed in milliseconds.

<img src="https://github.com/bree-hoff/CSSE4011/assets/111101248/0aebb668-5718-4ba6-8f09-5ce69d8cc087" alt="ultransonic latency" width="30%">

# Latency (GUI & Communications)
It is difficult to interpret the precise timing of HID packet arrivals as they are intercepted through hardware and not available to normal serial interfaces. However, through observation and use of the interface and Minecraft, it was observed that once inputs had updated on the interface they were very quickly reflected by a corresponding HID packet and therefore action in Minecraft. 

# Reliability
Qualitatively, the gesture recognition was tested in a number of different environments, including with busy backgrounds (the Dorothy Hill library), quiet backgrounds (a blank wall) and different lighting (dark Advanced Engineering classroom and illuminated testing setup with many lights around it). Multiple different members of the group successfully used the interface with no issues. 

# Display
The GUI updates quickly, reflecting the positional changes of the user in the ultrasonic grid. There is no noticeable impact on the latency or frame rate speed of Minecraft and the HID packets are correctly interpreted as their corresponding Minecraft action. 

# User Experience
User satisfaction is high as it is enjoyable to watch Steve mirror the users actions in real time. See Figure 1 for a depiction of the review section of the GUI alongside other GUI elements. 

# Video Demonstrations
Video 1: Minecraft Movement Detection
https://youtube.com/shorts/GyrAt_gNe_w?feature=share

Video 2: Minecraft Gesture and Button Press Detection
https://youtube.com/shorts/0XRSQcJxXf4

# GUI
Figure 1: Screenshot of GUI in Use
![image](https://github.com/bree-hoff/CSSE4011/assets/111101248/257b7c38-2181-4ff7-b71f-f01a0791545f)

# Field Deployment Plan 
## Reconfigurability 
* The base node implements HID control in an abstracted manner. All HID commands go through an event queue that is flushed periodically as the USB becomes available. The Bluetooth handler for the button press and the nanopb handler for gesture and ultrasonic information simply populate this HID queue when actions need to be performed. This means many other devices can easily be added to the base node by simply adding additional commands to the queue. 
* The use of a nanopb message template is highly configurable. For example, the enum for the nanopb message type and gesture type can easily be extended with more gestures and then recompiled to reflect those changes on the embedded and Python side. 
* The machine learning model is highly robust and can be trained with additional gestures if additional datasets are sourced. 
* Additional button press devices can use the same Eddystone protocol to communicate with the base node, and additional ultrasonic nodes can communicate over MQTT to increase accuracy of localisation.   

## Deployment Steps
The system can be deployed using the following steps:
1. Flash provided Zephyr code onto the Thingy:52 and nrf base node as requried. 
2. Flash provided C++ code to the M5 ultrasonic nodes as required. 
3. Plug the power/serial lines and USB lines of the base node into the main PC. 
4. Run "gui.py" to open the GUI. Setup should now be complete. 
5. Minecraft can now be opened while HID packets are being received to control corresponding actions. 

This deployment process requires only simple code flashing (and this is not even required if boards are pre-programmed), and then only a single Python file needs to be run to commence the system. This means it is highly deployable by non-project members in the field. A well-lit, low activity and simple background environment is best suited for the gesture recognition, but other environments are also usable (though accuracy may vary). The user actions are as follows:

Movements:
* Step forward : move forward
* Step backward : move backward
* Step left : move left
* Step right : move right

Thingy:52 Button:
* Press button : right click

Gestures:
* Fist : left click
* Stop : move mouse right
* Stop inverted : move mouse left
* Like : move mouse up
* Dislike : move mouse down
* One : 1
* Peace (two) : 2
* Three : 3
* Four : 4
* Palm (five) : 5

## References
ML training was done with reference to the following Jupyter notebook:
Howard, J. (2022) Is it a bird? Creating a model from your own data, Kaggle. Available at: https://www.kaggle.com/code/jhoward/is-it-a-bird-creating-a-model-from-your-own-data (Accessed: 05 May 2024). 
