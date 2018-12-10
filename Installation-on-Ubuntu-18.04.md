# Requirements
In order to be able to read your Continuous Glucose Meter on your computer running linux you need:
* A CGM device with a USB cable.
* root access
## Install Python required software packages
I assume Python3 has already been installed. From the command line, run as root (or sudo):
`apt install python-hidapi python-construct`
## Find out which device. Adjust the permissions
Your computer will create a dev file when your device is connected with a USB cable. In my case it was /dev/hidraw0. Run as root:

`ls -l /dev/hidrar*`

`crw------- 1 root root 241, 0 Dec... /dev/hidraw0`

If necessary, change the permissions:
`chmod 666 /dev/hidraw0`
