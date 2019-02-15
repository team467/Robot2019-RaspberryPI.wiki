### Setting up the pi
1. Install OpenCV on raspberry pi using sudo apt-get install python-OpenCV, run this command from /home/pi
1. Make sure the grip.py file is in the same directory as opencv_AngleFinder_pi.py, otherwise the program won't work 
### Running the program
1. When the program starts it will ask "How many frames do you want?", this is asking how often it should print to the terminal. Ex: if you answer 20, it will print very 20 frames
### Things to pay attention to
1. This program outputs the angle to turn to a network table called "vision" and in a variable called "angle"
* The network table documentation on how to gather data from network tables can be found at this link: [Network Table docs](http://wpilib.screenstepslive.com/s/currentCS/m/75361/l/843361-what-is-networktables)
* Use this link to make the program a service on the pi that will run automatically when the pi is turned on: [service creation of a script for a raspberry pi pi](http://www.diegoacuna.me/how-to-run-a-script-as-a-service-in-raspberry-pi-raspbian-jessie/)

