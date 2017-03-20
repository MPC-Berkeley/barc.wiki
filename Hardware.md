
# Arduino

Arduino connections

<img src="https://www.arduino.cc/en/uploads/Main/ArduinoNanoFront_3_lg.jpg" alt="Arduino Nano" width="400" height="250">
<img src="http://blog.huntgang.com/wp-content/uploads/2015/01/Arduino-Nano-V3.jpg" alt="Arduino Nano" width="400" height="250">



Image from 
<a href="https://www.arduino.cc/en/Main/ArduinoBoardNano">arduino.cc</a>
and 
<a href="http://blog.huntgang.com/2015/01/20/arduino-esp8266-tutorial-web-server-monitor-example/">blog.huntgang</a>

<table style="width:100%">
  <tr>
    <th>Component</th>
    <th>Pin</th> 
  </tr>
  <tr>
    <td>Front Left Encoder</td>
    <td>D2</td> 
  </tr>
    <tr>
    <td>Front Right Encoder</td>
    <td>D3</td> 
  </tr>
  <tr>
    <td>Back Left Encoder</td>
    <td>D5</td> 
  </tr>
    <tr>
    <td>Back Right Encoder</td>
    <td>D6</td> 
  </tr>
  <tr>
  <td>Throttle (from RC receiver channel 2) </td>
    <td>D7</td> 
  </tr>
    <tr>
    <td>Steering (from RC receiver channel 1)</td>
    <td>D8</td> 
  </tr>
  <tr>
    <td>Electronic Speed Control (for 3-phase Motor)</td>
    <td>D10</td> 
  </tr>
  <tr>
    <td>Servo</td>
    <td>D11</td> 
  </tr>
  <tr>
    <td>Front Ultrasound</td>
    <td>D14 = A0</td> 
  </tr>
    <tr>
    <td>Back Ultrasound</td>
    <td>D15 = A1</td> 
  </tr>
  <tr>
    <td>Right Ultrasound</td>
    <td>D16 = A2</td> 
  </tr>
    <tr>
    <td>Left Ultrasound</td>
    <td>D17 = A3</td> 
  </tr>
</table>

___
## ROS communication test
To ensure that ROS master can communicate with the arduino node, run the following commands in separate terminal windows
```
roscore
rosrun rosserial_python serial_node.py
```
Your terminal should output connection information similar to the following. If you see any error messages, then something is wrong with the connection, try reflashing the arduino

(barc)odroid@odroid:~$ rosrun rosserial_python serial_node.py

[INFO]  [WallTime: 1469676336.827668] ROS Serial Python Node

[INFO]  [WallTime: 1469676336.843514] Connecting to /dev/ttyUSB0 at 57600 baud

[INFO]  [WallTime: 1469676339.335939] Note: publish buffer size is 280 bytes

[INFO]  [WallTime: 1469676339.338132] Setup publisher on encoder [barc/Encoder]

[INFO]  [WallTime: 1469676339.346496] Setup publisher on rc_inputs [barc/ECU]

[INFO]  [WallTime: 1469676339.358420] Setup publisher on ultrasound [barc/Ultrasound]

[INFO]  [WallTime: 1469676339.374436] Note: subscribe buffer size is 280 bytes

[INFO]  [WallTime: 1469676339.376341] Setup subscriber on ecu_pwm [barc/ECU]



___
## Notes
+ The ultrasound sensor code is commented out. Uncomment it when the sensors have been connected, otherwise serial communication may not work properly
+ Encoders now use software interrupts (formerly hardware interrupts. Install the necessary library by running `source ~/barc/scripts/install_enable_interrupt.sh`
+ The arduino sends commands to the servo and motor using pulse width modulation. These commands are sent using the `write(pwm_angle)` and `writemicroSeconds(us)` member functions of a `Servo` object. Refer to [this article](http://makezine.com/2014/04/23/arduinos-servo-library-angles-microseconds-and-optional-command-parameters/) for more clarification on these functions 

# Battery

#### Charging the battery
We use a 2 Cell 7.4 V Turnigy LiPo Battery to power the RC car.

Be careful with the battery. For your safety:
* Never leave the battery charging while unattended.
* Never let the voltage drop below 6.0V
* Never charge the battery to over 8.4V (the charger should automatically stop charging at 8.4 V).
* Never charge the battery at higher than 5.0Amps
* When the car is not in use, don’t leave the battery connected to the
ESC or the buck converter.
* If the battery starts smoking or gets on fire, treat it as a chemical fire

The video below provides a basic overview of how to charge the battery.
[![batery-tutorial](http://img.youtube.com/vi/unTMIHOJQg0/0.jpg)](https://www.youtube.com/watch?v=unTMIHOJQg0)

 When charging, note the following
* Use the three-pin balance port
* Use aligator clips to clip onto the battery terminals
* Set up the charging mode settings as 2S, 7.4V, 5.0A. (note, 2S means 2 cell)


#### Monitoring the voltage
We recommend using a battery cell checker to monitor the voltage of the battery.
Letting it drain too low could permanently damage the battery. These checkers have a
simple display to show the current voltage, and an alarm to sound when the voltage is too low.
There are many vendors that sell these checkers, here is [one](http://www.hobbyking.com/hobbyking/store/__18588__HobbyKing_8482_Cell_Checker_with_Low_Voltage_Alarm_2S_8S_.html) that we use.

Below is a video about how to use one

[![batery-tutorial](http://img.youtube.com/vi/tupNpOKHxJw/0.jpg)](https://www.youtube.com/watch?v=tupNpOKHxJw)
