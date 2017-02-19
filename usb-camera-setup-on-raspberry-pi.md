https://pimylifeup.com/raspberry-pi-webcam-server/
-setting up motion on the pi 
skip steps 1,2,and 6
framerate is set to 30
max framerate is set to 100

http://www.lavrsen.dk/foswiki/bin/view/Motion/RunningMotionConfigFiles
-setting up threads for the separate cameras

the two left usb ports are 8081 and 8082
to use cameras open a webpage and type in 192.168.1.111:8081 (8081 or 8082)
*port needs to be changed to a frc permitted port*

Raspberry Pi defaulted to 10.0.78.97 when hooked up to robot

if the camera server doesn't start on startup or needs to be stopped or reset then the command is
sudo service motion start
sudo service motion stop
sudo service motion restart 

to edit the motion code 
sudo nano /etc/motion/motion.conf
                     /thread1.conf
                     /thread2.conf