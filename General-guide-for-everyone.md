# Wi-fi-Robot user guide!

## Connecting to the robot

### Connecting to the robot's hotspot
1) Find the name of your robot, it can be found on the plastic board of your robot.
2) Go to WiFi Settings and you should see the name of your robot listed as a WiFi point. Select it.
3) You'll be prompted for a password, this is simply the name of your robot followed by `Cisco10`
E.g for robot name `rex`, the password is `rexCisco10` or for robot name `maria`, the password is `mariaCisco10`
4) Press enter and you will be able to connect.

### SSH Connection
Once you have connected to the Pi's network, you can SSH into the robot using these credentials with Putty:

```
hostname: 192.168.4.1
user: pi
password: raspberry
```

![](https://i.imgur.com/zsSjH0q.png)

## Making changes

### Editing your file 

For your challenges, you will need to make changes to the `mycode.py` file using WinSCP

![](https://i.imgur.com/nvRrB1o.png) 

Connect to the Pi using the same credentials you used for Putty.

Find and edit the `mycode.py` file which can be found in `Wi-Fi-Robot > webserver > mycode.py ` to make changes to the code!

### Running your program
Once Putty connects to the Pi over SSH, we can now call the code to execute. 

```shell
cd Wi-Fi-Robot
cd webserver
python3 mycode.py
```

Edit `mycode.py` with WinSCP to make changes!. 

## Robot Commands

Here's a cheat sheet if you are unsure what the robot can do

### Movement

```python
robot.forward() # Go forward 

robot.left() # Turn Left

robot.right() # Turn Right

robot.backward() # Go back 

robot.stop() # Stop
```
### Sensors

Remember that a value of **0** from the sensors means that **something is in front of it**
and a value of **1** from the sensors means that **nothing is in front it**
```python 
left_sensor_val = robot.sensors.read_left_sensor() # Get left sensor reading
front_sensor_val = robot.sensors.read_front_sensor() # Get front sensor reading
right_sensor_val = robot.sensors.read_right_sensor() # Get right sensor reading

if left_sensor_val == 0:
    print("Something is in front of the left sensor") 
else:
    print("Nothing is in front of the left sensor")
```





