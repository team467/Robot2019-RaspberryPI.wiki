### Setting up the pi
1. Install OpenCV on raspberry pi using `sudo apt-get install python-opencv`
1. Make sure the `grip.py` file is in the same directory as `opencv_AngleFinder_pi.py`, otherwise the program won't work 
1. `hatchDetector.py` is also required to be in the same directory 
### Things to pay attention to
1. This program outputs 4 data items, "anlge", "haveAngle", "FiringRange_Hatch", and "FiringRange_Cargo". 
* The name of the network table is "vision"
* "angle" is a double telling the angle to turn and "haveAngle" is a boolean telling if an angle is being found(True) or not(False), the other 2 variables say whether or not the robot is within firing range for the cargo and hatch
* The network table documentation on how to gather data from network tables can be found at this link: [Network Table docs](http://wpilib.screenstepslive.com/s/currentCS/m/75361/l/843361-what-is-networktables)
* To make this program a service follow these instructions (all of this is to be done in git bash or any other command prompt once you have used ssh to connect to the pi):
1. `cd /lib/systemd/system/`
1. `sudo nano opencv_AngleFinder_pi.service`
1. once you are in nano, copy and paste this:
```
[Unit]

Description=AngleFinder

After=multi-user.target
 
[Service]

Type=simple

ExecStart=/usr/bin/python /home/pi/opencv_AngleFinder_pi.py

Restart=on-abort
 
[Install]

WantedBy=multi-user.target
```
1. Then type these commands into the terminal:
* `sudo chmod 644 /lib/systemd/system/opencv_AngleFinder_pi.service`
* `chmod +x /home/pi/opencv_AngleFinder_pi.py`
* `sudo systemctl daemon-reload`
* `sudo systemctl enable opencv_AngleFinder_pi.service`
* `sudo systemctl start opencv_AngleFinder_pi.service`
