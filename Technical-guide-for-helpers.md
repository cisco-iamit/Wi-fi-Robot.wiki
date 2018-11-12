# For Helpers

Please refer to the general purpose guide for connecting to the PI, making changes and how to control the robots.

**How to check if the robot is working correctly**

1) Ensure that the laptop is connected to the Pi's network and you have connected to it over SSH with Putty.
2) In Putty type:
```shell
cd Wi-Fi-Robot/webserver
python3 server.py
```
Now with a web browser, visit `192.168.4.1:8000`.

You can check all the sensors are working correctly by putting your hand over the sensors and the corresponding sensors on the web interface should go red.

For movement, simply use the keyboard's arrow keys to see if the robot moves accordingly.

What can go wrong and how to fix it:

1) One motor is working and the other is not:

-> Call Govind

2) The robot is moving in opposite direction (e.g goes backwards instead of forward)

-> Call Govind or Vicky

### Hints for Tasks

Task 1: Go forward and stop on an obstacle 

Task 2: Turn based on 

Task 3: Drive autonomously 

Task 4: Follow a wall


### Solutions

Can be found in the Solutions branch of this repo 