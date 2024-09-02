Drone boot guide.

1. Connect the battery to the drone, and strap it in safely.

2. Boot the router
- Ensure it is within reach of the operator (Ground control station) & drone.
- The connection becomes unreliable if the drone is more than 20 meters away. 

3. Boot the PC.
- Passcode: magnuspc
- Open two fresh terminals.
  
First & second Terminal:
  - The first two terminals will be used to connect to the drone.
  - Enter: ssh jetson@192.168.0.102
  - Ip might be wrong. Check for the drone IP, and place it in the IP part of the command: "ssh jetson2@IP"
  - Enter code "jetson". Most likely, you will have to do it twice.
  - Enter command "fc". This will make sure you are in the right workplace.
  - Enter command "ros2 run drone fc_cmd.py" in the first terminal
  - Enter command "ros2 run drone camera.py" in the second terminal

This will enable flight, and publish images. Make sure the camera node is not throwing an error, like "couldn't connect to device" before proceeding.

Third & fourth Terminal:
  - Enter command "fc". This will make sure you are in the right workplace.
  - Turn on the controller. Make sure all switches are in the off position. This means all switches should point to the back, and the thrust stick down

![image](https://github.com/user-attachments/assets/c2702d5d-4c48-4b96-8cc8-25baf49f6970)
  - Plug in the USB cable to the PC, but not before all the switches are in the off position. 
  - Enter command "ros2 run drone manual_cmd.py" in the third terminal
  - Enter command "ros2 run drone save_images.py" in the fourth terminal

You should now be able to fly, and save the needed images.

You will find the images in the workspace under the folder "saves_images"

 