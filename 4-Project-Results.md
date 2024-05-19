# Accuracy
## Webcam Gesture Detection Accuracy
Through qualitative observation, in good conditions, the misclassification rate was particularly low and the gestures were accurately classified ~90% of the time. Like/dislike and stop/stop_inverted returned the lowest accuracy. At a distance, the likelihood of hand detection (not the gesture classification/prediction) was reduced. The high accuracy of the gesture and button press detection can be seen in Video 2: "Minecraft Gesture and Button Press Detection" below.   

## Ultrasonic Movement Accuracy
Through qualitative observation, the movement accuracy exceeded the 80% KPI initially , as seen in Video 1: "Minecraft Movement Detection" below.

## BLE Button Press Accuracy
Through qualitative observation, 

#Latency (Sensors)
## Webcam Gesture Detection Latency
Each frame is processed to retrieve the gesture prediction. The frame rate - including processing - is approximately 8 frames per second, as seen below. Note that the time shown is produced from the time.time() function and as such, is displayed in seconds.

<img src="https://github.com/bree-hoff/CSSE4011/assets/111101248/3e64f771-ce73-4bba-a4c9-95d7baafbbc2" alt="webcam latency" width="30%">

## Ultrasonic Distance Detection Latency
The sample rate of the ultrasonic sensor is about 5 samples per second. Note that the time shown is produced from the millis() function, and hence is displayed in milliseconds.

<img src="https://github.com/bree-hoff/CSSE4011/assets/111101248/0aebb668-5718-4ba6-8f09-5ce69d8cc087" alt="ultransonic latency" width="30%">

#Latency (GUI & Communications)


#Reliability

#Display

#User Experience

# Video Demonstrations
Video 1: Minecraft Movement Detection
https://youtube.com/shorts/GyrAt_gNe_w?feature=share

Video 2: Minecraft Gesture and Button Press Detection
https://youtube.com/shorts/0XRSQcJxXf4

