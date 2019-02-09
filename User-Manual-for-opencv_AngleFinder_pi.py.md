### Setting up the pi
1. Install OpenCV on raspberry pi using sudo apt-get install python-OpenCV, run this command from /home/pi
1. Make sure the grip.py file is in the same directory as opencv_AngleFinder_pi.py, otherwise the program won't work 
### Running the program
1. When the program starts it will ask "How many frames do you want?", this is asking how often it should print to the terminal. Ex: if you answer 20, it will print very 20 frames
1. Next, the program will ask "Which camera do you want to use?", this is asking for the camera that is being used. The camera being used will usually be between 0 and 4. Some trial and error may be required to get this part to work. 
