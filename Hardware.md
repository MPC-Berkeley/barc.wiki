# ODROID

ODROIDs are single-board computers that can run Android and Linux distributions. For the BARC project, the ODROID is used as the central computer for each BARC car, and runs a Linux-based OS through the eMMC (see next section). In other words, to control the car, you will need to communicate and modify the ODROID on each car.

### Odroid Diagram (top)
![alt tag](https://www.crazypi.com/image/cache/data/Odroid/XU4/xu4_3-autoxauto.jpg)

### Odroid Diagram (bottom)
<img src="http://dn.odroid.com/homebackup/201412042047141455.jpg"/>

## Connecting to the odroid

You can connect to the odroid one of two ways.

### Direct connection

As you did in the section on flashing, you can directly connect the odroid to a monitor using an HDMI cable. 
Plug in additional peripherals, such as a keyboard and mouse, to program the odroid. 

### Wireless connection

To connect wirelessly to the odroid, the router needs to be connected (via ethernet) to the odroid. 
Make sure you use the **LAN** port from the router.
We recommend connecting using either a secure shell (ssh) protocol or an NX protocol.
The NX protocol by NoMachine provides a GUI interface, essentially allowing your laptop to act as a monitor.
With the ssh protocol, you interact with the remote device (i.e. odroid) only through a terminal.
Beginners should use NoMachine (free download [here](https://www.nomachine.com/download) ). 
For those who prefer the terminal, use the Putty utility (Windows, download [here](http://www.putty.org/ )) directly use the `ssh` command (Mac, Linux) 

After downloading the software, turn on the odroid and identify the router's network from your laptop. 
In general, the bottom face of the router has labels for the default wifi SSID and PWD.
Connect to the network and supply the correct credentials. 

To connect using NoMachine, launch the application, click on the identified linux host. 
Write `odroid` for name and `192.168.100.100` for host, then connect to the host. 
Afterward, you should see the a familiar Ubuntu desktop.

To connect via an ssh protocol, open a terminal and run the following, or use Putty
`ssh odroid@192.168.100.100`

Use an SCP client as needed to transfer files between the local and remote computer.
You will need to learn some unix commands such as cd, pwd, ls, to navigate through the filesystem. 

## eMMC

For the OS to run on the ODROID, a memory disk must be flashed with the OS, and attached to the ODROID. The ODROID gives two options: eMMC and microSD. The BARC uses the eMMC.

### Flashing the ODROID via eMMC

We provide an image file of the odroid which you can flash onto your odroid using the steps described below. By downloading and flashing this image file onto the odroid's eMMC chip, you will have an exact copy of the entire operating system, including installed software, packages, and tools (e.g. ROS, openCV, Julia, etc)  necessary to run experiments. The image file is available [here](http://dator.forge9.com/static/odroid_3_18.img). The image file is large (~14GB), so it is recommended to download it overnight with a stable connection. To verify a successful download, check the MD5 hash value (for Windows refer to [here](https://support.microsoft.com/en-us/kb/889768), for Mac/Linux use the md5 / md5sum command). You should see the exact MD5 value below; if not, something probably got corrupted during the download, try re-downloading

 014a8d3030e348660493b17575b43759

Before flashing the eMMC, you will need to use a laptop, a microSD-to-eMMC adaptor, and a microSD card reader (if your laptop doesn't have an SD port). The main steps for flashing are as follows 

1. Remove eMMC from odroid (refer to odroid diagram bottom view, below)
2. Connect eMMC to microSD-to-eMMC adapter (refer to adapter diagram below)
3. Attach eMMC adapter (with eMMC) to laptop (using the microSD-to-USB adapter if necessary)
4. Flash the image
    * [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/) (Windows)
    * [Disk Utility](http://osxdaily.com/2012/01/04/format-an-external-hard-drive-or-usb-flash-drive-for-mac-os-x/) (Mac)
    * dd command (Mac/Linux, instructions [here](https://help.ubuntu.com/community/DriveImaging) )
5. Re-attached eMMC the odroid

Before turning on the odroid, attach real-time clock battery to the corresponding port on the odroid (at mid-top edge, see odroid diagram in above section). 
Next, use a HDMI-to-DVI cable to connect your odroid to a monitor. 
Use the outlet adapter to power the odroid via the 5V4A DC Input port (mid-left). 
If everything goes smoothly, you should see a desktop background similar to the one below.


### Connecting eMMC (red) to eMMC-to-microSD adapter (blue), with microSD-to-USB adapter (black)
<img src="http://static.generation-robots.com/5914-thickbox_default/8-gb-odroid-xu3xu4-emmc-module.jpg" width="200" height="200" />

### Default Desktop background
<img src="http://www.cnx-software.com/wp-content/uploads/2014/12/ODROID-XU3_Lite_Ubuntu_Desktop.png"/>


### Expanding/Resizing the eMMC

After the image is flashed, the usable space of the eMMC will be about the size of the image file (~14GB), so we want to expand the size of the eMMC to its full capacity (~58GB).
 
you will need to use a laptop with Linux or Ubuntu, Gparted (Linux partition manager), a microSD-to-eMMC adaptor, and a microSD card reader (if your laptop doesn't have an SD port). The main steps are as follows:

1. Install Gparted by typing the command below in terminal if it has not been installed. Gparted is not installed by default.

   $ sudo apt-get install gparted 

2. Remove eMMC from odroid, connect eMMC to microSD-to-eMMC adapter, and attach eMMC adapter (with eMMC) to laptop. (See first three steps in the previous section of "Flasing the odroid").
3. Select a USB drive to read by going to Devices(top left taps)> USB> "your USB name". (See the image of selecting USB below). 
4. Open Gparted and be sure to select the correct drive to resize at the top right corner (the one with 58GB). (See image of selecting a drive in Gparted below).
5. Select the correct partition with a file system of "ext4" and a size of about 14.55GB and click the orange arrow to resize. (See image below).
6. Move the bar all the way to the right so that the new size matches the maximum size and click the resize button. And click the apply button to apply operations to the device. (Refer to images below).

### Selecting USB 
<img src="https://github.com/MPC-Berkeley/barc/blob/master/docs/imgs/selectUSBDrive.png" alt="Drawing" style="width: 400px;"/>

### Selecting the correct drive in Gparted
<img src="https://raw.githubusercontent.com/MPC-Berkeley/barc/master/docs/imgs/selectDriveInGparted.png" alt="Drawing" style="width: 400px;"/>

### Clicking resize arrow
<img src="https://github.com/BARCproject/barc/raw/master/docs/imgs/resizeArrow.PNG" alt="Drawing" style="width: 400px;"/>

### Moving the bar to resize the partition
<img src="https://raw.githubusercontent.com/MPC-Berkeley/barc/master/docs/imgs/barBeforeResizing.png" alt="Drawing" style="width: 400px;"/>


<img src="https://raw.githubusercontent.com/MPC-Berkeley/barc/master/docs/imgs/barAfterResizing.png" alt="Drawing" style="width: 400px;"/>


<img src="https://raw.githubusercontent.com/MPC-Berkeley/barc/master/docs/imgs/resizeConfirmation.png" alt="Drawing" style="width: 400px;"/>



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
```
 (barc)odroid@odroid:~$ rosrun rosserial_python serial_node.py

 [INFO]  [WallTime: 1469676336.827668] ROS Serial Python Node

 [INFO]  [WallTime: 1469676336.843514] Connecting to /dev/ttyUSB0 at 57600 baud

 [INFO]  [WallTime: 1469676339.335939] Note: publish buffer size is 280 bytes

 [INFO]  [WallTime: 1469676339.338132] Setup publisher on encoder [barc/Encoder]

 [INFO]  [WallTime: 1469676339.346496] Setup publisher on rc_inputs [barc/ECU]

 [INFO]  [WallTime: 1469676339.358420] Setup publisher on ultrasound [barc/Ultrasound]

 [INFO]  [WallTime: 1469676339.374436] Note: subscribe buffer size is 280 bytes

 [INFO]  [WallTime: 1469676339.376341] Setup subscriber on ecu_pwm [barc/ECU]
```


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
