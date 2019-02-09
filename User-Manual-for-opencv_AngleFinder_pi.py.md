## opencv_AngleFinder_pi.py
Setting up the pi
1. Install OpenCV on raspberry pi using sudo apt-get install python-opencv
2. File is saved in the /home/pi directory on the pi
3. Make sure the grip.py file is also in the same directory, otherwise the program won't work 
Running the program
1. When the program starts it will ask "How many frames do you want?", this is asking how often it should print to the terminal. Ex: if you answer 20, it will print very 20 frames
2. Next, the program will ask "Which camera do you want to use?", this is asking for the camera that is being used. The camera being used will usually be between 0 and 4. Some trial and error may be required to get this part to work. 
