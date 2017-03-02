https://pimylifeup.com/raspberry-pi-webcam-server/
-setting up motion on the pi 
skip steps 1,2,and 6
framerate is set to 30
max framerate is set to 100

http://www.lavrsen.dk/foswiki/bin/view/Motion/RunningMotionConfigFiles
-setting up threads for the separate cameras


to use cameras open a webpage and type in 192.168.1.111:5851 (5851 or 5852) 
*** not entirely sure it is set in the individual camera thread configs***
*port needs to be changed to a frc permitted port*

Raspberry Pi defaulted to 10.0.78.19 when hooked up to robot

if the camera server doesn't start on startup or needs to be stopped or reset then the command is
sudo service motion start
sudo service motion stop
sudo service motion restart 

to edit the motion code 
sudo nano /etc/motion/motion.conf
                     /thread1.conf
                     /thread2.conf