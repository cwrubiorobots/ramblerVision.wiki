Welcome to the ramblerVision wiki!


**_Here is how to get ramblerVision working on a new Raspberry Pi!_**

First, load an SD card with the raspbian distro and boot it.

<https://www.raspberrypi.org/downloads/>

Next, establish an internet connection, then update and upgrade the packages that are already installed.

```
sudo apt-get update 
sudo apt-get upgrade
```

Make sure you install python 2.7+, opencv, and picamera packages.

```
sudo apt-get install python-opencv python-picamera
```

Follow additional installation instructions for picamera found at <http://picamera.readthedocs.org/en/release-1.10/install2.html>

Clone this repository to get the latest version of the ramblerVision code.

Make sure your hardware is all set up correctly.

Run the code!

Check the command line options available to use different features!