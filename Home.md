# Minecraft Gesture and Movement Recognition (Tellus-Teal)

### Team Members:

#### 1. Brianna Hoffman

#### 2. Jake Holland 

#### 3. Lewis Luck
I was responsible for the HID interfacing, programmed on the base node using the nrf development board. This involved setting up the usb device on the nrf board and initialising HID packets for both a keyboard and mouse descriptor. Then, events corresponding to Minecraft actions, such as punching (left click), placing (right click), jumping (space) and moving (w/a/s/d) are populated into an event queue, that waits on the usb device to be ready then transmit the corresponding HID packet. I also interfaced with the nanopb messages to correctly populate the queue, with commands holding, clicking etc depending on the action. 

#### 4. Lewis Young
